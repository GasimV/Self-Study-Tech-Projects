# Netflix-Like Video Streaming System Design

## Table of Contents

- [Functional Requirements](#functional-requirements)
- [Non-Functional Requirements](#non-functional-requirements)
- [Designing the Data Model](#designing-the-data-model)
  - [Entities and Relationships](#entities-and-relationships)
  - [Relationship Types in This Model](#relationship-types-in-this-model)
- [Capacity Estimation & Scaling Calculations](#capacity-estimation--scaling-calculations)
  - [Storage Estimation](#storage-estimation)
  - [Bandwidth and Concurrent Streams](#bandwidth-and-concurrent-streams)
  - [Requests per Second](#requests-per-second)
  - [Server Estimation](#server-estimation)
  - [Encoding and Recommendation Processing](#encoding-and-recommendation-processing)
  - [Scaling Decisions](#scaling-decisions)
- [High-Level Design](#high-level-design)
  - [1. System Architecture](#1-system-architecture)
    - [C4 System Context](#c4-system-context)
    - [C4 Container Diagram](#c4-container-diagram)
    - [C4 Deployment Diagram (Production)](#c4-deployment-diagram-production)
  - [2. Request Flow](#2-request-flow)
    - [What Happens When You Press Play?](#what-happens-when-you-press-play)
    - [C4 Dynamic Diagram (Sequence Style)](#c4-dynamic-diagram-sequence-style)
    - [C4 Dynamic Diagram (Collaboration Style)](#c4-dynamic-diagram-collaboration-style)
  - [3. Data Architecture](#3-data-architecture)
  - [Technology Choices](#technology-choices)
- [Low-Level Design](#low-level-design)
  - [Reading the OpenAPI Contract](#reading-the-openapi-contract)
  - [Video Service](#video-service)
    - [Video Service Components](#video-service-components)
    - [Video API Design](#video-api-design)
    - [Video Upload and Storage](#video-upload-and-storage)
    - [Video Encoding and Transcoding](#video-encoding-and-transcoding)
    - [Video Streaming](#video-streaming)
      - [Understanding HLS Playlists and DASH Manifests](#understanding-hls-playlists-and-dash-manifests)
      - [How the Player Switches Quality](#how-the-player-switches-quality)
      - [Starting a Playback Session](#starting-a-playback-session)
    - [Caching and Content Delivery](#caching-and-content-delivery)
  - [User Service](#user-service)
    - [User Service Components](#user-service-components)
    - [User API Design](#user-api-design)
    - [Authentication and Authorization](#authentication-and-authorization)
    - [Profile Management](#profile-management)
    - [Cross-Device Resume](#cross-device-resume)
    - [User Data, Integrations and Privacy](#user-data-integrations-and-privacy)
    - [Security and Privacy](#security-and-privacy)
  - [Recommendation Service](#recommendation-service)
    - [Recommendation Service Components](#recommendation-service-components)
    - [Recommendation and Event APIs](#recommendation-and-event-apis)
    - [Recommendation Generation](#recommendation-generation)
    - [User Event Recording](#user-event-recording)
    - [Model Training and Deployment](#model-training-and-deployment)
      - [Model Registry and Rollback](#model-registry-and-rollback)
    - [Recommendation Scaling and Monitoring](#recommendation-scaling-and-monitoring)
    - [Homepage Personalization and Evaluation](#homepage-personalization-and-evaluation)
  - [CDN](#cdn)
    - [CDN Architecture](#cdn-architecture)
    - [C4 Dynamic Diagram: Delivering a Video Segment](#c4-dynamic-diagram-delivering-a-video-segment)
    - [Netflix Open Connect Delivery](#netflix-open-connect-delivery)
    - [Segment Size and Download Time](#segment-size-and-download-time)
    - [Content Security and DRM](#content-security-and-drm)
    - [CDN Integration with Other Services](#cdn-integration-with-other-services)
    - [Worked Example: Netflix Streaming in Azerbaijan](#worked-example-netflix-streaming-in-azerbaijan)
  - [Supporting Services](#supporting-services)
  - [Scaling, Failure Modes, and Recovery](#scaling-failure-modes-and-recovery)
- [Summary and Design Recall](#summary-and-design-recall)
- [Further Reading](#further-reading)

## Functional Requirements

Design a global subscription **video-on-demand (VOD)** service. A viewer chooses a movie or an episode that has already been processed for playback. Use **Harbor Lights** (`mov-101`, playable `pl-101`) and **Coastal Stories** (`ser-201`, first episode `ep-201-01`, playable `pl-201-01`) throughout the design. Profile `p-17` starts *Harbor Lights* on a TV and resumes it on a phone.

| Area | What the service must do |
| --- | --- |
| **Accounts and subscriptions** | Let viewers register with an email address and password and provide basic profile details during setup. Protect credentials through the identity service, which stores salted password hashes. Support sign-in, sign-out, and session management across devices. Manage account settings, subscription plans, payments, and renewals. |
| **Profiles** | Create and manage multiple profiles per account. Set language, autoplay, viewing preferences, and parental controls for each profile. |
| **Catalog and search** | Make genres, categories, and personalized rows easy to find and navigate. Let viewers browse movies, series, and episode lists and search by title, cast, director, and keywords. Show titles eligible for the viewer’s territory and profile. |
| **Playback authorization** | Check the viewer’s account, profile, subscription, territory, and device before starting playback. Provide access to a compatible media package and issue a license when required. |
| **Playback and resume** | Play, pause, seek, switch audio or subtitles, and adapt video quality to the connection. Save watch progress and resume on another device. Support web, mobile, smart TVs, and consoles according to their capabilities. |
| **Watchlist, history, and feedback** | Let viewers save or remove titles, see their viewing history, and submit ratings or other feedback. Sync watchlist changes, viewing history, and resume progress across devices for the same profile. |
| **Personalization** | Recommend eligible titles using profile preferences, viewing history, and signals from viewers with similar tastes where available. Assemble homepage rows, select approved artwork, and use ongoing feedback, impressions, and viewing activity to refine recommendations. |
| **Offline viewing** | Download selected titles to supported devices and play them without an internet connection. Store the media encrypted on the device and stop offline playback when the license expires. Sync progress after reconnecting. |
| **Publisher operations** | Ingest licensed masters, metadata, audio, and subtitles. Encode and validate playable versions, publish them on schedule by territory, and withdraw titles when rights expire. Let publishers check processing status. |
| **Notifications** | Notify opted-in viewers about relevant releases or account changes. |
| **Analytics and reporting** | Record viewing and playback-quality events. Report playback failures, startup time, rebuffering, and viewing trends to operators. |

Netflix documents account profiles and offline downloads as product features. The IDs, API contracts, storage choices, and capacities below are study assumptions. [Netflix profiles](https://help.netflix.com/en/node/10421) · [Netflix offline downloads](https://help.netflix.com/en/node/54816)

## Non-Functional Requirements

| Requirement | Illustrative target or design check |
| --- | --- |
| **Playback availability** | At least **99.95% of eligible attempts reach the first frame within 10 seconds over 30 days**. Count service failures and timeouts against the target. Track intentional cancellations, policy denials, and unsupported devices separately. |
| **Startup latency** | **p95 within 2 seconds** from Play to first rendered frame among successful starts. Track failed and timed-out starts separately. |
| **Playback quality** | **p95 rebuffer ratio at or below 1%** of measured sessions. Count unexpected stall time after startup divided by playing time plus those stalls. Track quality changes and report results by device, ISP, and region. |
| **Playback compatibility** | Provide multiple resolutions and bitrates and support the media formats and codecs required by supported devices. Choose options the device can decode, then adapt streaming quality to measured bandwidth and buffer conditions. Check compatibility and playback quality across devices and regions. [Video Service](#video-service) · [CDN](#cdn) |
| **Progress freshness** | A committed online checkpoint is visible to another device within **5 seconds at p95** on the same profile. Offline progress appears after synchronization. |
| **Concurrency and library growth** | Serve peak demand, including popular releases, as the video library grows. Size for an illustrative **3 million concurrent streams** and **160,000 playable movies and episodes**. Use the startup and playback-quality targets above when testing peak load. [Capacity Estimation & Scaling Calculations](#capacity-estimation--scaling-calculations) |
| **Horizontal scaling** | Add application instances and processing workers as request and job volumes grow. Expand storage and CDN capacity independently by adding storage or edge capacity where demand increases. [Scaling, Failure Modes, and Recovery](#scaling-failure-modes-and-recovery) |
| **Distributed content delivery** | Distribute media across edge servers at multiple data centers and ISP sites so viewers can stream from a nearby eligible site. Keep enough capacity on alternate delivery paths to handle edge or site failures. [CDN](#cdn) |
| **Layered caching** | Reduce response times and avoid repeated work at the database and media origin. Cache eligible metadata and recommendations in application caches, and media segments at the CDN edge. Check cache-hit rates and backend load while enforcing freshness and access rules. [Technology Choices](#technology-choices) · [CDN](#cdn) |
| **Reliability and recovery** | Limit playback disruption during server failures, delivery network outages, and data-center loss. Use data replication, health-aware load balancing, and automatic failover where the service can safely switch to healthy capacity. Take regular backups and test restores and disaster recovery. Set recovery targets by data owner. In this example, use a **30-minute RTO** and **5-minute RPO** for catalog metadata after regional loss. [Scaling, Failure Modes, and Recovery](#scaling-failure-modes-and-recovery) |
| **Security and privacy** | Enforce account and profile permissions, content rights, and device capabilities. Protect media keys, limit viewing-data exposure, and audit entitlement changes. |
| **Observability and cost** | Measure playback quality, edge and origin traffic, API demand, and encoding backlog separately. Use these signals to detect failures and plan capacity. Track delivery and processing costs separately. [Scaling, Failure Modes, and Recovery](#scaling-failure-modes-and-recovery) |

**RTO** is the target time to restore service. **RPO** is the target limit on data lost, expressed as time. Recovery of a cached recommendation row and recovery of a billing record have different consequences. Keep separate SLOs for browse, playback, progress, and background publishing. [SLIs, SLOs, and SLAs](API-Design-Microservices-Security-and-Observability.md#slis-slos-and-slas)

## Designing the Data Model

### Entities and Relationships

A **Title** is the catalog entry a viewer can browse, save, or rate. A **Playable** identifies a specific movie or episode the viewer can stream. Profile `p-17` saves *Coastal Stories* under its series title `ser-201`. After the viewer starts the first episode, the history entry and resume checkpoint refer to the episode’s playable ID `pl-201-01`.

**Accounts and catalog**

| Entity | What it represents | Main relationships |
| --- | --- | --- |
| `Account` | A customer’s sign-in and billing identity | One account can have multiple profiles and subscription records. |
| `Subscription` | A plan and its period of validity | Each record belongs to one account. The example allows at most one current subscription per account. |
| `Profile` | A viewer’s preferences and settings, such as language and parental controls | Each profile belongs to one account and has its own watchlist, ratings, viewing history, and resume progress. |
| `Title` | A movie or series in the catalog, with a name, genre, and artwork | A movie can have one playable. A series can contain multiple seasons. Either type can be saved, rated, and subject to rights windows. |
| `Season` | A numbered group of episodes | Each season belongs to one series and can contain multiple episodes. |
| `Episode` | A specific installment with its own catalog details | Each episode belongs to one season and can have one playable. |
| `Playable` | A streamable movie or episode | Each playable refers to exactly one movie title or one episode. Each movie or episode has at most one playable. A playable can have multiple media package versions. |
| `RightsWindow` | Permission to offer a title in a territory, on a plan, during a time interval | Each window applies to one title. Playback resolves the playable to its title to check the applicable rights. |
| `Watchlist` | A title a viewer has saved | One entry per `(profile_id, title_id)` pair. |
| `Rating` | A viewer’s feedback on a title | One current rating per `(profile_id, title_id)` pair. |

**Playback and media**

| Entity | What it represents | Main relationships |
| --- | --- | --- |
| `PlaybackSession` | One authorized playback session | Connects a profile to a playable, pins a media package version, and carries the epoch used to order progress updates. |
| `ViewingEvent` | A timestamped observation, such as a play or completion | Each event has its own ID and refers to the playback session. A session can produce many events. |
| `WatchHistoryEntry` | A past watch visible on the profile’s history page | Built from play events that qualify for history. In this example, keep one entry per profile and session, with the playable ID and the time it was watched. |
| `ResumeProgress` | The latest accepted position for continuing playback | One checkpoint per profile and playable. Use the session epoch and sequence to order updates. |
| `MediaPackage` | One published or staged version of a playable’s manifests and media | Each package belongs to one playable and contains the tracks and renditions referenced by its manifests. |
| `MediaTrack` | One video rendition, audio track, or text track | Each track belongs to one package. Video rendition metadata includes codec, resolution, and bitrate. Audio and text tracks carry language and role metadata. |
| `MediaObject` | A stored playback file, such as a manifest or media segment, with its storage key and actual `size_bytes` | Each object belongs to one package. A segment also refers to a track in that package. A package-level manifest can omit the track reference. |

> **Events record what happened. Watch history shows what was watched. Resume progress tells the player where to continue.**

### Relationship Types in This Model

**Cardinality** describes how many records can be linked at each end of a relationship.

| Type | What it means | Example in this design |
| --- | --- | --- |
| **One-to-one (1:1)** | Each record can link to at most one record on the other side. | An episode can have at most one playable. Each playable refers to exactly one target, either a movie title or an episode. Each target can have at most one playable. |
| **One-to-many (1:N)** | One parent can have several records linked to it. | An account can have multiple profiles. Each profile belongs to one account. |
| **Many-to-one (N:1)** | Several records can share one parent. This reads the same relationship in reverse. | Many episodes can belong to the same season. Each episode belongs to one season. |
| **Many-to-many (M:N)** | Records on either side can link to several on the other side. | A profile can save many titles, and a title can be saved by many profiles. `Watchlist` stores one row per profile–title pair. `Rating` models the same pattern for feedback. |

Read the **one-to-many** links from the parent to the records it can have.

- **Accounts and profiles.** An `Account` can have many `Profile` and `Subscription` records. A `Profile` can have many `Watchlist`, `Rating`, `PlaybackSession`, `WatchHistoryEntry`, and `ResumeProgress` records. Resume progress remains one record per profile and playable.
- **Catalog.** A series `Title` can have many `Season` records, and a season can have many `Episode` records. A `Title` can have many `RightsWindow`, `Watchlist`, and `Rating` records.
- **Playback and media.** A `Playable` can have many `MediaPackage` versions and be used by many playback sessions, history entries, and resume checkpoints across profiles. A `PlaybackSession` can produce many `ViewingEvent` records. A `MediaPackage` can have many tracks and stored media objects, and many playback sessions can pin that version. A `MediaTrack` can have many `MediaObject` records, such as its segments.

**Optional** means zero is allowed. A profile can have **zero, one, or many** watchlist entries, and every entry belongs to **exactly one** profile. In the diagrams, a circle allows zero, a bar marks one, and a crow’s foot marks many. The dotted arrow from `ViewingEvent` to `WatchHistoryEntry` shows how watch history is built.

![Account and catalog ER diagram showing accounts, profiles, subscription history, catalog titles, seasons, episodes, playable items, territory rights, watchlists, and ratings.](assets/netflix/account-catalog.svg)

![Playback and media ER diagram showing sessions, resume progress, viewing events that feed watch history, and versioned media packages with tracks and stored objects whose metadata includes size in bytes.](assets/netflix/playback-media.svg)

> **A foreign key (FK) is enforced by the database.** Here, `MediaTrack` and `MediaPackage` share a metadata database, so a foreign-key constraint ensures that each track points to an existing package. `Watchlist.title_id` points to a title owned by the catalog service. The diagram marks it as a **logical reference (Ref)**. The services handle that relationship through APIs or events across their storage boundaries.

The diagrams show **logical types**. Each storage engine can choose its corresponding physical types. A `Text ID` is an identifier such as `p-17`. Fields marked **PK part** together form one primary key. Timestamps represent UTC instants. Suffixes give units, such as `_ms` for milliseconds, `_bps` for bits per second, and `_bytes` for bytes.

**On publish** means the field is required when the record becomes published. For example, `MediaPackage.manifest_key` can be empty while encoding is underway. Before publishing the package for playback, the service must set the key and verify that it points to the package’s manifest in object storage.

PlantUML sources for the [account/catalog ERD](assets/netflix/account-catalog.puml) and [playback/media ERD](assets/netflix/playback-media.puml) are available beside their previews.

| Owner | Example storage | Access and consistency |
| --- | --- | --- |
| Identity and billing | Identity provider plus PostgreSQL | Account stores the provider subject. Protect credentials in the identity system. Use transactions for subscription state and unique payment-provider event IDs. |
| Catalog and rights | PostgreSQL plus Elasticsearch projection | Store authoritative titles and rights in the catalog. Rebuild the search index from source events. Check current rights before playback. |
| Profile and viewing | PostgreSQL for profiles, watchlists, and ratings. Cassandra-style partitioned tables for high-volume progress and history | Look up progress by profile and playable. Read history by profile and time. Create history entries asynchronously from qualifying events and deduplicate by profile and session. Bucket history by time to limit partition growth. |
| Media | Metadata database for packages, tracks, and media object records. Object storage for masters, packaged media, images, and subtitles | Record the storage key and actual byte size of each packaged file before publishing. Manifests reference immutable media objects. The metadata database enforces the relationships between packages, tracks, and object records. Plan durable copies and restore tests. |
| Recommendations and metadata cache | Redis plus service-owned source data | Key by profile or catalog scope and applicable versions. Recheck eligibility before returning cached recommendations. |
| Events and analytics | Kafka and a warehouse or lake | Stream events for projections and analytics. Retain enough history for replay under the data policy. |

See [Object Storage and Amazon S3](Databases-and-Storage.md#object-storage-and-amazon-s3), [Partitioning and Sharding](Databases-and-Storage.md#partitioning-and-sharding), and [Cache Layers](Distributed-Cache.md#cache-layers-browser-cdn-and-application).

## Capacity Estimation & Scaling Calculations

> **Video bitrate** (also called *bit rate* or *data rate*) is the number of bits used to encode one second of video (or, *the amount of data used to store or transmit one second of video*), usually expressed as an average in **megabits per second (Mb/s; Mbps)** or *kilobits per second (kbps)*. At **6 Mb/s**, one second of video uses about **0.75 MB**. For the same duration, codec, resolution, and frame rate, a higher bitrate increases file size and the bandwidth needed to stream it, and can preserve more visual detail.
>
> **6 Mb/s × 1 second = 6 megabits.** Since one byte is **8 bits**, divide by 8 to get **6 ÷ 8 = 0.75 megabytes (MB)**. Lowercase **b** means bits. Uppercase **B** means bytes.

Use decimal units. A gigabyte is **10⁹ bytes** and one byte is **8 bits**. The study baseline assumes **50M accounts**, **10M daily active viewers**, **3 sessions/viewer/day**, **1.5 hours and 3 GB transferred per session on average**, and **3M concurrent streams at peak**. A session can end early in production. Measure its real duration and delivered bitrate distribution when sizing a deployment.

| Quantity | Calculation | Result |
| --- | --- | --- |
| **Video inventory** | **10,000 movies + 5,000 series × 30 episodes = 160,000 playables**. At 3 GB each, one representation totals **480 TB**. For the real packaged inventory, sum `MediaObject.size_bytes` once per stored file across published and staged packages, including video, audio, text, and manifests. Budget source masters, backups, and regional or edge copies separately. | **160,000 playables**<br>**480 TB** at one representation each |
| **Account and catalog metadata** | At 1 KB/account, **50 GB**. Five profiles/account at 1 KB/profile would use **250 GB**. At 10 KB/playable, catalog metadata is **1.6 GB**. A 1 MB/profile history budget would reach **250 TB** under the five-profile assumption. Set retention and account for indexes and replicas. | **50 GB** accounts<br>**250 GB** profiles<br>**1.6 GB** catalog<br>**250 TB** history |
| **Daily viewing** | **10M × 3 = 30M sessions/day** and **45M viewer-hours/day**. Dividing by 24 hours gives **1.875M average concurrent streams**. | **30M sessions/day**<br>**45M viewer-hours/day**<br>**1.875M** average concurrent streams |
| **Delivery** | **30M × 3 GB = 90 PB/day**. One session averages **3 GB × 8 ÷ 5,400 s ≈ 4.44 Mb/s**. At **3M** concurrent streams, that is **13.33 Tb/s** aggregate peak across edges. Budget CDN fills and origin egress separately. | **90 PB/day** to viewers<br>**13.33 Tb/s** peak edge delivery |
| **Playback starts and segments** | **30M ÷ 86,400 ≈ 347 starts/s on average**. At peak, **3M ÷ 4 s = 750,000 video segment requests/s** with four-second segments. Audio, retries, manifests, and downloads add traffic. | **347 starts/s** average<br>**750,000 video segment requests/s** peak |
| **Encoding** | **100 new playables/day × 1.5 source hours × 5 renditions = 750 worker-hours/day** if each rendition encodes at real-time speed on one worker. Job duration, codec, hardware, and release deadlines determine actual worker capacity. | **750 worker-hours/day** |
| **Recommendations** | **10M × 10 = 100M requests/day**, or about **1,157 requests/s** on average. At **100 ms** each, that totals about **2,778 request-hours/day** of elapsed work. Measure cache hits, batch work, and model-server saturation to size compute. | **100M requests/day**<br>**1,157 requests/s** average<br>**2,778 request-hours/day** elapsed |

### Storage Estimation

Start with the files already in the library. **10,000 movies + 5,000 series × 30 episodes = 160,000 playables**. One 3 GB representation per playable gives **160,000 × 3 GB = 480,000 GB = 480 TB**. To count the actual packaged inventory, sum `MediaObject.size_bytes` once per stored file across renditions, audio, text tracks, and manifests. Budget masters, backups, and regional and CDN copies separately. Metadata and viewing history have their own sizes, retention periods, and indexing costs.

**Inventory growth** estimates how much storage is added over time. In a separate example with **100,000 uploads/day at 500 MB each**, incoming files add **50 TB/day**, or **1.5 PB over 30 days** if all are retained. That figure covers the uploaded files before adding encoded renditions, replicas, or backups.

> **Storage result.** **480 TB** for one stored representation of each of the 160,000 playables.

### Bandwidth and Concurrent Streams

1. **Daily volume.** At **10M viewers × 3 sessions × 3 GB**, viewers receive **90 PB/day**.
2. **Average concurrency.** **30M sessions × 1.5 hours = 45M viewer-hours/day**. Dividing by **24 hours** gives **1.875M simultaneous streams on average**. The baseline assumes **3M** at peak. A peak of **1M** would be below the calculated average for this workload.
3. **Peak delivery rate.** The average stream transfers **3 GB × 8 ÷ 5,400 seconds ≈ 4.44 Mb/s**. If the bitrate mix stays similar at peak, multiply the unrounded rate by **3M concurrent streams** for approximately **13.33 Tb/s** across the serving CDN edges.

Use the resulting estimate for traffic from edges to viewers. Size origin traffic and scheduled edge fills separately based on content placement, cache behavior, and demand by region. [CDN](#cdn)

**Separate high-volume scenario.** At **1B views/day × 500 MB delivered per view**, daily transfer is **500 PB**. Multiply by 8 to convert bytes to bits, then divide by **86,400 seconds** to get **46.3 Tb/s on average**.

> **Bandwidth and concurrency result.** **90 PB/day** delivered to viewers, **1.875M concurrent streams on average**, and **13.33 Tb/s** of edge delivery at the assumed peak of **3M streams**.

### Requests per Second

- **Playback starts** reach the playback API. With **30M starts/day**, the average is **30M ÷ 86,400 ≈ 347 starts/s**.
- **Video segment requests** go to the CDN. At peak, **3M streams ÷ 4 seconds per segment = 750,000 video segment requests/s**, assuming one video segment request per stream every four seconds on average. Budget audio, manifests, retries, and downloads separately.
- **One billion starts per day**, if each view in the separate scenario represents one start, gives **1B ÷ 86,400 ≈ 11,574 starts/s on average**.

Measure peak rates by endpoint and region. A release can create a burst of playback starts, while streams already playing continue to generate segment requests.

> **Request rate result.** **347 average playback starts/s** at the API and **750,000 peak video segment requests/s** at the CDN.

### Server Estimation

**Playback API.** Divide peak playback starts per second by the sustainable starts per second of one instance, then round up. Test instance capacity with representative traffic at the required latency. For example, an illustrative peak of **1,000 starts/s** and a tested capacity of **250 starts/s per instance** give **4 serving instances**. Deploying **2 instances in each of 3 zones** leaves 4 if one zone fails, assuming the remaining zones and dependencies can absorb the traffic.

**CDN edges.** For each region, divide peak media bandwidth by tested bandwidth per edge server. Also divide peak simultaneous streams by tested simultaneous streams per edge server. Take the larger count, round up, and add capacity for failures. Verify that the servers can sustain both limits under the same playback workload. Daily active viewers measure how many people visit in a day. Peak concurrent streams measure how many streams the edges need to serve at once.

> **Server sizing result.** For the example peak of 1,000 playback starts/s, the API needs **4 serving instances**. Deploy **6 across three zones** to keep 4 available if one zone fails.

### Encoding and Recommendation Processing

| Operation | What happens |
| --- | --- |
| **Encoding** | Compresses raw or uncompressed video using a codec such as H.264 or HEVC for storage or transmission. |
| **Transcoding** | Starts with an already encoded video, decodes it, and re-encodes it to change its codec, resolution, or bitrate. Lossy re-encoding can reduce quality. |
| **Remuxing** | Copies compatible encoded streams into another container, such as MP4. This preserves the quality of the existing streams. |

See [FFmpeg on transcoding](https://ffmpeg.org/ffmpeg.html#Transcoding) and [FFmpeg on stream copying](https://ffmpeg.org/ffmpeg.html#Streamcopy).

- **Transcoding.** In this example, the service makes five playback renditions from each already encoded master. Allow one worker-hour per source hour for each rendition’s decoding and re-encoding. **100 new playables/day × 1.5 source hours × 5 renditions = 750 worker-hours/day** under that assumption. That averages **31.25 busy workers** if the work spreads evenly over 24 hours. Size the pool using measured transcode times, job arrival rates, and release deadlines. [AWS MediaConvert output documentation](https://docs.aws.amazon.com/mediaconvert/latest/ug/output-settings.html)
- **Recommendations.** **10M viewers × 10 requests/day = 100M requests/day**, or **about 1,157 requests/s on average**. At **100 ms per request**, the total is **10M seconds ≈ 2,778 request-hours/day** of elapsed request time. Requests can overlap and spend time waiting for other services. Size model serving from cache-miss traffic, measured throughput, and the latency target.

> **Processing result.** **750 transcoding worker-hours/day** and about **2,778 elapsed recommendation request-hours/day**.

### Scaling Decisions

| Scaling technique | What drives the decision | Capacity decision |
| --- | --- | --- |
| **Horizontal scaling** | Playback API demand approaches what the current instances can serve at the latency target. | Add application instances and distribute requests with a load balancer. Autoscale with demand and set capacity limits using tested throughput and room for zone failures. [Scaling, Failure Modes, and Recovery](#scaling-failure-modes-and-recovery) |
| **Layered caching** | Repeated reads for the same data add load to databases or the media origin. | *Implement caching at various levels (e.g., CDN, application server, database) to reduce the load on backend systems and improve performance.* Cache frequently read profile data, catalog metadata, and recommendations in the application tier. Cache popular video segments at the CDN edge. Measure cache hits and backend load. [Cache Layers](Distributed-Cache.md#cache-layers-browser-cdn-and-application) |
| **CDN** | Viewers are geographically spread out and media delivery needs substantial bandwidth. | Place popular media at edge servers close to viewers before demand spikes. Check startup latency and origin traffic to see how well placement is working. [CDN](#cdn) |
| **Database sharding (row-wise)** | One database instance is approaching its storage or write capacity. | Shard viewing-history rows by `profile_id` so different database nodes handle history for different sets of profiles. *For example, in a range-based example with numeric profile IDs, Server A stores history for IDs `1–1,000,000` and Server B stores history for IDs `1,000,001–2,000,000`.* [Partitioning and Sharding](Databases-and-Storage.md#partitioning-and-sharding) |
| **Database replication** | The database must recover from a server or zone failure. | Keep copies across failure domains and test failover. Use replicas to distribute reads where consistency requirements allow. [Scaling, Failure Modes, and Recovery](#scaling-failure-modes-and-recovery) |
| **Worker and model-serving scaling** | Encoding jobs queue up or recommendation latency rises. | Scale encoding workers using queue age and release deadlines. Scale recommendation serving using cache misses, request latency, and measured model throughput. [Video Service](#video-service) · [Recommendation Service](#recommendation-service) |

**Vertical partitioning** splits a record’s columns into related tables. For example, keep frequently read title fields in one table and large descriptions in another, using `title_id` in both. Both tables can live in the same database. [Horizontal and Vertical Partitioning](Databases-and-Storage.md#horizontal-and-vertical-partitioning)

**Ongoing infrastructure planning.** Use these estimates to size the initial infrastructure. Regular monitoring, performance analysis, and capacity planning help the service adapt as requirements change. Track peak traffic by region, viewing duration, delivered bitrates, and growth in accounts and catalog size. Compare observed performance with the latency and playback-quality targets. Use those measurements to update the forecast and decide when to add storage, CDN capacity, or compute.

## High-Level Design

### 1. System Architecture

> **The application coordinates playback. The CDN delivers media to the player.** Background workers prepare content and process viewing events.

- **Client and player.** Viewers browse, search, and manage profiles in a web browser or an app on iOS, Android, a smart TV, or a gaming console. The player streams video from the CDN and reports viewing progress and playback events.
- **Regional load balancer and API gateway.** The API gateway gives viewer apps one entry point for backend API calls. A regional load balancer distributes those calls among healthy gateway instances. The gateway validates the session, applies rate limits, and routes each request to the responsible service.
- **Video Service.** The publisher registers an upload with the Asset API and sends the original video directly to Amazon S3. Encoding Workers create and verify versions in several formats, resolutions, and bitrates, then store the playback packages in S3. The player uses **adaptive streaming** to switch between versions as network speed and buffer level change. The Playback API checks the profile, subscription, and title rights before granting streaming access.
  - **Digital Rights Management (DRM)** controls which devices can play protected videos and under what conditions. For example, a TV can download encrypted video segments from the CDN, but it needs a valid license from the License API to decrypt and play them. The license can set a time limit on playback.
- **User Service.** Delegates registration and sign-in to the identity provider, which protects credentials. The User Service checks which profiles the account can access and manages each profile’s watchlist, ratings, viewing history, and resume positions.
- **Recommendation Service.** Uses machine learning to rank movies and shows for each profile. Viewing history, ratings, preferences, and interactions such as skips help determine which titles appear in personalized rows.
- **Catalog Service and Search Service.** Catalog owns title metadata and rights. Search indexes titles, descriptions, cast, genres, and tags for keyword searches. **Autocomplete** suggests titles as the viewer types. **Fuzzy matching** helps find a title even when the viewer misspells it.
- **Billing and Subscription Service.** Lets viewers check their plan, upgrade, downgrade, cancel, and view invoices. It manages recurring billing, reconciles charges with the payment provider, and tells the Playback API whether the subscription allows streaming.
- **Analytics and Reporting Service.** Uses viewing and playback quality events to report which titles are popular and where playback stalls. Teams can use these reports to evaluate recommendation changes and prioritize streaming improvements.
- **Notification Service.** Sends relevant release and account updates to opted-in viewers.
- **Databases and Redis.** Services own their durable records. Redis caches frequently read results such as catalog data and recommendation rows.
- **Work queue and Kafka.** Encoding workers claim jobs from an Amazon SQS Standard queue. Kafka retains viewing and catalog events for consumers that update history, analytics, recommendation features, and search projections.
- **Object storage and CDN.** Object storage holds masters, packaged video, audio, subtitles, thumbnails, and manifests. CDN edge servers store and deliver published media near viewers.
- **Monitoring and Logging.** Centralizes logs, metrics, and traces from the gateway, services, and workers. Dashboards and alerts also track queue delays, storage health, and CDN errors so operators can investigate problems such as a rise in failed playback starts.

**Netflix in practice.** Netflix’s published architecture describes application services on AWS and media delivery through Open Connect. Open Connect Appliances (OCAs) are deployed inside eligible ISP networks and at interconnection sites. The diagram illustrates a reference design for a similar service. [Netflix cloud migration](https://about.netflix.com/en/news/completing-the-netflix-cloud-migration) · [Open Connect](https://openconnect.netflix.com/en/)

> **Context** shows who uses the system and which other systems it depends on. **Containers** show the applications and data stores inside it. **Deployment** shows where their instances run. **Dynamic** diagrams show how those parts work together during a particular story.

#### C4 System Context

Start with the people and systems around the streaming service. Viewers browse and request playback. Publishers supply the content. In this reference design, external providers handle CDN delivery, payment processing, and notification delivery. The viewer's device streams directly from the managed CDN. [C4 System Context](https://c4model.com/diagrams/system-context)

![C4 System Context for the Netflix-like streaming service. Viewers and publishers use the service, which works with external CDN, payment, and notification providers. The viewer also streams directly from the CDN.](assets/netflix/c4-system-context.svg)

[PlantUML source](assets/netflix/c4-system-context.puml)

#### C4 Container Diagram

Open the streaming service boundary to see where each responsibility lives. A **C4 container** is an application or data store, such as a TV app, a playback API, or a database. The **Video Service** group brings together the separately running upload API, encoding workers, and playback and license APIs. The **API Gateway** box shows **Zuul**, Netflix’s published gateway example. [C4 Container diagram](https://c4model.com/diagrams/container) · [Netflix’s Zuul 2 announcement](https://netflixtechblog.com/open-sourcing-zuul-2-82ea476cb2b3)

Follow the two arrows from **Viewer Apps and Player**. The player uses **REST over HTTPS** to request a session through the gateway. Once the Playback API grants streaming access, the player **streams video directly from the managed CDN** by fetching the manifest and then the video segments.

![C4 Container diagram. The player calls the Zuul gateway for streaming access from the Video Service, then fetches the manifest and video segments directly from the managed CDN. Monitoring and Logging receives telemetry from representative services.](assets/netflix/c4-containers.svg)

[Open full-size SVG](assets/netflix/c4-containers.svg) · [PlantUML source](assets/netflix/c4-containers.puml)

> **Where are the application servers?**
>
> The backend services behind the gateway do the work of application servers. They run business logic, call other services, and read or update their own data. For example, when a viewer changes plans, the gateway routes the request to Billing. When the viewer presses Play, the Playback API asks Billing whether the plan allows streaming.
>
> We can **scale horizontally** by running more copies of a busy service. If searches surge, we can add Search Service pods without adding Billing pods. The [production deployment diagram](#c4-deployment-diagram-production) shows where these applications run in Kubernetes.

**Two uses of telemetry.** The player reports playback quality events through Event Intake to Kafka. Analytics and Reporting uses them to track trends by title, device, or region. For an active incident, Monitoring and Logging helps the on-call engineer connect a spike in startup errors with playback logs and traces. The dotted arrows show sample telemetry connections. For example, an alert can lead to a failed rights check in a playback trace.

#### C4 Deployment Diagram (Production)

This example places one Kubernetes cluster in a cloud region, with **worker nodes** in two availability zones. A worker node is a physical or virtual machine. A **pod** runs one or more containers together on a single node. The diagram shows gateway and application pods in both zones. The regional load balancer routes application requests to healthy gateways. Encoding and event consumer pods run in separate worker pools that can scale independently of the APIs. [C4 Deployment diagrams](https://c4model.com/diagrams/deployment)

![Production C4 deployment diagram. The viewer sends API requests through a regional load balancer to gateway and application pods on Kubernetes worker nodes in two availability zones. The viewer requests video directly from the managed CDN. Background worker pods use regional messaging and media storage.](assets/netflix/c4-production-deployment.svg)

[Open full-size SVG](assets/netflix/c4-production-deployment.svg) · [PlantUML source](assets/netflix/c4-production-deployment.puml)

The databases, Redis, Kafka, encoding queue, and object storage expose regional endpoints outside the application cluster. Both application replicas use the same regional data services. The diagram traces those connections from the zone A replica. Each stateful service has its own replication and failover design. The player reaches the external CDN edge directly for manifests and segments. See [Scaling, Failure Modes, and Recovery](#scaling-failure-modes-and-recovery) for zone and regional failure handling.

The deployment diagram uses **Application APIs** and **Event consumers** as labels for groups of workloads. The container view names those services individually. In the collaboration diagrams, **Account and viewing APIs** includes User and Billing responsibilities, and **Catalog and discovery APIs** includes Catalog, Search, and Recommendation responsibilities. Browse uses discovery; playback authorization checks the owning Billing and Catalog services.

### 2. Request Flow

#### What Happens When You Press Play?

The Video Service’s **Playback API grants streaming access** for *Harbor Lights*. The TV player then **streams video directly from the CDN** by fetching the manifest and requesting video segments as it plays. Follow the [sequence-style diagram](#c4-dynamic-diagram-sequence-style) to see the calls in time order, or follow the numbered arrows in the [collaboration-style diagram](#c4-dynamic-diagram-collaboration-style) to see which parts handle each stage.

<a name="play-and-resume-sequence"></a>

#### C4 Dynamic Diagram (Sequence Style)

Follow the same *Harbor Lights* session across services. The diagram shows the services that handle each call. Client API calls pass through the gateway shown in the container diagram. After playback starts, the viewing service saves the resume position and event intake sends viewing events to Kafka. As soon as the checkpoint is available, the phone can read it and request its own authorized playback session. Event processing can catch up independently. [C4 Dynamic diagrams](https://c4model.com/diagrams/dynamic)

![PlantUML sequence for Harbor Lights. The TV gets playback access and a DRM license when required, then streams directly from the CDN. Viewing saves the resume checkpoint while Event Intake publishes to Kafka. The phone reads the checkpoint and opens a new session.](assets/netflix/play-and-resume-sequence.svg)

[Open full-size SVG](assets/netflix/play-and-resume-sequence.svg) · [PlantUML source](assets/netflix/play-and-resume-sequence.puml)

#### C4 Dynamic Diagram (Collaboration Style)

Follow *Harbor Lights* from upload to viewing and resume. The first number on each arrow identifies the panel. Within panel 4, **4a** saves and resumes playback while **4b** sends viewing events for background processing. [C4 dynamic diagram styles](https://c4model.com/diagrams/dynamic)

![Panel 1. The publisher registers and uploads the master. The Asset API schedules verified work, encoding workers create the approved package, and the media becomes available to the external CDN edge.](assets/netflix/playback-c4-collaboration-prepare.svg)

![Panel 2. The TV browses and requests playback. The Playback API checks account access, title rights, and package eligibility before granting streaming access and returning the TV session and manifest access.](assets/netflix/playback-c4-collaboration-authorize.svg)

![Panel 3. The TV streams directly from the external CDN edge by fetching the manifest and video segments. For protected media, it exchanges a DRM challenge and license with the application.](assets/netflix/playback-c4-collaboration.svg)

![Panel 4. One path saves TV progress so the phone can read it and request its own session. An independent path sends viewing events through Event Intake and Kafka to background consumers.](assets/netflix/playback-c4-collaboration-resume.svg)

[PlantUML source for all four panels](assets/netflix/playback-c4-collaboration.puml)

**How to read this diagram**

| Arrows | What happens |
| --- | --- |
| **1.1–1.3 · Upload the master** | The publisher asks the **Asset API** for upload access, uploads the **master** (the original media file) to object storage, and confirms the file version and checksum. The Asset API verifies the upload. |
| **1.4–1.7 · Prepare the media** | The Asset API saves the verified job and an **outbox entry** telling a relay to send the job to the encoding work queue. A worker claims it, reads the master, and builds, verifies, and stores the media package. Once published, the package is available to the **CDN edge**, a server that delivers media near viewers. |
| **2.1–2.4 · Browse and press Play** | Profile `p-17` uses the TV app to browse or search and selects *Harbor Lights*. The **load balancer** picks a healthy gateway instance. The **API gateway** validates and routes calls to catalog and discovery for browsing, or to playback for the selected video `pl-101` and the TV’s capabilities. |
| **2.5–2.7 · Authorize streaming** | The Playback API checks the profile and subscription with the account APIs, then checks title rights and territory with the catalog. It selects a compatible published package and an eligible CDN edge. It grants streaming access by returning `ps-481-tv` (the TV’s **playback session ID**) and short-lived manifest access through the gateway and load balancer. |
| **3.1–3.4 · Get the playback guide and license** | The TV asks the CDN for the **manifest**, which lists available qualities and tells the player how to find the media. For protected content, the TV also sends a challenge through the gateway to the license service. The returned **DRM license** lets that device play the encrypted media under the applicable rules. |
| **3.5–3.6 · Stream video from the CDN** | The TV streams video by requesting successive **segments**, short pieces of encoded media, directly from the CDN. It starts playback once enough media is buffered and uses its connection speed and buffer to choose the quality of later segments. |
| **4a.1–4a.4 · Resume on the phone** | The TV sends its session, update sequence, and position to the viewing service. The service commits a **checkpoint** (the saved resume position) in durable storage. The phone asks the viewing service for that saved position, then requests its own authorized playback session. |
| **4b.1–4b.3 · Process viewing events** | The TV sends play and quality events to **Event Intake**, which validates and appends them to **Kafka**, a retained event log. Background consumers use those events to build watch history, measure playback quality, and update recommendation features. |

> **The phone can resume from the saved checkpoint while Kafka consumers are still processing viewing events.**

The [sequence-style diagram](#c4-dynamic-diagram-sequence-style) shows the denial path, optional license exchange, and acknowledgments. The [Video Service](#video-service) and [CDN](#cdn) sections explain the playback contracts and delivery fallback.

<a name="3-data-flow"></a>

### 3. Data Architecture

The data architecture shows **which service owns each dataset, where it is stored, and how downstream copies are made**. An authoritative record is the source used to make decisions or recover state. Derived data is built from source records or retained events. Cached copies can be repopulated from their upstream sources.

![PostgreSQL holds accounts, rights and package metadata. Cassandra stores progress and history. S3 supplies media to CloudFront. Kafka consumers update history, Elasticsearch, Iceberg analytics and Feast features. Redis serves current features and cached results.](assets/netflix/data-architecture.svg)

[Open full-size SVG](assets/netflix/data-architecture.svg) · [PlantUML source](assets/netflix/data-architecture.puml)

**Why choose these stores?** Read each storage box from top to bottom for the data, the technology in brackets, and the responsible service. The CDN box shows Netflix’s equivalent. These choices describe our reference design. [Technology Choices](#technology-choices) lists Netflix’s published examples separately.

| Technology | Why it fits this workload |
| --- | --- |
| **PostgreSQL** | Transactions and constraints keep related records consistent. For example, the Video Service can publish a package and its file references together once it verifies the files in S3. |
| **Apache Cassandra** | Frequent progress writes and history reads have predictable keys. Look up a checkpoint by profile and playable ID, or read a profile’s recent history by time bucket. |
| **Amazon S3 and CloudFront** | S3 holds the large original files and finished packages. CloudFront caches published segments near viewers so repeated plays reduce traffic to S3. Netflix operates its own [Open Connect CDN](#cdn). |
| **Apache Kafka** | Independent consumers can replay retained events to rebuild a search index or recompute viewing statistics without delaying playback. |
| **Elasticsearch** | A searchable copy of the catalog supports partial titles and misspellings. The Catalog Service still decides which titles are available. |
| **Apache Iceberg on S3** | Iceberg organizes files in S3 as tables. Analysts can compare buffering rates across devices over a month without querying the live checkpoint store. |
| **Feast with Redis and S3** | Feast manages the inputs to the recommendation model. Training reads [historical features from S3](https://docs.feast.dev/reference/data-sources/file), while live ranking reads [current values from Redis](https://docs.feast.dev/reference/online-stores/redis). |
| **Redis for cached results** | Reuse a catalog entry or a ranked row to avoid repeating work. A profile’s recent viewing count is a model **input**. The ordered list of suggested movies is a cached **output**. |

For *Harbor Lights*, the viewing service writes the TV's accepted checkpoint and reads it when the phone asks where to resume. Kafka consumers can build watch history and update recommendation features later. Retain source records and events needed for recovery and replay. The [data model and ER diagrams](#designing-the-data-model) show the entities and how they relate.

- **Catalog and account data.** The owning services store account, subscription, profile, and catalog records. Search reads a catalog projection, and Redis serves eligible cached reads. Playback checks current entitlement and title rights before granting access. [Supporting Services](#supporting-services)
- **Media files.** The encoding work queue feeds workers that validate and store versioned packages in object storage. A generic pull-through CDN can fetch missing media via the origin, while Open Connect primarily fills embedded appliances ahead of demand and can steer viewers to another eligible appliance or site. [CDN](#cdn) · [Open Connect fill patterns](https://openconnect.zendesk.com/hc/en-us/articles/360035618071-Fill-patterns)
- **Resume checkpoints.** The player sends the session ID, sequence, and position to the progress API. The viewing service commits the accepted checkpoint so another device can resume from it. [User Service](#user-service)
- **Viewing events.** Event intake writes plays, completions, and quality signals to Kafka. Independent consumers build watch history, aggregate quality metrics, and update recommendation features. [Recommendation Service](#recommendation-service)
- **Recommendations and notifications.** Updated features can improve future browse requests. The recommendation service serves eligible rows and can reuse cached results. Notification workers consume relevant release and account events and check viewer opt-in before sending. [Supporting Services](#supporting-services)

### Technology Choices

The reference design column explains the technology choices in the [C4 Container Diagram](#c4-container-diagram). The diagram shows Netflix’s documented gateway, Zuul, as an example gateway product. Netflix’s publications describe specific products or workloads at the time of publication.

| Container or dependency | Responsibility | Reference design technology | Published Netflix example |
| --- | --- | --- | --- |
| **Viewer Apps and Player** | Browse, stream, adapt video quality, and report progress. | React and JavaScript for web, Kotlin for Android, Swift for iOS, and platform players on TV and consoles. | React in the web playback UI (2018), Kotlin in the member Android client (2020), and Kotlin/Swift in Studio mobile work (2020). [Web playback UI](https://netflixtechblog.com/modernizing-the-web-playback-ui-1ad2f184a5a0) · [Member Android app](https://netflixtechblog.com/seamlessly-swapping-the-api-backend-of-the-netflix-android-app-3d4317155187) · [Studio mobile apps](https://netflixtechblog.com/netflix-android-and-ios-studio-apps-kotlin-multiplatform-d6d4d8d25d23) |
| **API Gateway** | Validate sessions, apply rate limits, and route calls. | REST over HTTPS through **Kong Gateway** on Kubernetes or **Amazon API Gateway** as a managed AWS service. | Netflix built its cloud gateway **Zuul** internally and open-sourced Zuul 2 in 2018. It also documented federated GraphQL for member mobile APIs (migration in 2022) and Spring Boot with DGS for Studio GraphQL services (2020). [Zuul 2](https://netflixtechblog.com/open-sourcing-zuul-2-82ea476cb2b3) · [Mobile GraphQL migration](https://netflixtechblog.com/migrating-netflix-to-graphql-safely-8e1e4d4f1e72) · [Spring Boot and DGS](https://netflixtechblog.com/how-netflix-scales-its-api-with-graphql-federation-part-2-bbe71aaec44a) |
| **Asset API** | Register uploads, verify the object, and create a preparation job. | Java and Spring Boot, with scoped Amazon S3 uploads and a transactional outbox. | Netflix documents Cosmos for media workflows (2024). Exact publisher-facing API implementation unconfirmed. [Cosmos video pipeline](https://netflixtechblog.com/rebuilding-netflix-video-processing-pipeline-with-microservices-4e5e6310e359) |
| **Encoding Workers** | Transcode, package, and verify renditions before publication. | FFmpeg and media packagers for HLS or MPEG-DASH. | Netflix documented FFmpeg in a source-media encoding workflow (2019), Cosmos encoding (2024), and Stratum for encoding, packaging, and quality scoring (2026). [MezzFS](https://netflixtechblog.com/mezzfs-mounting-object-storage-in-netflixs-media-processing-platform-cda01c446ba) · [Cosmos](https://netflixtechblog.com/rebuilding-netflix-video-processing-pipeline-with-microservices-4e5e6310e359) · [Stratum](https://netflixtechblog.com/netflix-stratum-media-processing-automated-container-right-sizing-ddf9aa68a801) |
| **Playback and License APIs** | Verify rights, return manifest access, and issue device-compatible licenses. | Java and Spring Boot, HLS or MPEG-DASH manifests, and device-compatible DRM. | Netflix describes playback manifests, CDN selection, and player adaptation for its live workflows (2025). Exact on-demand session and license service implementation unconfirmed. [Netflix live delivery](https://netflixtechblog.com/behind-the-streams-live-at-netflix-part-1-d23f917c2f40) |
| **User Service** | Own sign-in, profiles, watch history, and resume progress. | Java and Spring Boot. Use OpenID Connect for sign-in and OAuth 2.0 for delegated API access. OpenID Connect ID tokens are JWTs. [OpenID Connect](https://openid.net/developers/how-connect-works/) | Cassandra supports workloads including sign-ups and viewing histories (2024). Exact member authentication implementation unconfirmed. [Netflix key-value data layer](https://netflixtechblog.com/introducing-netflixs-key-value-data-abstraction-layer-1ea8a0a11b30) |
| **Billing and Subscription Service** | Manage plans and invoices, reconcile charges, and report entitlements. | Java and Spring Boot, PostgreSQL for billing records, and a payment provider. | Netflix documented MySQL for parts of billing and Cassandra for subscription processing during its AWS migration (2016). Current service implementation unconfirmed. [Billing migration](https://netflixtechblog.com/netflix-billing-migration-to-aws-451fba085a4) |
| **Catalog Service** | Own title metadata, release status, and territory rights. | Java and Spring Boot with PostgreSQL. | Netflix describes existing catalog metadata capabilities behind AI Discover (2026). Exact catalog and rights storage implementation unconfirmed. [Engineering AI Discover](https://netflixtechblog.com/engineering-ai-discover-e244944cdc38) |
| **Search Service** | Build a searchable catalog projection and serve title queries. | Java and Spring Boot with Elasticsearch for text matching, suggestions, and typo tolerance. | Netflix documents Elasticsearch in a creative search index (2019). Exact member title-search backend unconfirmed. [GraphQL Search Indexing](https://netflixtechblog.com/graphql-search-indexing-334c92e0d8d5) |
| **Recommendation Service** | Retrieve candidates, rank them, and serve eligible personalized rows. | Python model serving, versioned feature data, and Redis for cached rows. | Netflix publishes how its personalization foundation model supports other ranking applications (2025) and describes Metaflow in its ML tooling (2019). [Personalization foundation model](https://netflixtechblog.com/integrating-netflixs-foundation-model-into-personalization-applications-cf176b5860eb) · [Metaflow](https://netflixtechblog.com/open-sourcing-metaflow-a-human-centric-framework-for-data-science-fa72e04a5d9) |
| **Event Intake** | Validate and accept playback and viewing event batches. | HTTPS API and Kafka producer. | Netflix describes its gateway writing member actions to Kafka for downstream processing (2025). [Member-event ingestion](https://netflixtechblog.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-1-ingesting-and-processing-data-80113e124acc) |
| **Analytics and Reporting Service** | Aggregate viewer behavior and quality events for reporting. | Flink consumers and governed analytical storage such as Iceberg tables. | Netflix describes Kafka, Flink, and Iceberg together in its real-time graph pipeline (2025). Exact business reporting stack unconfirmed. [Netflix real-time data pipeline](https://netflixtechblog.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-1-ingesting-and-processing-data-80113e124acc) |
| **Notification Service** | Send relevant release and account messages with viewer consent. | Kafka consumer and delivery adapters. | Exact notification service implementation unconfirmed. |
| **Monitoring and Logging** | Collect operational metrics, logs, and traces for diagnosis and alerting. | OpenTelemetry instrumentation, Prometheus metrics, Grafana dashboards, and centralized log and trace stores. | Netflix documents Atlas for telemetry, Radar for alerts, and its platform for metrics, events, logs, and traces (2026). [Netflix observability](https://netflixtechblog.com/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale-421392cf5adf) |
| **Service-owned stores** | Store authoritative records and searchable copies with clear ownership. | PostgreSQL for accounts, subscriptions, and catalog rights. Cassandra for viewing state and Elasticsearch for the search projection. | Netflix documents Cassandra and DynamoDB through its key-value abstraction (2024). Database ownership in the reference design follows the [data architecture](#3-data-architecture). [Netflix key-value data layer](https://netflixtechblog.com/introducing-netflixs-key-value-data-abstraction-layer-1ea8a0a11b30) |
| **Discovery cache** | Avoid repeated catalog and recommendation reads. | Redis with expiring, rebuildable entries. | Netflix documents its Memcached-based EVCache. [EVCache announcement](https://netflixtechblog.com/announcing-evcache-distributed-in-memory-datastore-for-cloud-c26a698c27f7) · [Netflix EVCache repository](https://github.com/Netflix/EVCache) |
| **Retained event log** | Let consumers independently read and replay viewing and catalog events. | Apache Kafka. | Kafka is documented in Keystone (2018) and in Netflix’s member-event pipeline (2025). [Keystone](https://netflixtechblog.com/keystone-real-time-stream-processing-platform-a3ee651812a) · [Member-event ingestion](https://netflixtechblog.com/how-and-why-netflix-built-a-real-time-distributed-graph-part-1-ingesting-and-processing-data-80113e124acc) |
| **Encoding work queue** | Dispatch preparation jobs to available workers. | Amazon SQS Standard. Workers poll for jobs, delete messages after recording success, and process retries safely using the job ID. Repeated failures go to a dead-letter queue. [SQS Standard queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html) · [Visibility timeout and retries](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) | Stratum schedules media work as batch jobs on Titus (2026). Exact encoding queue implementation unconfirmed. [Stratum](https://netflixtechblog.com/netflix-stratum-media-processing-automated-container-right-sizing-ddf9aa68a801) |
| **Media storage** | Keep masters and approved versioned playback packages. | Amazon S3 object storage. | Netflix documented S3 for source media in its encoding workflow (2019). [MezzFS](https://netflixtechblog.com/mezzfs-mounting-object-storage-in-netflixs-media-processing-platform-cda01c446ba) |
| **Managed CDN** | Deliver manifests and media segments to the player. | HTTPS edge delivery, for example with Amazon CloudFront. [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) | Netflix operates **Open Connect**. Its appliance documentation lists FreeBSD and NGINX. [Open Connect](https://openconnect.netflix.com/en/) · [Open Connect Appliances](https://openconnect.netflix.com/en/appliances/) |
| **Payment provider** | Process and reconcile payments. | HTTPS API and verified webhooks. | Netflix describes integrations with regional payment processors (2016). Exact provider set and interfaces vary by market and are outside the example. [Netflix billing migration, part II](https://netflixtechblog.com/netflix-billing-migration-to-aws-part-ii-834f6358126) |
| **Notification delivery providers** | Deliver messages to devices or email addresses. | APNs, FCM, or email delivery. | Exact delivery tooling unconfirmed. |
| **Regional deployment** | Place gateway and application replicas behind a load balancer and scale worker pools independently. | AWS, Docker-built OCI images, and Kubernetes. See the [production deployment diagram](#c4-deployment-diagram-production). | Netflix documents its Kubernetes-based **Titus** platform on AWS EC2 and OCI images for Stratum workloads (2026). [Titus](https://netflixtechblog.com/single-tenant-titus-vm-level-isolation-on-a-multi-tenant-container-platform-6d8b1909d163) · [Stratum](https://netflixtechblog.com/netflix-stratum-media-processing-automated-container-right-sizing-ddf9aa68a801) |

**Gateway placement depends on the product.**

- **Kong Gateway** fits the production diagram. The viewer calls the regional load balancer, which forwards API traffic to Kong replicas on Kubernetes. The platform team operates those replicas and configures routes and plugins. [Kong on Kubernetes](https://developer.konghq.com/gateway/install/kubernetes/on-prem/)
- **Amazon API Gateway** gives the viewer an AWS-managed API endpoint. One deployment connects it through a VPC link to an internal Application Load Balancer that forwards requests to the application services. [AWS private integrations for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/private-integration.html)

## Low-Level Design

The [high-level design](#high-level-design) shows which services work together. **Low-level design (LLD)** opens one service at a time. When the viewer presses Play, which part checks the subscription? What does the TV receive? What happens if the check times out?

Follow *Harbor Lights* from the publisher’s upload to profile `p-17` watching on a TV, resuming on a phone and seeing new suggestions.

| Design artifact | Question it answers |
| --- | --- |
| [C4 Container diagram](#c4-container-diagram) | Which applications and stores run separately? |
| [C4 Component diagram](https://c4model.com/diagrams/component) | Which parts inside one container do the work? |
| [C4 Dynamic diagram, collaboration style](https://c4model.com/diagrams/dynamic) | Which parts interact? Follow the numbered arrows and matching table. |
| Sequence diagram | In what order do requests and replies occur? Expand each workflow for alternative paths. The sequence numbers count individual messages. |
| OpenAPI specification | What can a caller send and what can it receive? |
| Class diagram | Which interfaces and methods implement a responsibility? |
| Activity or state diagram | Which decisions move a process forward? Which states can an object enter? |

### Reading the OpenAPI Contract

The [OpenAPI 3.1 YAML](assets/netflix/openapi.yaml) describes **26 HTTP operations** in this study design. Download it and import it into [Swagger Editor](https://editor.swagger.io/) or load it in Swagger UI. Expand an operation, inspect the parameters and follow a `$ref` to its reusable schema. The YAML excerpts below show selected entries under `paths`. The example host is fictional.

- **Callers.** The publisher contacts the Asset API. Viewer requests go through the gateway, even where a diagram shortens the path. After provider registration or sign-in, the client exchanges a code for an access token and sends it as `Authorization: Bearer <token>`. Services check account, profile and resource permissions on every protected operation.
- **Retries.** On asset, session and profile creation, send an `Idempotency-Key`. Repeating the same request with that key returns the original result for that caller and operation. Changed input with the same key causes a conflict. Paginated reads use `limit` (1–50, default 10) and the previous response’s `nextCursor` as `cursor` with unchanged filters.
- **Errors.** Read the `application/problem+json` body. Correct invalid input (400), renew authentication (401), respect a denial (403), handle missing data (404), resolve conflicts (409) or reduce an oversized batch (413). For 429, respect `Retry-After` when supplied. Retry temporary failures (503) only within a deadline and with safe retry semantics.
- **Other protocols.** The identity provider handles its own redirects. S3 multipart uploads and CDN downloads use separate delivery grants. SQS carries jobs and Kafka carries events. The application contract covers the HTTP calls that initiate or report this work.

### Video Service

A publisher provides one master recording. **Storage** keeps that original safe. **Transcoding** makes versions for different devices and connection speeds. **Streaming** lets an eligible viewer fetch the right version from the CDN.

#### Video Service Components

The [container diagram](#c4-container-diagram) groups three separately running containers under Video Service. Each diagram below opens one of them. A component is a responsibility inside that container.

| Responsibility | Where it lives |
| --- | --- |
| API layer | Upload and playback controllers handle publisher and viewer requests separately. |
| Encoding manager | The Asset API schedules jobs. Workers claim them and coordinate publication. |
| Encoding service | Workers transform the original and verify the result. |
| Stream manager | The session coordinator grants access to a compatible package. |
| Cache manager | Catalog caches metadata in Redis. The CDN caches segments. |
| Distributed storage and metadata database | S3 holds media bytes. PostgreSQL holds object references and job state. |

**Asset API.** What must be true before encoding can begin?

![C4 Component diagram for Asset API. The table below explains each component.](assets/netflix/lld-asset.svg)

[Full-size SVG](assets/netflix/lld-asset.svg) · [PlantUML source](assets/netflix/lld-asset.puml)

| Component | Responsibility |
| --- | --- |
| Upload controller | Accepts metadata and returns status. |
| Publisher authorization | Checks publisher and asset ownership. |
| Upload manager | Scopes upload access to one object. |
| Object verifier | Checks version, size and checksum. |
| Metadata repository | Commits job and outbox together. |
| Job scheduler | Identifies one job per source and recipe. |
| Outbox relay | Publishes pending jobs and marks them sent. |

**Encoding Workers.** How does a verified master become a package the player can use?

![C4 Component diagram for Encoding Workers. The table below explains each component.](assets/netflix/lld-encode.svg)

[Full-size SVG](assets/netflix/lld-encode.svg) · [PlantUML source](assets/netflix/lld-encode.puml)

| Component | Responsibility |
| --- | --- |
| SQS consumer | Claims jobs and handles retries. |
| Source reader | Reads the verified master. |
| Transcoder | Produces aligned renditions. |
| Media packager | Builds tracks, segments and manifests. |
| Encryption component | Protects segments when required. |
| Quality validator | Checks output integrity and coverage. |
| Publication coordinator | Promotes only approved versions. |

**Playback and License APIs.** Can this profile play this title on this device, here and now?

![C4 Component diagram for Playback and License APIs. The table below explains each component.](assets/netflix/lld-play.svg)

[Full-size SVG](assets/netflix/lld-play.svg) · [PlantUML source](assets/netflix/lld-play.puml)

| Component | Responsibility |
| --- | --- |
| Playback controller | Validates the session request. |
| Session coordinator | Assembles a playback grant. |
| Entitlement checker | Verifies profile, plan and rights. |
| Package resolver | Matches approved tracks to the device. |
| CDN selector | Chooses an eligible delivery endpoint. |
| Manifest access generator | Scopes access to a package and expiry. |
| DRM license handler | Checks policy and returns a license. |
| Session repository | Binds device, package and epoch. |

#### Video API Design

Use `GET /v1/catalog/{titleId}` for viewer-facing title details. A publisher checking an encoding failure needs the asset status instead.

| Caller | Operation | Input and purpose | Success | Common errors |
| --- | --- | --- | --- | --- |
| Publisher | `POST /v1/assets` | Register playable ID, format, size in bytes and SHA-256 checksum | 201 asset ID and temporary upload instructions | 403, 409 |
| Publisher | `POST /v1/assets/{assetId}/complete` | Confirm S3 version and checksum | 202 job ID and status URL | 400, 409 |
| Publisher | `GET /v1/assets/{assetId}` | Check owned asset | 200 state and optional safe failure reason | 403, 404 |
| Player | `POST /v1/playback-sessions` | Supply profile, playable and device class | 201 session, package version, manifest URL, expiry and optional license URL | 403, 503 |
| Player | `POST /v1/playback-sessions/{sessionId}/license` | Send binary DRM challenge for this session | 200 binary license | 403, 404 |

**OpenAPI excerpt** · [Complete contract and referenced schemas](assets/netflix/openapi.yaml)

```yaml
/v1/playback-sessions:
  post:
    operationId: startPlayback
    parameters:
    - $ref: '#/components/parameters/Idempotency-Key'
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/SessionRequest'
    responses:
      '201':
        description: Created
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Session'
```

#### Video Upload and Storage

**Register the master.** The publisher sends metadata first. A checksum is a fingerprint of the bytes that lets the service check whether the upload arrived intact. The repeated character below stands for an illustrative digest.

```json
{
  "playableId": "pl-101",
  "format": "mov",
  "sizeBytes": 6000000000,
  "checksum": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```

The `201 Created` response points to temporary multipart upload instructions.

```json
{
  "assetId": "a-101",
  "uploadUrl": "https://uploads.example.invalid/a-101",
  "expiresAt": "2030-01-01T10:10:00Z"
}
```

**Confirm completion.** Once S3 has assembled the parts, send this body to `POST /v1/assets/a-101/complete`.

```json
{
  "objectVersion": "v7",
  "checksum": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```

The `202 Accepted` response means the job is recorded. Poll the status URL to find out when it is ready.

```json
{
  "jobId": "j-7",
  "statusUrl": "https://api.example.invalid/v1/assets/a-101"
}
```

![C4 Dynamic diagram in collaboration style. Register and upload a master. Numbered steps follow.](assets/netflix/lld-upload.svg)

[Full-size SVG](assets/netflix/lld-upload.svg) · [PlantUML source](assets/netflix/lld-upload.puml)

| Step | Interaction | What happens and why |
| --- | --- | --- |
| 1 | Publisher → Upload controller | The publisher names the playable and supplies the expected file size, format and checksum. |
| 2 | Upload controller → Publisher authorization | Verify permission to add media for this title. |
| 3 | Upload controller → Upload manager | Reserve an asset ID and an object key. Retries with the same key reuse the registration. |
| 4 | Upload manager → Publisher | Return the ID and temporary upload instructions. The controller returns the grant to the publisher. |
| 5 | Publisher → Media storage | Send the bytes directly to S3 and finish the multipart upload. |
| 6 | Publisher → Upload controller | Report the object version and checksum to the completion endpoint. |
| 7 | Upload controller → Object verifier | Compare the stored object with the expected master before scheduling work. |
| 8 | Object verifier → Job scheduler | Use the asset, source version and encoding recipe to identify the job. |
| 9 | Job scheduler → Metadata repository | Save the queued state and the pending message in one transaction. |
| 10 | Upload controller → Publisher | After commit, return HTTP 202. The publisher can poll while workers process the file. |

<details>
<summary>Sequence diagram · Register and upload a master</summary>

```mermaid
sequenceDiagram
    autonumber
    participant P as Publisher
    participant A as Asset API
    participant S as S3
    participant D as PostgreSQL
    P->>A: POST /v1/assets with idempotency key
    A-->>P: 201 with asset ID and upload grant
    P->>S: Upload parts and complete master
    S-->>P: Object version and checksum
    P->>A: POST /v1/assets/a-101/complete
    A->>S: Verify object version, size and checksum
    alt Verification fails
        A-->>P: 400 invalid upload or 409 version conflict
    else Verified
        A->>D: Commit queued job and outbox once
        D-->>A: New or existing job ID
        A-->>P: 202 with same job and status URL on retry
    end
```

</details>

An **outbox entry** is a pending message saved in the same database transaction as the job. If the relay stops before sending the message, it can resume from that record. Repeating completion for the same verified version returns the existing job.

#### Video Encoding and Transcoding

The **codec** compresses video or audio, such as AVC/H.264, HEVC, or AV1. The **container** organizes tracks and media data, such as fragmented MP4. A **rendition** is an encoded representation with particular settings. **Packaging** builds media segments and the HLS playlists or MPEG-DASH manifests that describe how the player can fetch them. Align segment boundaries at suitable decoding points for switching. Keep audio, subtitles, captions, and accessibility tracks synchronized. Encode once ahead of playback and publish only combinations supported by the intended devices.

![C4 Dynamic diagram in collaboration style. Turn the master into a playable package. Numbered steps follow.](assets/netflix/lld-encoding.svg)

[Full-size SVG](assets/netflix/lld-encoding.svg) · [PlantUML source](assets/netflix/lld-encoding.puml)

| Step | Interaction | What happens and why |
| --- | --- | --- |
| 1 | Asset API → Encoding work queue | The Asset API relay sends the committed job to SQS. It records success after confirmation. |
| 2 | SQS consumer → Encoding work queue | A worker polls the queue and checks whether this job already finished. |
| 3 | SQS consumer → Source reader | Read the exact S3 version recorded during upload. |
| 4 | Source reader → Transcoder | Produce several resolutions and bitrates with aligned switching points. |
| 5 | Transcoder → Media packager | Build segments and playlists for the supported players. |
| 6 | Media packager → Encryption component | Encrypt protected tracks during packaging. Keep keys outside the package. |
| 7 | Media packager → Media storage | Write the new files under a versioned location. |
| 8 | Media packager → Quality validator | Check that every required track and referenced segment is present and playable. |
| 9 | Quality validator → Publication coordinator | Save the verified version and a pending publication task together. Keep the prior package for rollback. |
| 10 | SQS consumer → Encoding work queue | Delete the queue message after the outcome is durable. A retry must recognize completed work. |
| 11 | Publication coordinator → Catalog Service | When approved, announce the verified package. Catalog release rules determine visibility. |

<details>
<summary>Sequence diagram · Turn the master into a playable package</summary>

```mermaid
sequenceDiagram
    autonumber
    participant R as Outbox relay
    participant Q as SQS
    participant W as Worker
    participant S as S3
    participant D as Job store
    participant C as Catalog
    R->>Q: Send job j-7
    Q-->>R: Confirm enqueue
    R->>D: Mark outbox entry sent
    W->>Q: Poll for work
    Q-->>W: Deliver job and receipt
    W->>D: Claim unfinished job
    alt Already completed
        W->>Q: Delete duplicate delivery
    else Acquired claim
        W->>S: Read verified master
        W->>W: Transcode, package and protect tracks
        W->>S: Stage version 7 and validate files
        alt Required outputs pass
            W->>D: Commit ready version and durable publication task
            W->>Q: Delete completed delivery
            W->>C: Announce approved package when released
        else Terminal error
            W->>D: Save failure and preserve prior package
            W->>Q: Delete after recording outcome
        else Transient failure
            W->>Q: Delay next attempt using visibility timeout
        end
    end
```

</details>

**Asset lifecycle.** An asset is *ready* once it passes verification. It becomes *published* when approved for release. A viewer still needs valid territory and subscription rights.

```mermaid
stateDiagram-v2
    [*] --> awaiting_upload
    awaiting_upload --> queued : Verify master and commit job
    queued --> processing : Worker claims job
    processing --> queued : Retry transient failure
    processing --> failed : Required output fails
    failed --> queued : Fix cause and retry
    processing --> ready : Verify package
    ready --> published : Approve release
    published --> withdrawn : Withdraw version
```

Use the asset, source version and recipe version as the job identity. Retry transient failures with backoff and a retry limit. Keep failed jobs available for investigation. Publish from a durable pending task so a crash after SQS acknowledgement cannot lose the release. A failed replacement leaves the previous approved version available. See [encoding capacity](#encoding-and-recommendation-processing).

**Netflix in practice.** Netflix describes its Cosmos-based video encoding service, per-title encode optimization, perceptual quality measurement through VMAF, and AV1 streaming to supported devices. In this design, compare bitrate and quality per title on representative devices before approving a new encoding ladder. [Netflix video encoding](https://netflixtechblog.com/the-making-of-ves-the-cosmos-microservice-for-netflix-video-encoding-946b9b3cd300) · [Per-title encoding](https://netflixtechblog.com/per-title-encode-optimization-7e99442b62a2) · [VMAF](https://github.com/Netflix/vmaf) · [Netflix AV1 rollout](https://netflixtechblog.com/av1-now-powering-30-of-netflix-streaming-02f592242d80)

#### Video Streaming

##### Understanding HLS Playlists and DASH Manifests

> **How does a TV know which file to fetch next?** It reads a playlist or manifest. This small guide describes the available qualities and where to find the media. The segments carry the pictures and sound.

The publisher supplies a **master**, the original recording for this workflow. Workers decode it and encode several versions, or **renditions**. A **codec** such as H.264 compresses the pictures. A **container** such as fragmented MP4 organizes the encoded data. The packager divides the timeline into **segments**. Some systems call segments *chunks*. In low-latency delivery, a chunk can also be a smaller part of a segment.

![Harbor Lights is encoded at three resolutions with aligned four-second segments. S3 stores the package, the CDN serves it and the player selects one rendition per interval.](assets/netflix/streaming-renditions-and-segments.svg)

| Feature | HLS | MPEG-DASH |
| --- | --- | --- |
| Full name and origin | HTTP Live Streaming, developed by Apple | Dynamic Adaptive Streaming over HTTP, standardized by ISO/IEC MPEG |
| Guide | Multivariant and media playlists, typically `.m3u8` | Media Presentation Description (MPD), typically `.mpd` |
| Format and addressing | UTF-8 text. A multivariant playlist points to media playlists, which list segments or byte ranges. | XML. A representation can use a URL template, explicit list or byte ranges. |
| Adaptive delivery | Player switches between compatible variants over HTTP, typically HTTPS. | Player switches between compatible representations over HTTP, typically HTTPS. |
| Device fit | Common native support on Apple devices | Common on connected TVs and web players such as dash.js |

Check the actual player, codec and DRM combination on each target device. The two examples describe the **same 12-second, video-only excerpt** using simplified constant rates. Real packages can include separate audio, captions and encryption metadata. These educational files illustrate our design. [Apple HLS](https://developer.apple.com/streaming/) · [HLS playlist syntax](https://www.rfc-editor.org/rfc/rfc8216.html) · [DASH-IF player](https://dashif.org/dash.js/pages/quickstart/setup.html)

**HLS multivariant playlist — `main.m3u8`**

```text
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=6000000,RESOLUTION=1920x1080
1080p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=3000000,RESOLUTION=1280x720
720p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1500000,RESOLUTION=854x480
480p/index.m3u8
```

`#EXTM3U` identifies the playlist. Each `#EXT-X-STREAM-INF` describes the variant on the next line. `BANDWIDTH` gives the peak segment bit rate in bits per second for the variant. `RESOLUTION` gives the picture dimensions. Choosing 720p leads to this second file.

**HLS media playlist — `720p/index.m3u8`**

```text
#EXTM3U
#EXT-X-VERSION:7
#EXT-X-TARGETDURATION:4
#EXT-X-PLAYLIST-TYPE:VOD
#EXT-X-MAP:URI="init.mp4"
#EXTINF:4.0,
seg-1.m4s
#EXTINF:4.0,
seg-2.m4s
#EXTINF:4.0,
seg-3.m4s
#EXT-X-ENDLIST
```

`EXT-X-MAP` points to initialization data the decoder needs. The target duration bounds the rounded segment durations. Each `EXTINF` gives the length in seconds of the segment below it. The second segment covers seconds 4–8. Its relative URL resolves to `720p/seg-2.m4s`. `ENDLIST` means the list is complete.

**MPEG-DASH manifest — `main.mpd`**

```xml
<MPD xmlns="urn:mpeg:dash:schema:mpd:2011" type="static"
     profiles="urn:mpeg:dash:profile:isoff-live:2011"
     mediaPresentationDuration="PT12S" minBufferTime="PT2S">
  <Period start="PT0S">
    <AdaptationSet mimeType="video/mp4" codecs="avc1.640028"
                   segmentAlignment="true" startWithSAP="1">
      <SegmentTemplate timescale="1" duration="4" startNumber="1"
                       initialization="$RepresentationID$/init.mp4"
                       media="$RepresentationID$/seg-$Number$.m4s"/>
      <Representation id="1080p" bandwidth="6000000" width="1920" height="1080"/>
      <Representation id="720p" bandwidth="3000000" width="1280" height="720"/>
      <Representation id="480p" bandwidth="1500000" width="854" height="480"/>
    </AdaptationSet>
  </Period>
</MPD>
```

`static` describes a fixed presentation. `PT12S` means 12 seconds. The `AdaptationSet` groups alternative versions of the same video. Each `Representation` supplies an ID and bandwidth. With one time unit per second, `duration="4"` means four seconds. Substitute `720p` and `2` into the template and the player requests the same `720p/seg-2.m4s` as above.

##### How the Player Switches Quality

> **Adaptive bitrate streaming (ABR) in four steps**
>
> 1. **Prepare the video.** Encoding workers create versions at different bitrates and split them into short segments with matching start and end times.
> 2. **Monitor playback.** The player tracks download speed and how many seconds of video it has buffered.
> 3. **Choose the next segment.** The player requests a quality level the device supports. It can switch down when the buffer runs low or back up when the network performance/connection improves.
> 4. **Deliver and repeat.** The CDN edge sends the requested segment. The player repeats steps 2–4 throughout playback.

The **playback buffer** holds downloaded media waiting to play. When a four-second segment takes six seconds to arrive, playback consumes two more seconds than the download adds. A player can request a smaller next segment before the buffer runs dry.

![Proportional bars compare 6, 3 and 1.5 Mb/s. Across five segments the player uses 1080p twice, drops to 720p and 480p, then recovers to 720p.](assets/netflix/adaptive-bitrate-selection.svg)

The five-segment example extends the timeline to 20 seconds. All three renditions line up at the same boundaries. At second 8, the player can fetch segment 3 at 720p and continue where 1080p segment 2 ended. Real bitrates vary with the codec, scene complexity and encoder settings. [Calculate segment size and download time](#segment-size-and-download-time).

```mermaid
sequenceDiagram
    autonumber
    participant P as Player
    participant E as CDN edge
    P->>E: Request authorized playlist or MPD
    E-->>P: Available qualities and locations
    loop Each playback interval
        P->>P: Estimate throughput and check buffered seconds
        P->>P: Select a compatible rendition with a safety margin
        opt New HLS variant or missing initialization data
            P->>E: Fetch required playlist or initialization data
            E-->>P: Return requested files
        end
        P->>E: Request next segment at selected quality
        E-->>P: Media bytes
        P->>P: Buffer, decode and measure download time
    end
```

> **Remember** the manifest tells the player what it can request. The player picks a quality, the CDN delivers the segment and the buffer gives the player time to adapt.

##### Starting a Playback Session

**Start playback.** The TV supplies its device class. The server looks up the registered capabilities for this device.

```json
{
  "profileId": "p-17",
  "playableId": "pl-101",
  "deviceClass": "tv"
}
```

The response identifies the session and where to fetch the manifest and license. The **manifest** lists permitted tracks and renditions. A **segment** contains a short interval of media.

```json
{
  "sessionId": "ps-481-tv",
  "packageVersion": 7,
  "manifestUrl": "https://media.example.invalid/v7/main.m3u8",
  "expiresAt": "2030-01-01T10:10:00Z",
  "licenseUrl": "https://api.example.invalid/v1/playback-sessions/ps-481-tv/license"
}
```

![C4 Dynamic diagram in collaboration style. Authorize and start streaming. Numbered steps follow.](assets/netflix/lld-stream.svg)

[Full-size SVG](assets/netflix/lld-stream.svg) · [PlantUML source](assets/netflix/lld-stream.puml)

| Step | Interaction | What happens and why |
| --- | --- | --- |
| 1 | TV player → API Gateway | The TV requests a session for profile p-17 and playable pl-101. |
| 2 | API Gateway → Playback controller | Forward the verified caller and device details. |
| 3 | Playback controller → Session coordinator | Coordinate the checks needed for this device. |
| 4 | Session coordinator → Entitlement checker | User confirms profile access, Billing confirms the plan and Catalog confirms current rights. |
| 5 | Session coordinator → Package resolver | Select approved version 7 with compatible tracks. |
| 6 | Session coordinator → CDN selector | Choose a delivery endpoint that can serve this package. |
| 7 | CDN selector → Manifest access generator | Create temporary access to the manifest and permitted segments. |
| 8 | Session coordinator → User Service | Ask the User Service for the next session number for this profile and playable. |
| 9 | Session coordinator → Session repository | Bind the profile, playable, device, expiry and server-assigned epoch to ps-481-tv. |
| 10 | Session coordinator → TV player | Return manifest access and, for protected media, the license endpoint. |
| 11 | TV player → Managed CDN | Read the list of permitted renditions and segment locations. |
| 12 | TV player → DRM license handler | For protected content, exchange a device challenge for a license after policy checks. |
| 13 | TV player → Managed CDN | Request media directly and switch quality as the buffer and network change. |

<details>
<summary>Sequence diagram · Authorize and start streaming</summary>

```mermaid
sequenceDiagram
    autonumber
    participant T as TV
    participant A as Playback and License APIs
    participant U as User
    participant B as Billing
    participant C as Catalog
    participant E as CDN
    T->>A: POST /v1/playback-sessions via gateway
    A->>U: Verify profile access
    A->>B: Check subscription
    A->>C: Check rights and approved versions
    alt Ineligible or checks unavailable
        A-->>T: 403 denied or 503 verification unavailable
    else Eligible
        A->>U: Reserve next epoch for profile and playable
        A->>A: Bind compatible package and device to session
        A-->>T: 201 with session and expiring manifest URL
        T->>E: Fetch manifest
        E-->>T: Tracks and segment locations
        opt Protected content
            T->>A: Send binary DRM challenge via gateway
            A-->>T: Device license if still authorized
        end
        loop While authorized and playable
            T->>E: Request next segment at selected quality
            E-->>T: Media bytes
            T->>T: Decode and adjust to network and buffer
        end
    end
```

</details>

The player chooses its initial quality and adapts it for later segments. When seeking, it requests the appropriate media range and starts decoding at a suitable point. If a license expires, the player can request renewal under current policy. If renewal fails, protected playback stops.

Short-lived media access authorizes delivery. DRM controls playback of the encrypted content on the device. Keep signing keys and content keys in authorized systems. Issue device-compatible licenses such as Widevine, PlayReady, or FairPlay where the chosen platform supports them. Respect license expiration and entitlement checks on renewal. [Apple HLS](https://developer.apple.com/streaming/) · [DASH Industry Forum](https://dashif.org/) · [W3C Encrypted Media Extensions](https://www.w3.org/TR/encrypted-media/)

**Inside the playback coordinator.**

![Playback class diagram listing method inputs and returns. The player uses a bitrate policy on the client device and calls the playback backend over HTTPS. The coordinator uses interfaces for entitlement, package selection, delivery selection, and session storage.](assets/netflix/playback-classes.svg)

The player sends the profile ID, playable ID, and device class to `POST /v1/playback-sessions` over HTTPS. The API invokes the backend coordinator. Its `StartSessionResult` carries the session and manifest access on success, a policy denial, or a temporary failure. The player uses its local bitrate policy to choose the next rendition based on eligible renditions, measured throughput, and buffer level.

Use a **strategy** interface to change delivery selection or ranking without rewriting the coordinator. Use a **factory** where clients need a platform-specific player adapter behind a common contract. Keep each coordinator focused on one job, use small interfaces, and inject dependencies for tests. Require adapters to honor the same capability and error contract so they can substitute for each other safely. Reuse dependency-managed connection pools. Use published events when changes must reach independent observers. [PlantUML source](assets/netflix/playback-classes.puml)

#### Caching and Content Delivery

A viewer can read a movie description without downloading the movie. These requests use different cache keys, permissions and expiry rules.

![C4 Dynamic diagram in collaboration style. Cache title details and video separately. Numbered steps follow.](assets/netflix/lld-cache.svg)

[Full-size SVG](assets/netflix/lld-cache.svg) · [PlantUML source](assets/netflix/lld-cache.puml)

| Step | Interaction | What happens and why |
| --- | --- | --- |
| 1 | TV player → API Gateway | Ask for Harbor Lights by title ID. |
| 2 | API Gateway → Catalog Service | Forward the authorized request to Catalog. |
| 3 | Catalog Service → Scoped cache | Look up the correct language and version. A hit skips the database read. |
| 4 | Catalog Service → Catalog records | Read title details from PostgreSQL when the copy is missing or stale. |
| 5 | Catalog Service → Scoped cache | Store reusable fields with an expiry. Check eligibility separately before returning them. |
| 6 | TV player → Managed CDN | After playback authorization, request a segment. The edge checks access even for a hit. |
| 7 | Managed CDN → Media storage | On a miss, CloudFront fetches the versioned object from the origin and caches it if allowed. |
| 8 | Managed CDN → TV player | Return the segment to the player on either path. |

<details>
<summary>Sequence diagram · Cache title details and video separately</summary>

```mermaid
sequenceDiagram
    autonumber
    participant T as TV
    participant C as Catalog
    participant R as Redis
    participant D as PostgreSQL
    participant E as CDN
    participant S as S3
    T->>C: Request mov-101 via gateway
    C->>R: Look up metadata by scope and version
    alt Fresh hit
        R-->>C: Reusable metadata
    else Missing or stale
        C->>D: Read title details
        D-->>C: Current metadata
        C->>R: Save reusable fields with expiry
    end
    C-->>T: Return permitted details
    Note over T,E: Start an authorized session before requesting media
    T->>E: Request segment with delivery grant
    E->>E: Verify access before serving any copy
    alt Authorized hit
        E-->>T: Cached bytes
    else Authorized miss
        E->>S: Fetch versioned object
        S-->>E: Segment bytes
        E->>E: Cache eligible copy
        E-->>T: Segment bytes
    else Invalid grant
        E-->>T: Deny access
    end
```

</details>

This example uses a managed pull-through CDN. See [CDN](#cdn) for Open Connect’s scheduled delivery model. Scale stateless API replicas with request load and workers with queue age. Track time to first frame, playback denials and stalled encodes separately.

> **Remember** the publisher uploads once, workers prepare many versions, the playback service grants access and the CDN delivers the bytes.

### User Service

An **account** belongs to a subscriber. A **profile** gives one viewer a separate watchlist, preferences and viewing history. Two people sharing a subscription can stop the same film at different times and resume independently.

#### User Service Components

The profile manager and viewing manager run inside the User Service in this design. The identity provider handles credentials. Billing owns the subscription. In the high-level flows, “Viewing” refers to the User Service’s viewing manager.

![C4 Component diagram for User Service. The table below explains each component.](assets/netflix/lld-user.svg)

[Full-size SVG](assets/netflix/lld-user.svg) · [PlantUML source](assets/netflix/lld-user.puml)

| Component | Responsibility |
| --- | --- |
| Account controller | Accepts account and profile calls. |
| Account manager | Links the verified identity to an account. |
| Identity adapter | Delegates sign-in and logout. |
| Ownership checker | Checks account, profile and permissions. |
| Profile manager | Checks plan limits and saves profiles. |
| Preferences manager | Manages settings, ratings and saved titles. |
| Viewing manager | Orders checkpoints and builds history. |
| Cache adapter | Scopes and invalidates cached reads. |
| Account repository | Stores accounts and profiles. |
| Viewing repository | Commits progress and reads history. |

#### User API Design

The viewer app calls these operations through the gateway. `/me` means the account identified by the verified token.

| Caller | Operation | Input and purpose | Success | Common errors |
| --- | --- | --- | --- | --- |
| New viewer | `POST /v1/auth/register` | Exchange provider proof and link account | 201 access token and expiry | 400, 401 |
| Viewer | `POST /v1/auth/login` | Exchange sign-in code, redirect URI and verifier | 200 access token and expiry | 401, 429 |
| Viewer | `POST /v1/auth/logout` | Revoke session | 204 empty body | 401 |
| Viewer | `GET /v1/me` | Read own account | 200 account ID and display name | 401 |
| Viewer | `PATCH /v1/me` | Update display name | 200 updated account | 400, 403 |
| Viewer | `GET /v1/profiles` | List owned profiles | 200 profile list | 401 |
| Viewer | `POST /v1/profiles` | Set name, language and optional settings | 201 new profile with ID | 403, 409 |
| Viewer | `PATCH /v1/profiles/{profileId}` | Change selected fields | 200 updated profile | 403, 404 |
| Viewer | `DELETE /v1/profiles/{profileId}` | Remove owned profile | 204 empty body | 403, 404 |
| Viewer | `GET /v1/profiles/{profileId}/watchlist` | Page through saved titles | 200 title page | 403 |
| Viewer | `PUT /v1/profiles/{profileId}/watchlist/{titleId}` | Ensure title is saved | 204 empty body | 403, 404 |
| Viewer | `DELETE /v1/profiles/{profileId}/watchlist/{titleId}` | Ensure title is absent | 204 empty body | 403 |
| Viewer | `PUT /v1/profiles/{profileId}/ratings/{titleId}` | Set dislike, like or love | 200 current feedback | 400, 403 |
| Viewer | `GET /v1/profiles/{profileId}/history` | Page through viewing records | 200 playables and viewing times | 403 |
| Player | `GET /v1/profiles/{profileId}/progress/{playableId}` | Find profile and playable | 200 position and update time | 404 |
| Player | `PUT /v1/profiles/{profileId}/progress/{playableId}` | Submit session, sequence, position and event ID | 200 committed checkpoint | 403, 409 |

**OpenAPI excerpt** · [Complete contract and referenced schemas](assets/netflix/openapi.yaml)

```yaml
/v1/profiles/{profileId}/progress/{playableId}:
  put:
    operationId: saveProgress
    parameters:
    - $ref: '#/components/parameters/profileId'
    - $ref: '#/components/parameters/playableId'
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ProgressWrite'
    responses:
      '200':
        description: Successful response
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Checkpoint'
```

#### Authentication and Authorization

**Authentication** establishes who signed in. **Authorization** decides what that person may do. A valid sign-in alone cannot give one account access to another account’s profiles.

> **What is a JSON Web Token (JWT)?** A JWT carries statements called **claims**, such as who issued the token, which account it identifies, which API it is intended for and when it expires. A digital signature lets the API verify who issued the token and whether anyone changed it. Signing alone leaves the claims readable.
>
> OAuth 2.0 access tokens can be **JWTs** or **opaque tokens**. An opaque token is a reference the API can look up to learn what access it grants. In either case, the TV sends `Authorization: Bearer <token>`. The OpenID Connect **ID token** tells the app who signed in. The **access token** is what the app sends to the API.

**Which access token fits the requirements?**

| Design question | Signed JWT access token | Opaque access token |
| --- | --- | --- |
| How does the gateway validate it? | Use a trusted key to verify the signature, then check the issuer, intended API and expiration. | Typically ask the authorization server whether the token is active and what it permits. This lookup is called **introspection**. |
| How much latency does validation add? | With the keys available locally, each gateway replica can validate requests without a network call. | A lookup adds a network round trip. Caching the answer reduces repeat calls. |
| How quickly does revocation take effect? | Local checks alone can accept a revoked token until it expires. Earlier revocation requires an additional check or update. | A fresh lookup can detect revocation as soon as the server records it. A cached answer can delay detection. |
| Can the viewer app read the claims? | Yes, unless the token is also encrypted. | The token itself reveals no readable claims. |

> **Mental model.** OAuth 2.0 defines how an app obtains delegated access. JWT is one way to represent that access. Even after the gateway validates the token, the User Service still checks whether the account may edit profile `p-17`.

See [Sessions and Tokens](Identity-and-Access-Management.md#sessions-and-tokens), [JWT access token validation](https://www.rfc-editor.org/rfc/rfc9068.html#section-4) and [OAuth token introspection](https://www.rfc-editor.org/rfc/rfc7662.html#section-2.2).

![C4 Dynamic diagram in collaboration style. Sign in and authorize a request. Numbered steps follow.](assets/netflix/lld-auth.svg)

[Full-size SVG](assets/netflix/lld-auth.svg) · [PlantUML source](assets/netflix/lld-auth.puml)

| Step | Interaction | What happens and why |
| --- | --- | --- |
| 1 | TV player → Identity provider | The viewer signs in with the provider and receives an authorization code. |
| 2 | TV player → API Gateway | Send the code, redirect URI and verifier to the login endpoint. |
| 3 | API Gateway → Account controller | Route the request to the account controller. |
| 4 | Account controller → Account manager | Ask the account manager to establish the signed-in account. |
| 5 | Account manager → Identity adapter | Start the provider exchange through the identity adapter. |
| 6 | Identity adapter → Identity provider | The adapter exchanges the code and verifies the returned identity. |
| 7 | Account manager → Account repository | Resolve the provider subject to an account or create the link during registration. |
| 8 | Account controller → TV player | Return the application session after successful verification. |
| 9 | TV player → API Gateway | Send the access token with the next API request. |
| 10 | API Gateway → Account controller | Forward the verified identity to the account controller. |
| 11 | Account controller → Ownership checker | After session validation, the User Service checks which profiles this account may access. |

<details>
<summary>Sequence diagram · Sign in and authorize a request</summary>

```mermaid
sequenceDiagram
    autonumber
    participant T as Viewer app
    participant G as Gateway
    participant U as User Service
    participant I as Identity provider
    T->>I: Start provider sign-in
    I-->>T: Return authorization code on success
    T->>G: POST /v1/auth/login with code and verifier
    G->>U: Forward proof
    U->>I: Exchange code and verify identity
    alt Invalid proof
        U-->>G: Reject exchange
        G-->>T: 401
    else Verified
        U->>U: Resolve linked account
        U-->>G: Application session
        G-->>T: Access token and expiry
    end
    T->>G: Request profiles with bearer token
    alt Invalid or expired token
        G-->>T: 401 sign in again
    else Valid token
        G->>U: Forward verified identity
        U->>U: Check ownership and permissions
        U-->>G: Allowed profiles or denial
        G-->>T: 200 or 403
    end
```

</details>

Registration uses the same identity provider and creates an account link. Logout revokes the application session. Rate-limit and audit sign-in attempts, and verify sensitive contact changes through the identity provider.

#### Profile Management

**Create and list.** Send `{"name":"Alex","language":"en"}` with a new idempotency key. After creation, a list request can return the following result.

```json
{
  "items": [
    {
      "profileId": "p-17",
      "name": "Alex",
      "language": "en",
      "autoplay": true
    }
  ]
}
```

**Edit or delete.** Send `{"autoplay":false}` to `PATCH /v1/profiles/p-17` to change only autoplay. Alternatively, `DELETE /v1/profiles/p-17` removes the profile and returns 204 with no body. The resume example keeps the profile.

![C4 Dynamic diagram in collaboration style. Manage viewing profiles. Numbered steps follow.](assets/netflix/lld-profiles.svg)

[Full-size SVG](assets/netflix/lld-profiles.svg) · [PlantUML source](assets/netflix/lld-profiles.puml)

| Step | Interaction | What happens and why |
| --- | --- | --- |
| 1 | TV player → Account controller | The gateway forwards a request for a profile named Alex. |
| 2 | Account controller → Ownership checker | Derive the account from the verified caller. |
| 3 | Ownership checker → Profile manager | Enforce the plan limit and parental permissions before creating the profile. |
| 4 | Profile manager → Account repository | Commit the profile to PostgreSQL and return p-17. |
| 5 | Profile manager → Cache adapter | Remove old account-scoped copies after the commit. |
| 6 | TV player → Account controller | The same account requests its profiles. The controller repeats the ownership check. |
| 7 | Profile manager → Cache adapter | Reuse a fresh list only within the verified account. |
| 8 | Profile manager → Account repository | Read the list on a miss and populate the cache. |
| 9 | TV player → Account controller | A later change repeats the permission check, commits the edit or deletion and invalidates affected copies. |

<details>
<summary>Sequence diagram · Manage viewing profiles</summary>

```mermaid
sequenceDiagram
    autonumber
    participant T as Viewer app
    participant U as User Service
    participant D as PostgreSQL
    participant R as Redis
    T->>U: POST /v1/profiles
    U->>D: Check plan limit and commit allowed creation
    U->>R: Invalidate account list
    U-->>T: 201 with profile p-17
    T->>U: GET /v1/profiles
    U->>R: Read scoped list
    alt Fresh hit
        R-->>U: Profiles
    else Miss
        U->>D: Fetch owned profiles
        D-->>U: Profiles
        U->>R: Populate scoped list
    end
    U-->>T: 200 profile list
    T->>U: PATCH or DELETE profile p-17
    alt Permission denied
        U-->>T: 403 without a write
    else Allowed
        U->>D: Commit change
        U->>R: Invalidate list and profile
        U-->>T: 200 edited profile or 204 after deletion
    end
```

</details>

#### Cross-Device Resume

The TV saves **12 minutes** as `12 × 60 × 1,000 = 720,000` milliseconds. An **epoch** is the session’s place in the order of sessions. A **sequence** orders updates within that session. The server looks up the epoch from the session ID.

```json
{
  "sessionId": "ps-481-tv",
  "sequence": 7,
  "positionMs": 720000,
  "eventId": "e-7"
}
```

```json
{
  "positionMs": 720000,
  "updatedAt": "2030-01-01T10:05:00Z"
}
```

![C4 Dynamic diagram in collaboration style. Resume on another device. Numbered steps follow.](assets/netflix/lld-resume.svg)

[Full-size SVG](assets/netflix/lld-resume.svg) · [PlantUML source](assets/netflix/lld-resume.puml)

| Step | Interaction | What happens and why |
| --- | --- | --- |
| 1 | TV player → Viewing manager | Through the gateway, submit sequence 7 at 720,000 ms for ps-481-tv. |
| 2 | Viewing manager → Viewing repository | Use the server-assigned epoch and client sequence to order writes for the same profile and playable. |
| 3 | Viewing repository → Viewing state | Persist the accepted position before acknowledging the TV. |
| 4 | Phone player → Viewing manager | The phone requests the same profile and playable. |
| 5 | Viewing manager → Phone player | Return the saved position independently of analytics processing. |
| 6 | Phone player → Playback and License APIs | Request a new grant for the phone. The server assigns epoch 13. |
| 7 | Phone player → Viewing manager | The first committed phone update supersedes epoch 12. |
| 8 | TV player → Viewing manager | A delayed TV write cannot overwrite the newer phone checkpoint. |

<details>
<summary>Sequence diagram · Resume on another device</summary>

```mermaid
sequenceDiagram
    autonumber
    participant T as TV
    participant U as User Service
    participant D as Cassandra
    participant P as Phone
    participant A as Playback
    T->>U: PUT progress, epoch 12 from session, sequence 7
    U->>D: Commit 720000 ms if newer
    D-->>U: Committed
    U-->>T: 200 saved
    P->>U: GET progress
    U->>D: Read checkpoint
    U-->>P: 720000 ms
    P->>A: Start a new session
    A->>U: Reserve epoch 13
    A-->>P: New phone session
    P->>U: PUT first phone checkpoint
    U->>D: Commit higher epoch
    U-->>P: 200 saved
    alt Same event retried
        P->>U: Repeat identical update
        U-->>P: Original success
    else Late TV update
        T->>U: Submit old session with sequence 9
        U-->>T: 409 keep newer phone progress
    end
```

</details>

Resume by **session epoch, then client sequence** for the same profile and playable. The viewing manager assigns a higher epoch each time a playback session starts. The writer checks and updates the checkpoint in one operation so simultaneous requests cannot overwrite a newer value. With `ps-481-tv` at epoch 12, sequence 7 can record 12:00 and sequence 8 can record a deliberate seek back to 10:30. When the phone starts epoch 13 and commits its first checkpoint, a late sequence 9 from epoch 12 cannot replace it. Keep delayed events in history when policy allows. During failover, allow only one region at a time to assign epochs for the same profile and playable.

**Offline viewing.** Authorize eligible downloads and check device and title limits. Store encrypted media and a device-bound offline license. Playback during disconnection is bounded by the license’s validity. Reconnect for renewal or removal when required. Synchronize history and submit progress using the same ordering rules. Old offline events can arrive after online viewing has moved on. [Netflix offline downloads](https://help.netflix.com/en/node/54816) · [Identity and Access Management](Identity-and-Access-Management.md)

#### User Data, Integrations and Privacy

| Decision | Why it matters |
| --- | --- |
| PostgreSQL for accounts, profiles, ratings and watchlists | Commit changes before clearing Redis entries. Enforce plan limits even when two devices create profiles together. |
| Cassandra for progress and history | Read the current checkpoint by profile and playable. Read history by profile and time. Monitor checkpoint freshness and stale write rejections. |
| Redis for profile lists | Scope entries by account. A cache outage can fall back to bounded database reads. Never treat a cached list as authorization. |
| Playback, Billing and Recommendations | Playback checks the profile through User and the plan through Billing. Ranking uses permitted preferences and derived viewing features. |
| Identity and privacy | The User Service links the account to the identity provider’s user ID. Billing links payments to the provider’s transaction references. See [Security and Privacy](#security-and-privacy). |

> **Remember** the account identifies the subscriber, the profile separates viewers and the checkpoint tells the next device where to resume.

#### Security and Privacy

When Alex signs in to watch *Harbor Lights*, which services need access to the password, payment details and viewing history?

- **Protect passwords.** The identity provider verifies the password and stores a salted password hash. A **salt** is a unique random value added before hashing so that two viewers who choose the same password get different stored hashes. The User Service keeps only the identity link for sign-in. [OWASP password storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- **Check permissions on every request.** The gateway validates the access token. The User Service checks that the signed-in account may read or change profile `p-17`, even when the profile is cached. [Authentication and Authorization](#authentication-and-authorization)
- **Encrypt sensitive data.** Use TLS to protect data **in transit** between devices and services. Encrypt sensitive records, stored tokens and backups **at rest**. Keep passwords, access tokens and card details out of logs. [API security](API-Design-Microservices-Security-and-Observability.md) · [OWASP storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- **Keep card details with the payment provider.** The provider handles and protects card data. Billing uses payment references and records the subscription status. Playback only needs to know whether the plan permits streaming.
- **Limit how much viewing data you keep.** Define what each service needs and when records expire. When a deletion request is approved, remove the affected records and propagate the deletion to caches, analytics and recommendation features. Retain only what applicable rules require or permit for a documented purpose.

**Which privacy rules apply?** Check the service’s obligations in each market. Where applicable, the EU’s [General Data Protection Regulation (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng) and the [California Consumer Privacy Act (CCPA)](https://oag.ca.gov/privacy/ccpa) give people rights to access, correct and request deletion of personal data, subject to exceptions. Design a way to verify requests, find relevant copies across services and track completion.

### Recommendation Service

Why might *Harbor Lights* appear on Alex’s homepage? The service uses signals such as what Alex watched, skipped or liked to choose candidate titles, score them and arrange them into rows.

#### Recommendation Service Components

The online service uses a model already loaded into memory. Offline jobs train and evaluate replacements separately. Event Intake accepts player telemetry for multiple consumers.

![C4 Component diagram for Recommendation Service. The table below explains each component.](assets/netflix/lld-rec.svg)

[Full-size SVG](assets/netflix/lld-rec.svg) · [PlantUML source](assets/netflix/lld-rec.puml)

| Component | Responsibility |
| --- | --- |
| Recommendation controller | Validates profile and filters. |
| Recommendation manager | Coordinates reads and fallback. |
| Candidate retriever | Finds titles worth scoring. |
| Feature adapter | Reads current profile features. |
| Ranking model | Scores candidates in memory. |
| Eligibility filter | Checks rights and profile rules. |
| Row assembler | Orders and deduplicates titles. |
| Cache adapter | Keys rows by scope and versions. |
| Model loader | Warms a compatible release before use. |

#### Recommendation and Event APIs

| Caller | Operation | Input and purpose | Success | Common errors |
| --- | --- | --- | --- | --- |
| Viewer app | `GET /v1/profiles/{profileId}/recommendations` | Request profile rows with optional genre, language, limit and cursor | 200 eligible rows and impression IDs | 403, 404 |
| Player | `POST /v1/playback-events` | Send 1–100 events to Event Intake | 202 receipt after durable acceptance | 400, 413, 503 |

**OpenAPI excerpt** · [Complete contract and referenced schemas](assets/netflix/openapi.yaml)

```yaml
/v1/profiles/{profileId}/recommendations:
  get:
    operationId: getRows
    parameters:
    - $ref: '#/components/parameters/profileId'
    - $ref: '#/components/parameters/limit'
    - $ref: '#/components/parameters/cursor'
    - $ref: '#/components/parameters/genre'
    - $ref: '#/components/parameters/language'
    responses:
      '200':
        description: Successful response
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Page'
```

#### Recommendation Generation

`GET /v1/profiles/p-17/recommendations?genre=drama&language=en&limit=10` asks for up to ten rows. An **impression ID** identifies one appearance of a title on the page. Generate fresh IDs when returning cached rows.

```json
{
  "modelVersion": "rank-7",
  "experiment": "A",
  "rows": [
    {
      "label": "New Releases",
      "titles": [
        {
          "titleId": "mov-101",
          "name": "Harbor Lights",
          "artworkId": "art-1",
          "impressionId": "imp-81"
        }
      ]
    }
  ]
}
```

**Find candidates → rank → assemble rows.** Start with editorial, recent, and popular eligible content. Add collaborative or embedding retrieval to build a candidate set, then rank it using viewing context and preferences. Build rows that balance relevance and diversity. Cold-start profiles can use language, current region, or chosen preferences. Cold-start titles can use metadata and content features. Filter for current rights and profile restrictions after ranking, including on cache hits.

![C4 Dynamic diagram in collaboration style. Build personalized rows. Numbered steps follow.](assets/netflix/lld-ranking.svg)

[Full-size SVG](assets/netflix/lld-ranking.svg) · [PlantUML source](assets/netflix/lld-ranking.puml)

| Step | Interaction | What happens and why |
| --- | --- | --- |
| 1 | API Gateway → Recommendation controller | Request rows for an authorized profile. |
| 2 | Recommendation controller → Recommendation manager | Pass the page size, filters and viewing context. |
| 3 | Recommendation manager → Cache adapter | Use a scoped key. A fresh hit skips candidate retrieval and scoring. |
| 4 | Recommendation manager → Candidate retriever | On a miss, mix editorial, popular and personalized candidates. |
| 5 | Candidate retriever → Feature adapter | Read recent viewing signals from the online feature store. |
| 6 | Candidate retriever → Ranking model | Use the already loaded model. A timeout triggers a regional fallback. |
| 7 | Ranking model → Row assembler | Order titles and avoid repeated tiles across rows. |
| 8 | Row assembler → Cache adapter | Save the versioned result with a short lifetime after successful ranking. |
| 9 | Recommendation manager → Eligibility filter | Remove restricted or unavailable titles on hits, misses and fallback. |
| 10 | Recommendation manager → API Gateway | Send eligible rows and impression identifiers for later feedback. |

<details>
<summary>Sequence diagram · Build personalized rows</summary>

```mermaid
sequenceDiagram
    autonumber
    participant T as TV
    participant R as Recommendation Service
    participant K as Redis rows
    participant F as Feast
    participant M as Warm ranker
    participant C as User and Catalog
    T->>R: Request rows for p-17 via gateway
    R->>C: Check profile access
    R->>K: Check scoped rows and versions
    alt Fresh hit
        K-->>R: Cached rows
    else Miss
        R->>F: Fetch current features
        R->>M: Score retrieved candidates
        alt Ranking succeeds
            M-->>R: Scores
            R->>R: Assemble diverse rows
            R->>K: Save ranked IDs with expiry
        else Timeout
            R->>R: Use regional popular titles
        end
    end
    R->>C: Check current rights and profile rules
    R-->>T: Eligible rows with fresh impression IDs
```

</details>

#### User Event Recording

> **Where is the User Behavior Database?** In this design, the term describes a logical collection of data about what viewers do. Each service uses a store suited to how it reads and writes that data.
>
> When Alex presses Play, Kafka retains the event. Background consumers update watch history in Cassandra, build analytics tables in Apache Iceberg on S3 and refresh recommendation features managed through Feast. Redis serves current features, while S3 holds historical features for training. The User Service separately saves resume checkpoints in Cassandra and ratings and watchlists in PostgreSQL. See the [Data Architecture diagram](#3-data-architecture).

This play refers to the tile shown above. An impression may occur before a playback session exists. A play requires a session. Both carry a stable event ID for retries.

```json
{
  "events": [
    {
      "eventId": "e-81",
      "profileId": "p-17",
      "sessionId": "ps-481-tv",
      "type": "play",
      "occurredAt": "2030-01-01T10:02:00Z",
      "titleId": "mov-101",
      "impressionId": "imp-81"
    }
  ]
}
```

![C4 Dynamic diagram in collaboration style. Record viewing activity. Numbered steps follow.](assets/netflix/lld-events.svg)

[Full-size SVG](assets/netflix/lld-events.svg) · [PlantUML source](assets/netflix/lld-events.puml)

| Step | Interaction | What happens and why |
| --- | --- | --- |
| 1 | TV player → API Gateway | Send events with unique IDs and occurrence times. |
| 2 | API Gateway → Event Intake | Verify profile ownership, event types, size and any session references. |
| 3 | Event Intake → Event log | Publish validated records to Kafka and wait for durable acknowledgement. |
| 4 | Event Intake → TV player | Return HTTP 202. Consumers may still be working. |
| 5 | Event log → User Service | The User Service deduplicates qualifying plays before writing history. |
| 6 | Event log → Analytics and Reporting | Analytics aggregates startup and buffering signals. |
| 7 | Event log → Feature pipeline | A background consumer deduplicates events before computing features. |
| 8 | Feature pipeline → Online features | Write current values for later recommendations. |
| 9 | Feature pipeline → Training features | An offline pipeline saves permitted historical features for future training. |

<details>
<summary>Sequence diagram · Record viewing activity</summary>

```mermaid
sequenceDiagram
    autonumber
    participant T as TV
    participant I as Event Intake
    participant K as Kafka
    participant V as Viewing
    participant A as Analytics
    participant F as Feature pipeline
    T->>I: POST /v1/playback-events via gateway
    I->>I: Validate batch and ownership
    alt Invalid batch
        I-->>T: Reject before publishing
    else Valid
        I->>K: Append records with event IDs
        alt Durable acknowledgement
            K-->>I: Confirm records
            I-->>T: 202 received
            par History
                K-->>V: Deduplicate and record qualifying plays
            and Reporting
                K-->>A: Aggregate quality signals
            and Recommendations
                K-->>F: Update live and historical features
            end
        else Confirmation uncertain
            I-->>T: 503 retry with same IDs
        end
    end
```

</details>

Separate **durable resume updates** from **telemetry events**. Progress belongs to the User Service’s viewing manager and should survive player reconnects. Impressions, plays, completions, skips, and quality signals can enter a retained event stream and feed independent consumers. Record model and experiment versions on impressions to evaluate what was shown. Deduplicate event effects by event ID and respect event time and retention when building features.

```mermaid
flowchart TD
    P["Player for p-17"] -->|"Send session ID, sequence and position"| V["User Service / viewing manager"]
    V --> G{"Newer than stored checkpoint?"}
    G -->|"Yes"| D["Commit resume position"]
    G -->|"No"| N["Keep current position"]
    P -->|"Send viewing and quality events"| A["Event intake"]
    A --> S["Durable event log"]
    S --> F["Deduplicate and update features"]
    S --> Q["Quality and analytics consumers"]
```

Kafka consumers can start once records are available, even before the client receives the acknowledgement. Their relative completion order can vary. A phone reads the committed checkpoint even when Kafka consumers fall behind.

#### Model Training and Deployment

**Offline training** learns from past examples. **Online inference** scores candidates for the current request. Keep the current approved model serving while a candidate is evaluated. A **canary** exposes a candidate to a small share of traffic before a wider rollout. A mature outcome is an observation that has had enough time to arrive, such as whether someone completed a movie after seeing its tile.

```mermaid
flowchart TD
    H["Historical impressions and mature outcomes"] --> D["Clean records and deduplicate event IDs"]
    D --> S["Split by time into training, validation and test sets"]
    S --> F["Feast retrieves historical features as of prediction time"]
    F --> T["Kubeflow Pipelines runs training and logs results to MLflow Tracking"]
    T --> E["Evaluate on validation data"]
    E --> G{"Quality and safety checks pass?"}
    G -->|No| T
    G -->|Yes| R["Evaluate the selected candidate on held-out test data"]
    R --> J{"Ready for release?"}
    J -->|No| B
    J -->|Yes| Z["Save artifacts in S3 and register the version in MLflow"]
    Z --> C["Load the candidate in a Python canary and run a controlled experiment"]
    C --> A{"Guardrails pass?"}
    A -->|Yes| W["Promote the approved model version"]
    A -->|No| B["Keep or restore the previous release"]
    W -->|New impressions and outcomes| H
```

##### Model Registry and Rollback

**Which ranker produced the homepage Alex saw?** A model registry records each model version, its training run and where to find the files. This **lineage** lets the team trace a prediction back to the data and code that produced the model. An **alias** is a movable name such as `champion` for the currently approved version.

![Kubeflow runs training, MLflow records results and version metadata, S3 stores the files, and the loader warms rank-7 while rank-6 stays available for rollback.](assets/netflix/ranking-model-lifecycle.svg)

| Job | Reference choice | What it does |
| --- | --- | --- |
| Run the workflow | [Kubeflow Pipelines](https://www.kubeflow.org/docs/components/pipelines/overview/) | Coordinates training, evaluation and release checks. |
| Compare runs | [MLflow Tracking](https://mlflow.org/docs/latest/ml/tracking/) | Records parameters, dataset references and evaluation results. |
| Select a version | [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/) | Links the registered version to the run, artifact location and approval metadata. |
| Alternative registry | [Kubeflow Hub Model Registry](https://www.kubeflow.org/docs/components/hub/overview/) | Fits teams managing model metadata within Kubeflow. [Compare registry choices](ML-Systems-Design.md#choosing-a-model-registry). |
| Store the artifacts | Amazon S3 | Keeps versioned model files and preprocessing assets. |
| Supply inputs | Feast with Redis and S3 | Serves recent features from Redis and retrieves historical examples from S3. |
| Score titles | Python recommendation service | Loads the selected files into memory and scores candidates on each request. |

**Worked release.** These are illustrative choices for our streaming service. The names `rank-6` and `rank-7` identify releases of the same ranker.

1. **Train and register.** While `rank-6` serves traffic, evaluate `rank-7` on later viewing data. Store the files in S3 and register the candidate with its training run, feature schema and index version.
2. **Warm and test.** The loader resolves the candidate’s artifact location, downloads the files and runs sample predictions before accepting traffic. A failed load leaves the previous release serving. Compare latency and ranking quality on a small share of traffic.
3. **Promote.** After approval, move `champion` to version 7 and roll out the warmed replicas. Tag impressions and cache entries with the actual serving version. Changing an alias alone leaves existing in-memory models running.
4. **Roll back.** If homepage latency rises beyond the release threshold, route back to healthy `rank-6` replicas, restore the alias and matching features and index, and bypass version 7’s cached rows. Verify latency and error rates recover.

> **The registry identifies the release. S3 holds its files. Feast supplies the inputs. The running model scores the titles.**

#### Recommendation Scaling and Monitoring

| Question | What to measure or do |
| --- | --- |
| Can we serve more viewers? | Balance requests across warm replicas. Precompute candidate lists, read current Feast features from Redis and train from historical features in S3. |
| Is the homepage slow? | Track p95 and p99 latency, cache-hit ratio, throughput and fallback frequency. Return eligible popular titles when ranking times out. |
| Are we finding relevant titles? | **Recall@K** measures the share of relevant titles retrieved in the first K results. **NDCG@K** rewards placing more relevant titles nearer the top. |
| Are suggestions too narrow? | Track diversity within a page and the share of eligible catalog titles shown across viewers. Compare measured outcomes in controlled experiments. |

During an A/B test, check that engagement gains do not come at the expense of title availability or response time. Control access to viewing data and delete or expire derived records under the same policy as the source. Version features, models, indexes, and caches together. Watch for presentation bias and changing traffic before treating a click or play as evidence of preference. See [AI product recommendations](AI-Systems-Design.md#worked-design-for-product-recommendations) and [ML Systems Design](ML-Systems-Design.md).

**Netflix in practice.** Netflix describes a personalization foundation model that supports downstream applications. Its GenRec report describes an LLM-native recommendation approach and an A/B test on batch-computed recommendation surfaces. The study service can begin with conventional retrieval and ranking and evaluate more complex models when the task warrants them. [Netflix personalization foundation model](https://netflixtechblog.com/foundation-model-for-personalized-recommendation-1a0bd8e02d39) · [Netflix GenRec](https://netflixtechblog.com/genrec-towards-llm-native-recommendation-at-netflix-f20be6f643e3) · [Measuring personalized recommendations](https://netflixtechblog.com/measuring-the-impact-of-personalized-recommendations-4c26be3a4d96)

> **Remember** past activity supplies features, the model scores candidates and current access rules determine what can appear.

#### Homepage Personalization and Evaluation

**Build the page.** *Harbor Lights* could qualify for both **New Releases** and **Because You Watched Coastal Stories**. The page builder can keep it in the second row and use the open slot in **New Releases** for another eligible title. It chooses the rows, their order, and the titles within each row. Netflix’s **GenPage** generates rows and titles together. Netflix evaluated it against its existing homepage recommender in an online A/B test using existing candidate sets that help enforce eligibility. [Netflix GenPage](https://netflixtechblog.com/genpage-towards-end-to-end-generative-homepage-construction-at-netflix-77146fba8a08)

**Choose the artwork.** One viewer might see a portrait of the lead actor on the *Harbor Lights* tile. Another might see a coastal scene. Both images represent the same title. Netflix’s **MAPS** work describes using embeddings for artwork and video previews. An embedding represents features of the image or clip, so a new asset can be matched to a viewer’s existing preferences even when it has little interaction history. [Netflix MAPS](https://netflixtechblog.com/maps-netflixs-multimodal-asset-personalization-at-scale-32f96320785e)

**Record the impression.** When profile `p-17` sees *Harbor Lights*, record the impression ID, title, row, tile position, artwork ID, model version, and experiment variant. If the viewer presses Play from that tile, link the play to the impression. Interest in the title, its position, and the artwork may all influence that choice. [Measuring personalized recommendations](https://netflixtechblog.com/measuring-the-impact-of-personalized-recommendations-4c26be3a4d96)

**Evaluate a change.** Off-policy evaluation estimates how a different recommendation rule might perform using interactions logged under the earlier rule. To estimate how a different *Harbor Lights* poster would perform, the logs need relevant exposures to that poster. Some methods also need the probability that the earlier rule chose it. Follow promising offline results with an A/B test that randomly assigns viewers to the current or proposed rule. Compare engagement and check guardrails such as homepage latency and title diversity. [Netflix research on off-policy evaluation](https://research.netflix.com/publication/control-variates-for-slate-off-policy-evaluation)

### CDN

> **Netflix Open Connect is one of Netflix’s major technological competitive advantages.** By placing video content closer to viewers, Netflix can reduce delivery costs, improve streaming quality, minimize buffering, and scale globally through partnerships with Internet service providers.

A **content delivery network (CDN)** keeps copies of video segments near viewers. When two viewers play the same version of *Harbor Lights*, an edge server can send the same segment to both after each viewer passes the access check. This reduces traffic to the origin and helps the player refill its buffer before it runs out. [How CDN routing, hits and misses work](Distributed-Systems-Building-Blocks.md#cdns-and-origin-traffic)

#### CDN Architecture

**How does the TV find a server that can deliver the next few seconds of a movie?** First, DNS helps the player reach a suitable edge location. Then the CDN routes the request to a server at that location. The server can often answer from its own cache.

Our reference design uses [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html). AWS operates the edge network, and our team sets the origin, access rules and cache policy. This **C4 Component diagram** opens one representative edge location. The boxes describe logical responsibilities. A provider can combine several of them in one process.

![C4 Component diagram. The player asks Video Service for access, resolves the media hostname through DNS and requests segments from the selected edge. Its router, cache servers and origin fetcher handle delivery. Encoding Workers supply the S3 origin.](assets/netflix/cdn-components.svg)

[Full-size SVG](assets/netflix/cdn-components.svg) · [PlantUML source](assets/netflix/cdn-components.puml)

| Component | Responsibility |
| --- | --- |
| **Video Service** | Encoding Workers prepare the files before viewing. The Playback API checks viewing rights and gives the player temporary access to the published package. |
| **Origin Server / Media Origin** | Amazon S3 fills this role by storing the published manifests and segments that the CDN fetches on a cache miss. Encoding Workers transcode the master before publication. Only approved versions are available through the CDN. |
| **CDN traffic steering (DNS load balancing)** | Selects a suitable point of presence (PoP), a site with edge servers. The viewer’s **approximate location** helps identify nearby sites. **Network latency** helps estimate which site the player can reach fastest. |
| **Request router** | Checks the viewer’s delivery grant and chooses a cache server within the selected site. **Server availability** rules out unhealthy servers. **Server load** helps the router choose one with enough capacity to handle the request. |
| **Edge server pool** | Several servers can handle viewers at the same site. Each looks for a fresh copy matching the package version, track and segment. |
| **Origin fetcher** | Retrieves missing bytes from an upstream cache or the origin. It can combine simultaneous requests for the same missing segment into one fetch. |
| **Video player** | Reads the manifest, chooses a quality and requests the next segment. It buffers and decodes the returned bytes. |

#### C4 Dynamic Diagram: Delivering a Video Segment

The TV has permission to play *Harbor Lights*. It chooses [the second 720p segment](#understanding-hls-playlists-and-dash-manifests), covering seconds 4–8. Follow the numbered arrows. **A cache hit goes straight from step 4 to step 8.** The dashed arrows show the extra work on a miss.

![C4 collaboration diagram. DNS returns an edge address, the TV requests segment 2 and the router checks access. A miss requires steps 5 to 7 to fetch and cache the segment. Both successful paths return the bytes at step 8.](assets/netflix/cdn-segment-delivery.svg)

[Full-size SVG](assets/netflix/cdn-segment-delivery.svg) · [PlantUML source](assets/netflix/cdn-segment-delivery.puml)

| Step | What happens |
| --- | --- |
| **1. Resolve the name** | The player asks its DNS resolver for the media hostname’s address. |
| **2. Find the edge** | The DNS resolver returns an IP address for the selected site. The player can reuse a cached DNS answer or an existing connection for later segments. |
| **3. Request the segment** | The TV sends an HTTPS request for `720p/seg-2.m4s` within package version 7, including its delivery grant. |
| **4. Check access and look up the file** | The router rejects an invalid or expired grant. Otherwise, it forwards the request internally to a healthy server with spare capacity. The player needs no extra HTTP redirect. A fresh copy in that server’s cache is a **hit**. |
| **5. Handle a miss** | If the segment is absent, the cache asks the origin fetcher for the exact version requested. |
| **6. Read the source copy** | In this example the fetcher reads the segment from S3. An upstream cache can satisfy this read in a larger deployment. |
| **7. Fill the cache** | The fetcher supplies the bytes to the edge server, which keeps a reusable copy according to the cache policy. |
| **8. Deliver the segment** | The edge sends the bytes back over the TV’s connection. Playback can continue as bytes arrive. |

> **What changes for the next viewer?** A second authorized viewer reaching the same cache can reuse the same segment. Choosing 1080p instead requires a different file, even though it covers the same four seconds.

Versioned media objects can be cached by package, track and segment. Validate viewer access before a shared-cache lookup and use a media key that identifies the actual bytes. On a pull-through miss, fetch through an origin shield where available, coalesce requests for the same bytes and bound origin traffic. Catalog and manifest caching have their own freshness rules. Personalized manifests and session data require private or appropriately scoped caching. [CloudFront access checks](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html) · [Metadata and media caching](#caching-and-content-delivery)

#### Netflix Open Connect Delivery

Netflix operates [Open Connect](https://openconnect.netflix.com/en/) and works with internet service providers to place appliances inside their networks. The next diagram separates the scheduled transfer of media to those appliances from a viewer’s request to play a title.

![Open Connect delivery view. The application authorizes playback, steering considers ISP network routes and edge eligibility, and the device fetches media from an embedded appliance or via a peered site. Scheduled fill is a separate path from viewer delivery.](assets/netflix/open-connect-delivery.svg)

**Netflix Open Connect.** Netflix documents **push fill**, with embedded appliances primarily filling during their off-peak window. Peering provides delivery and resilience, including when embedded appliances are unavailable or unsuitable. Netflix describes steering with ISP BGP advertisements and its Open Connect control plane. Content placement and network eligibility both matter. [Open Connect fill patterns](https://openconnect.zendesk.com/hc/en-us/articles/360035618071-Fill-patterns) · [Open Connect network configuration](https://openconnect.zendesk.com/hc/en-us/articles/360035533071-Network-configuration) · [Netflix cache-miss analysis](https://netflixtechblog.com/driving-content-delivery-efficiency-through-classifying-cache-misses-ffcf08026b6c)

```mermaid
sequenceDiagram
    participant V as Media publishing
    participant S as Distribution scheduler
    participant F as Approved fill source
    participant E as Open Connect appliance
    V-->>S: Approved package available
    S-->>E: Schedule package in fill plan
    Note over E: Fill primarily during off-peak window
    E->>F: Request planned content
    F-->>E: Transfer media files
    E->>E: Store and report available content
```

```mermaid
flowchart TD
    P["Player has authorized manifest"] --> E{"Eligible delivery endpoint?"}
    E -->|"Yes"| R["Request versioned media bytes"]
    E -->|"Unavailable or unreachable"| B["Select alternate eligible edge or peered site"]
    B --> R
    R --> C{"Requested bytes available?"}
    C -->|"Hit"| V["Deliver media directly to player"]
    C -->|"Generic pull CDN miss"| O["Fetch via origin shield and cache"]
    O --> V
    C -->|"Open Connect object unavailable"| B
```

The retry loop is bounded. Refresh steering information or switch to another eligible delivery endpoint within the playback budget. If there is no viable path, surface a playback error and record the reason. For version withdrawal, enforce rights on the authorization path and invalidate relevant manifests and caches. Short-lived access and licenses bound previously issued access.

#### Segment Size and Download Time

![Adaptive bitrate example. A slow connection leads the player to request a 1.5 megabit-per-second rendition. With a faster connection and a healthy buffer, it can request a higher rendition at a later segment boundary.](assets/netflix/adaptive-bitrate.svg)

**Adaptive bitrate (ABR)** is the player choosing a representation for the next segment. With four-second segments, renditions at **1.5, 3, and 6 Mb/s** average around **0.75, 1.50, and 3.00 MB** per segment. At **2 Mb/s** measured throughput, a 1.5 Mb/s segment takes about **3 s** to download. A 6 Mb/s segment takes about **12 s**, putting a short buffer at risk. At **8 Mb/s**, a 6 Mb/s segment takes about **3 s**, so a supported device with a healthy buffer can consider switching up. These estimates use idealized throughput. The player also accounts for round trips, variable segment sizes, and safety margin before increasing quality. [HLS specification](https://www.rfc-editor.org/rfc/rfc8216.html) · [CDNs and Origin Traffic](Distributed-Systems-Building-Blocks.md#cdns-and-origin-traffic)

#### Content Security and DRM

**Why does the TV need a license if it can already download the movie?** During [packaging](#video-encoding-and-transcoding), the workers encrypt protected tracks. A CDN edge can reuse the same encrypted segment for many authorized viewers. Each device still needs a valid **Digital Rights Management (DRM)** license to decrypt and play it.

For *Harbor Lights*, three decisions happen during playback. The **Playback API** checks whether the profile, subscription, territory and release window permit streaming. The **CDN** checks whether the request may fetch the file. The **DRM License Service** checks whether the device may decrypt the protected tracks and for how long.

```mermaid
sequenceDiagram
    autonumber
    participant TV as TV player
    participant P as Playback API
    participant L as DRM License Service
    participant E as CDN edge
    Note over TV,L: Playback and license calls go through the API gateway
    TV->>P: Request a session for Harbor Lights
    P->>P: Check profile, plan, territory and release window
    alt Playback denied
        P-->>TV: Deny the session
    else Playback approved
        P-->>TV: Session ID, temporary media access and license URL
        TV->>E: Request manifest with delivery grant
        E-->>TV: Return manifest after checking access
        TV->>L: Send device challenge and session proof
        L->>L: Verify session, rights and device policy
        alt License denied
            L-->>TV: Deny license
            TV->>TV: Stop protected playback
        else License issued
            L-->>TV: Return device-compatible license
            TV->>E: Request a segment with delivery grant
            E->>E: Check access even on a cache hit
            E-->>TV: Return encrypted bytes if authorized
            TV->>TV: Decrypt and play under the license rules
        end
    end
```

A **challenge** is a license request generated by the device’s DRM software. The [License API](#video-api-design) handles it using a compatible system such as Google Widevine, Microsoft PlayReady or Apple FairPlay. If the license expires, the player must renew it to continue protected playback. These controls help enforce licensing agreements and reduce unauthorized copying, but cannot eliminate piracy. [Widevine licensing](https://developers.google.com/widevine/drm/overview) · [CloudFront delivery grants](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html)

#### CDN Integration with Other Services

Follow *Harbor Lights* from the homepage to the first frame. Some services supply files to the CDN, while others influence what the player requests or measure the result.

| Service | How it works with the CDN |
| --- | --- |
| **Video Service** | Encoding Workers publish manifests and segments to S3. The Playback API grants access. The player requests the files from the CDN, which can fetch missing copies from S3. |
| **Recommendation Service** | Ranks titles for Alex’s homepage. If Alex selects *Harbor Lights*, the player starts a playback session. A recommendation row lists titles, while an HLS playlist lists playback options or segments for one title. |
| **Analytics and Reporting Service** | Receives player events through Event Intake and Kafka. Compare startup delays and buffering by region with CDN performance over the same period to investigate where viewers experience problems. |
| **DRM License Service** | Issues licenses to eligible devices through the application API. The CDN serves encrypted segments independently, so a cache hit can reuse the bytes without sharing a viewer’s license. |
| **Monitoring and Logging** | Track edge errors, cache-hit ratio and origin latency. If buffering rises as cache hits fall, check whether extra origin requests are slowing delivery. Keep signed URLs and license data out of logs. [CloudFront monitoring](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/monitoring-using-cloudwatch.html) |

#### Worked Example: Netflix Streaming in Azerbaijan

**When someone in Baku presses Play, does the movie travel from the US?** The device requests playback access from Netflix’s application services. It then fetches media from a suitable Open Connect endpoint. A nearby appliance may serve the title, or the player may reach another eligible site through the ISP. The location of Netflix headquarters tells us little about that route.

![A viewer in Azerbaijan requests playback access from Netflix services and can stream through the ISP from an embedded appliance or a peered Open Connect site. Local network evidence is shown separately.](assets/netflix/netflix-azerbaijan-delivery.svg)

| Layer | Responsibility in this example |
| --- | --- |
| Application services on AWS | Handle account requests, recommendations and playback coordination. [Netflix’s cloud architecture](https://about.netflix.com/en/news/completing-the-netflix-cloud-migration) |
| Open Connect | Select suitable delivery locations and serve video and audio. Availability of the requested files, network routes and server health affect selection. |
| Access network | The viewer’s internet service provider (ISP) connects the home or mobile device to the selected endpoint. |
| TV, phone or browser | Request segments, monitor throughput, buffer and decode media, and adjust quality. |

Netflix offers [service in Azerbaijan](https://www.netflix.com/az/). [Netify’s Azerbaijan listing](https://www.netify.ai/resources/cdn/netflix-cdn/country/az) associates Netflix CDN endpoints with Delta Telecom and AzerTelecom. This third-party evidence supports the possibility of local delivery. It leaves the physical facilities, appliance counts, commercial agreements and route for a particular stream unverified.

**Who provides the infrastructure?** In Netflix’s [Open Connect partner program](https://openconnect.netflix.com/en/), qualifying ISPs can host appliances supplied at no charge. The following describes that general arrangement.

| Netflix | Participating ISP |
| --- | --- |
| Supplies the Open Connect Appliance and its software | Provides rack space, electricity, cooling and network connectivity |
| Coordinates content placement and scheduled fills | Integrates the appliance with local routing and coordinates fill windows |
| Monitors the appliance and provides technical support | Maintains the site and helps troubleshoot local connectivity |

Networks can also exchange traffic through **settlement-free peering**. Neither network charges the other for that exchange. A peered site can serve a viewer even when an embedded appliance lacks the required file. [CDN business models](Distributed-Systems-Building-Blocks.md#how-the-cdn-business-model-works)

**A FAST.com observation from Azerbaijan**

![One FAST.com run reported 350 Mbps down, 210 Mbps up, 3 ms unloaded and 22 ms loaded latency. The listed server locations were Baku and Frankfurt.](assets/netflix/netflix-fast-com-baku-example.svg)

To repeat the observation, open [FAST.com](https://fast.com/), let the download test finish, choose **Show more info** and wait for the remaining measurements. Compare the **Server(s)** labels and latency across runs. FAST.com transfers test data to and from Netflix servers.

| Evidence | What it tells us |
| --- | --- |
| **Observed** | One run listed Baku, Azerbaijan and Frankfurt, Germany. Download was 350 Mb/s and upload was 210 Mb/s. Latency rose from 3 ms unloaded to 22 ms under load. |
| **Reasonable inference** | The 3 ms result is consistent with a short network path. The additional 19 ms shows how much latency increased during this test. |
| **Still unknown** | The result cannot assign each measurement to a city, identify a physical rack or ISP agreement, or establish where a TV fetched a specific movie. Frankfurt’s label alone does not establish a backup route. |

**Why invest in a dedicated CDN?** Reusing popular segments near viewers can reduce long-distance traffic and delivery costs. Faster segment arrivals can shorten startup and reduce buffering. Multiple eligible locations improve resilience. Netflix can add delivery capacity independently of its application services. Encoding quality, player adaptation and the viewer’s access network also affect the experience.

For historical scale, [Netflix reported in December 2022](https://about.netflix.com/en/news/open-connect-celebrating-a-decade-of-smooth-and-efficient-streaming) that Open Connect had **18,000 servers in 6,000 locations across 175 countries**. These figures describe the network at that time.

### Supporting Services

| Service | Interface and workflow | Failure behavior |
| --- | --- | --- |
| **Catalog Service** | `GET /v1/catalog/{titleId}` reads title metadata. The service owns territory rights and publishes versioned changes, including withdrawals. | Playback checks authoritative rights independently of the search index. |
| **Search Service** | `GET /v1/search?q=...` applies region and profile filters. The index supports lexical search, autocomplete, and typo-tolerant matching. Evaluate semantic search on judged queries before adopting it. | Search can use a recently verified projection. Recover missing index updates through replay or rebuild. |
| **Billing and Subscription Service** | `GET /v1/subscription` reads the current plan. Support upgrades, downgrades, cancellation, and invoice history. Verify provider webhooks, deduplicate by event ID, and reconcile uncertain sequences against provider records. Update the subscription and outbox in one transaction. | Handle delayed or duplicate callbacks without charging twice or restoring expired rights from an older event. Pause new playback grants if the required entitlement cannot be verified. |
| **Analytics and Reporting Service** | Stream client quality events and service events to governed storage. Aggregate play-start failures, regional throughput, rebuffering, and business outcomes. | Keep analytics off the playback path. Track consumer lag and replay within retention. Protect profile identifiers. |
| **Notification Service** | Send approved release and account events through a consent-aware worker to APNs, FCM, or email. Use an event and channel idempotency key. | Retry transient failures within a deadline. Expire notifications whose information is no longer current. |
| **Monitoring and Logging** | Collect request and worker logs, metrics, and traces. Show startup failures, playback API latency, and encoding queue age in dashboards. Alert on sustained user impact. | Correlate logs and traces to diagnose a failed request. Track telemetry collection failures independently and exclude secrets from logs and traces. |

See [Distributed Messaging and Event-Driven Architecture](Distributed-Messaging-and-Event-Driven-Architecture.md) for the outbox, work queues, and retained event streams. See [REST and HTTP Semantics](API-Design-Microservices-Security-and-Observability.md#rest-and-http-semantics) for API contracts.

### Scaling, Failure Modes, and Recovery

The [C4 production deployment diagram](#c4-deployment-diagram-production) shows where the application replicas, regional services, and delivery edge sit. Use those boundaries to decide which resources to scale independently and which failures to exercise.

| Scenario | Signal | Design response |
| --- | --- | --- |
| Popular season release | Edge egress saturation, rising fill backlog, regional startup failures | Preposition versions by likely demand. Reserve capacity, spread eligible delivery load, and limit fallback traffic to origin. Prefer measured regional demand forecasts over global popularity counts. |
| Edge or regional service loss | Abrupt failures grouped by ISP, region, or service | Pick an eligible alternate edge within the player retry budget. Shift API traffic with health and headroom checks. Fence writers before changing the home region for state. |
| Catalog cache is cold | Cache hit rate falls and database wait rises | Coalesce misses, warm hot entries, and shed optional homepage requests first. Retain current entitlement checks for playback. |
| Hot viewing partition | Write latency and queue age rise for a key or shard | Partition progress by profile and playable. Bucket history, limit redundant client updates, and monitor skew. |
| Partial encoding job or queue delay | Oldest queued job rises before a release, or a required rendition fails QA | Isolate worker pools by workload, retry the failed subtask, and leave the currently published package intact. Verify release readiness before announcing availability. |
| Recommendation timeout or stale features | Fallback use, feature age, and recommendation latency rise | Use eligible regional rows and fix the affected feature or deployment. Verify playback availability independently. |
| License expiry or entitlement change | License errors and playback denials increase | Reauthorize before renewal. Give the viewer a clear reason when the title is unavailable under current policy. |
| Playback events lag or arrive out of order | Consumer lag, duplicate rate, and progress age rise | Replay retained events and deduplicate side effects. Keep progress ordering local to its authoritative write, then validate catch-up by profile and playable. |

Use independent capacity controls for CDN egress, application APIs, model servers, and encoding workers. Route by availability and load, and promote a replica only when its service is ready. Exercise failover, backups, restores, and priority shedding before a major release. Monitor both server telemetry and player quality, with alerts tied to startup, rebuffering, and errors. [Netflix prioritized load shedding](https://netflixtechblog.com/enhancing-netflix-reliability-with-service-level-prioritized-load-shedding-e735e6ce8f7d) · [SLIs, SLOs, and SLAs](API-Design-Microservices-Security-and-Observability.md#slis-slos-and-slas)

Netflix’s published chaos engineering examples test how systems respond to instance and regional loss. In this design, a controlled exercise could take one delivery edge out of rotation and verify that eligible players switch within their startup budget. Define the expected outcome and when to stop the exercise before injecting a failure. [Netflix chaos engineering](https://netflixtechblog.com/chaos-engineering-upgraded-878d341f15fa)

## Summary and Design Recall

*Harbor Lights* starts with a licensed source upload. A background pipeline builds and validates a playable package before publication. An eligible TV session receives manifest access and a license. The player obtains media from an edge and adapts quality as conditions change. The phone later reads the profile’s accepted checkpoint. Viewing events can improve the next recommendations while the playback path keeps serving.

> **Recall:** Authorize in the application, deliver from the edge, adapt in the player, and process new content and feedback in the background.

1. Start with viewer and publisher requirements. Define what counts as a successful start.
2. Separate titles from playables and resume state from event history.
3. Calculate storage, playback starts, segment requests, and delivery bandwidth separately.
4. Trace both the control and media paths. Show where DRM, ABR, and cache checks occur.
5. Explain what happens when encoding fails, a title becomes ineligible, an edge is lost, or a profile resumes on another device.

## Further Reading

- [System Design Guide for Software Professionals](https://www.oreilly.com/library/view/system-design-guide/9781805124993/), chapter *Designing a Service Like Netflix*
- [GeeksforGeeks, System Design Netflix](https://www.geeksforgeeks.org/system-design/system-design-netflix-a-complete-architecture/)
- [Netflix Open Connect](https://openconnect.netflix.com/en/) and [Partner Deployment Guide](https://openconnect.netflix.com/en/deploymentGuide)
- [Netflix, Rebuilding the Video Processing Pipeline](https://netflixtechblog.com/rebuilding-netflix-video-processing-pipeline-with-microservices-4e5e6310e359)
- [Netflix, Supporting Diverse ML Systems](https://netflixtechblog.com/supporting-diverse-ml-systems-at-netflix-2d2e6b6d205d)
- [Netflix, Foundation Model for Personalized Recommendation](https://netflixtechblog.com/foundation-model-for-personalized-recommendation-1a0bd8e02d39)
- Netflix Research has topic collections for [Recommendations](https://research.netflix.com/research-area/recommendations) and [Machine Learning](https://research.netflix.com/research-area/machine-learning), plus a searchable [Publications Archive](https://research.netflix.com/archive).
- [Netflix, Service-Level Prioritized Load Shedding](https://netflixtechblog.com/enhancing-netflix-reliability-with-service-level-prioritized-load-shedding-e735e6ce8f7d)
