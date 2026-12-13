# ML Systems Design

## Table of Contents

- [From Historical Data to a Live Decision](#from-historical-data-to-a-live-decision)
  - [Choosing a Model Registry](#choosing-a-model-registry)
- [How Training Runs and Recovers](#how-training-runs-and-recovers)
- [Choose When to Update Features, Score, and Train](#choose-when-to-update-features-score-and-train)
- [Worked Design: Transaction Fraud Review](#worked-design-transaction-fraud-review)
  - [Build Training Examples as of the Decision Time](#build-training-examples-as-of-the-decision-time)
  - [Choose a Threshold Within Review Capacity](#choose-a-threshold-within-review-capacity)
- [Monitor Outcomes and Decide What to Change](#monitor-outcomes-and-decide-what-to-change)
- [Interview Design Checklist](#interview-design-checklist)
- [Further Reading](#further-reading)

## From Historical Data to a Live Decision

**Predictive ML systems design** connects a learned prediction to a decision people or software can act on. For example, a fraud model scores a transaction. A decision policy uses that score and the bank’s rules to decide whether to send the transaction for review. The engineers must define what the score means, which inputs can be used, how quickly it must arrive, and how to tell whether it helps.

![Historical transactions and resolved outcomes feed training and evaluation. The registry records the candidate, and release approval selects the model version for serving. Current features enter the live scorer. A review policy routes transactions after scoring. Later outcomes return to historical data for evaluation.](assets/ml-training-serving-decision-flow.svg)

| Component | What it holds or does | Example |
| --- | --- | --- |
| **Historical data** | Keeps events and labels with their times and sources. A **label** is the observed outcome used to train or evaluate the model. | A transaction and the result of a later investigation. |
| **Feature store** | Makes defined model inputs available for historical training queries and, where needed, fast live lookup. | The number of recent transactions known at the time of scoring. |
| **Model registry** | Tracks model artifacts, versions, lineage, and evaluation results. A release process selects an approved version for use in serving. | The deployed classifier and the feature definitions it expects. |
| **Inference service and decision policy** | Applies the deployed model, then uses the score to choose an application action. | Score a transaction and apply the review threshold. |

The feature store and registry meet at inference. The service needs **the right inputs now** and **the approved model that expects those inputs**. Record what a deployment uses, including feature definitions, preprocessing, model version, and the decision policy. For the broader lifecycle and the product recommendation example, see [AI Systems Design](AI-Systems-Design.md#predictive-ml-and-the-model-lifecycle). [Feast point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins) · [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/) · [Google Cloud MLOps](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)

### Choosing a Model Registry

A **model registry** answers “Which model did we approve, and where are its files?” The training run records how the team produced it. An artifact store such as Amazon S3 holds the trained files. The serving application loads a specific version to make predictions.

| If the team already uses… | Evaluate | Why |
| --- | --- | --- |
| MLflow to compare experiments | [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/) | Follow a version back to its training run and use an alias to identify the approved release. |
| A shared Kubeflow platform | [Kubeflow Hub’s Model Registry](https://www.kubeflow.org/docs/components/hub/overview/) | Register models, versions and artifact metadata within the existing platform. |

[Kubeflow Pipelines](https://www.kubeflow.org/docs/components/pipelines/overview/) can run training and evaluation jobs with either choice. Use one registry as the release authority. See [how the streaming service rolls back a ranking model](Netflix-Like-Video-Streaming-System-Design.md#model-registry-and-rollback).

## How Training Runs and Recovers

Start with a reproducible baseline that fits the training budget. If a neural-network training run needs more compute, **data parallelism** can distribute one step across workers. Each worker starts the step with the same model weights, reads a different part of the batch, and computes **gradients**, values that tell the optimizer how to adjust the weights.

```mermaid
flowchart TD
    B["One training batch"] -->|"Examples A"| A["Worker A<br/>Full model copy"]
    B -->|"Examples B"| C["Worker B<br/>Full model copy"]
    A -->|"Local gradients"| R["All-reduce and normalize<br/>Each worker receives combined gradients"]
    C -->|"Local gradients"| R
    R --> U["Both workers apply the same optimizer step"]
```

| Training approach | When to evaluate it | What to account for |
| --- | --- | --- |
| **Data parallelism with all-reduce** | A replica fits on each worker, and spreading the batch can speed up a training step. | All-reduce combines values across workers and makes the result available to every worker. Normalize correctly for the batch, and account for communication and slow workers. |
| **Parameter servers** | Workers need a system that manages shared variables separately, such as certain large embedding workloads. | Workers read and update variables hosted by one or more parameter servers. Design for communication, recovery, and possible update staleness when using asynchronous training. |
| **Model parallelism** | A full model or its training state is too large for one device. | Split model work or model state across devices and budget for communication between them. The [LLM serving note](LLM-Inference-and-Serving.md#replicas-and-model-parallelism) illustrates how model splitting looks during inference. |

A **training checkpoint** saves enough state to resume after interruption. Save model weights, optimizer state, and training progress. Preserve relevant scheduler, random-number, and input-pipeline state when the job needs reproducible continuation. Keep the checkpoint in durable storage and test resuming it. After training, register a candidate with its evaluation results and lineage for release review. [PyTorch distributed data parallelism](https://docs.pytorch.org/tutorials/intermediate/ddp_tutorial.html) · [PyTorch checkpoint guidance](https://docs.pytorch.org/tutorials/beginner/saving_loading_models.html) · [TensorFlow parameter servers](https://www.tensorflow.org/tutorials/distribute/parameter_server_training)

## Choose When to Update Features, Score, and Train

| Decision | Requirement | Design choice |
| --- | --- | --- |
| **When do features update?** | The score needs to reflect recent account activity. | Update selected features from incoming events. Keep historical features that change slowly on a batch schedule. |
| **When do predictions run?** | A review decision needs a score for a transaction that just arrived. | Use **online scoring** on the request path. Use scheduled **batch scoring** when the output can be ready in advance, such as a weekly summary or a list for follow-up review. |
| **When do model weights change?** | A candidate trained on newer, mature labels may improve the decision. | Train and evaluate a candidate separately. Deploy it after approval and keep the compatible previous release available for rollback. |

These schedules can be different. A transaction can change a live feature immediately while the scoring service continues to run the same approved weights. A batch job can also score records using a model trained weeks earlier. See [Batch, Streaming, and Interactive Queries](Data-Engineering-for-Solution-Architecture.md#batch-streaming-and-interactive-queries).

## Worked Design: Transaction Fraud Review

The bank wants to send higher-risk transactions to analysts for review. The model returns a **risk score** used for ordering and thresholding. The application applies business rules and records whether the transaction goes to review. A score above the threshold triggers a review in this example.

| Requirement | Design choice |
| --- | --- |
| Score a transaction quickly | Resolve the features and run the deployed model within the scoring deadline. As an illustrative target, measure **p99 at or below 100 ms** from the scoring API’s receipt to its decision. Analysts work from a separate review queue. |
| Keep recent activity available | Publish selected features from the event stream. Check feature age and missing values. If a required input is unavailable, use the bank’s approved fallback policy and record the reason. |
| Keep review demand within capacity | Compare the score thresholds offline with the review budget and the cost of missing fraud. Monitor queue depth and review wait after release. |
| Make outcomes traceable | Record the transaction ID, score, model and policy versions, and routing result. Join later confirmed outcomes by transaction ID. Limit access and retention for the evaluation records. |

The [banking transaction stream example](Distributed-Messaging-and-Event-Driven-Architecture.md#streaming-etl-for-banking-transactions) shows how events can reach a processing pipeline. [Data Contracts, Quality, and Lineage](Data-Engineering-for-Solution-Architecture.md#data-contracts-quality-and-lineage) covers input quality and traceability.

### Build Training Examples as of the Decision Time

Suppose the service scores a transaction at **10:00**. A related earlier event occurred at **09:59** and arrives at **10:02**. For a historical replay of the **10:00** decision, exclude that late event from the model’s inputs. An investigator might confirm fraud days later. Use that confirmation as a label once it is known. Store event time and availability time so the historical feature query can reproduce what serving could see. [Feast point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins) · [Google’s Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml)

For a time-based evaluation, freeze the model using training data and labels available at the training cutoff. Score transactions from a later period and evaluate those predictions after their label observation period. A recent transaction with a pending outcome is still unknown. If analysts mostly review transactions selected by an earlier model, the labels you can observe will reflect that selection. Track label coverage and how cases were selected before interpreting changes in measured quality.

### Choose a Threshold Within Review Capacity

Use an illustrative, fully labeled evaluation set of **1,000 transactions**, including **20 fraud cases**. The team can review **40 per 1,000** transactions at this workload.

| Threshold | Flagged for review | Fraud caught | Other flagged transactions | Fraud missed | Precision | Recall |
| --- | --- | --- | --- | --- | --- | --- |
| **Stricter** | 30 | 12 | 18 | 8 | 12 / 30 = **40%** | 12 / 20 = **60%** |
| **More sensitive** | 60 | 18 | 42 | 2 | 18 / 60 = **30%** | 18 / 20 = **90%** |

**Precision** asks what share of flagged transactions were actually fraud. **Recall** asks what share of fraud cases the system caught. Here, the stricter threshold fits the review budget. The more sensitive threshold would add thirty reviews, catching six more fraud cases and flagging twenty-four more legitimate transactions. Predicting every transaction as legitimate would yield **98% accuracy** and catch **zero** fraud cases. [Google’s classification metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)

> **Choose a threshold using the decision it drives.** Make the cost of false positives, missed cases, and limited review capacity visible.

The evaluation set describes one traffic mix. After release, measure review volume and queue wait alongside precision and recall on mature labels. A threshold that met the budget in an offline test may send more work when traffic or behavior changes.

## Monitor Outcomes and Decide What to Change

| Signal | What it means in the fraud-review example | First thing to check |
| --- | --- | --- |
| **Training–serving skew** | Training uses a 24-hour transaction count while deployment uses a different window. | Compare the feature definitions and sampled values for the same transaction and time. Fix the transformation or roll back the incompatible release. |
| **Input drift** | The mix of transaction channels changes over time. | Check whether inputs changed for the business or because of a data problem. Compare label coverage and quality by channel once outcomes mature. |
| **Concept drift** | Similar transactions carry a different fraud risk than they used to. | Compare outcomes for similar inputs in different periods with mature labels. Check whether the label definition or review policy also changed. |
| **Review capacity changes** | The model is still ranking cases usefully, but the queue grows after an operational change. | Inspect review throughput, demand, and the measured implications of changing the threshold. |

Check system health and model effectiveness together. A fast endpoint can return scores based on stale features. A shift in feature values can occur without a loss in model quality. Track latency, missing features, queue age, and label coverage. **SHAP** can show which features contributed to a specific score under the chosen explanation method. For group-level evaluation, compare measures such as false-positive rates and reviews per 1,000 transactions by channel or other relevant groups. Report case counts alongside rates so small samples are visible. [Model monitoring](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/model-monitoring/overview) · [SHAP documentation](https://shap.readthedocs.io/en/latest/)

If the feature pipeline is broken, fix it and assess affected decisions. If the model still ranks well and the review budget changed, evaluate a threshold adjustment. If mature labels show degraded model quality, train a candidate and compare it with the current version on a later evaluation set. Use a controlled rollout with agreed quality, latency, and review-load checks. Roll back with the compatible model, feature definitions, and policy if those checks fail. [Model Registry and Safe Rollout](AI-Systems-Design.md#model-registry-and-safe-rollout) · [Google Cloud MLOps](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)

## Interview Design Checklist

1. Name the prediction, the decision it supports, and who owns that decision.
2. Define the response deadline, traffic assumptions, error costs, and review budget.
3. Show how labels arrive and which features were available at decision time.
4. Draw how input features and the approved model each reach live scoring.
5. Choose separate schedules for feature updates, predictions, and model releases.
6. Walk through a threshold choice, a stale feature, a delayed label, and a rollback.

## Further Reading

- [System Design Handbook, ML System Design](https://www.systemdesignhandbook.com/guides/ml-system-design/)
- [Google, Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [Google Cloud, MLOps Architecture](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- [Feast, Point-in-Time Joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins)
- [PyTorch, Distributed Data Parallel](https://docs.pytorch.org/tutorials/intermediate/ddp_tutorial.html)
- [Google, Classification Metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)
