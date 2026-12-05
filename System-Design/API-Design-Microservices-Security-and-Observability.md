# API Design, Microservices, Security, and Observability

## Table of Contents

- [Overview and the Whole Request](#overview-and-the-whole-request)
- [REST, GraphQL, and gRPC](#rest-graphql-and-grpc)
  - [REST and HTTP Semantics](#rest-and-http-semantics)
    - [Designing the Contract with OpenAPI and Swagger](#designing-the-contract-with-openapi-and-swagger)
  - [GraphQL and Field Selection](#graphql-and-field-selection)
  - [gRPC and Typed Remote Calls](#grpc-and-typed-remote-calls)
    - [Follow One gRPC Call](#follow-one-grpc-call)
    - [Testing and Debugging gRPC](#testing-and-debugging-grpc)
  - [One Album, Three API Designs](#one-album-three-api-designs)
  - [How to Choose an API Style](#how-to-choose-an-api-style)
- [Architecture, Gateways, and Service Communication](#architecture-gateways-and-service-communication)
  - [Monoliths, Microservices, and Serverless](#monoliths-microservices-and-serverless)
  - [API Gateway](#api-gateway)
  - [Service Discovery](#service-discovery)
  - [Service Meshes and Proxies](#service-meshes-and-proxies)
    - [Worked Example: Istio Sidecars in Kubernetes](#worked-example-istio-sidecars-in-kubernetes)
    - [How to Choose a Mesh or Proxy](#how-to-choose-a-mesh-or-proxy)
    - [How to Validate a Mesh Choice](#how-to-validate-a-mesh-choice)
  - [Synchronous and Asynchronous Communication](#synchronous-and-asynchronous-communication)
    - [Choose an Interaction Style](#choose-an-interaction-style)
- [Rate Limiting and Throttling](#rate-limiting-and-throttling)
  - [Leaky Bucket Worked Example](#leaky-bucket-worked-example)
  - [Token Bucket Worked Example](#token-bucket-worked-example)
  - [Fixed-Window Counter Worked Example](#fixed-window-counter-worked-example)
  - [Sliding-Window Log Worked Example](#sliding-window-log-worked-example)
  - [Sliding-Window Counter Worked Example](#sliding-window-counter-worked-example)
  - [Choose a Rate Limiting Algorithm](#choose-a-rate-limiting-algorithm)
- [Security Across the Request Path](#security-across-the-request-path)
  - [Security Foundations and OWASP](#security-foundations-and-owasp)
  - [Authentication and Authorization](#authentication-and-authorization)
    - [Choose Access Controls by Requirement](#choose-access-controls-by-requirement)
    - [Implementing the Access Controls](#implementing-the-access-controls)
  - [Encryption and Data Protection](#encryption-and-data-protection)
  - [API and Browser Security](#api-and-browser-security)
  - [Database Security](#database-security)
    - [Vault and Leased Database Credentials](#vault-and-leased-database-credentials)
  - [Network and Infrastructure Security](#network-and-infrastructure-security)
    - [Demilitarized Zone and Private Services](#demilitarized-zone-and-private-services)
- [Distributed Logging](#distributed-logging)
- [Metrics in a Distributed System](#metrics-in-a-distributed-system)
  - [SLIs, SLOs, and SLAs](#slis-slos-and-slas)
- [Alerting in a Distributed System](#alerting-in-a-distributed-system)
  - [Choose Alerting Tools by Requirement](#choose-alerting-tools-by-requirement)
- [Distributed Tracing](#distributed-tracing)
  - [How Python Services Produce a Trace](#how-python-services-produce-a-trace)
  - [Read the Album API Trace Viewer](#read-the-album-api-trace-viewer)
  - [Choose Tracing Tools by Requirement](#choose-tracing-tools-by-requirement)
  - [Langfuse for AI and Agent Traces](#langfuse-for-ai-and-agent-traces)
- [Worked Incident and Recall](#worked-incident-and-recall)
- [Final Design Review Checklist](#final-design-review-checklist)
- [Related Notes and Source Coverage](#related-notes-and-source-coverage)

## Overview and the Whole Request

> **An API defines what a client can ask for. Security decides whether the request may proceed. Observability helps explain what happened.**

A support agent opens the refund review for **order #481**. The page needs the evidence album, including its photos and comments. The browser calls the Support API. The gateway checks the request, the Support Service checks access to the order, and the Evidence Service retrieves the album. When the page slows down, the team uses telemetry from the same request to find the delay.

![A browser requests the evidence album for order 481. The API gateway checks the caller and rate limit, the Support Service checks permission on the order, and the Evidence Service reads the data store. Gateway and services emit logs, metrics, and spans.](assets/api-security-observability-request.svg)

| Term | Mental model | In this request |
| --- | --- | --- |
| **Application programming interface (API)** | A contract for exchanging requests, responses, or messages | Retrieve an evidence album by ID |
| **Client and server** | The client asks for work. The server handles it. A service can play either role at different points. | Support serves the browser and calls Evidence |
| **Request and response** | The request says what the caller wants. The response gives the result or an error. | An album lookup returns assets, comments, or a rejection |
| **Contract** | The operation, data shape, errors, and behavior that both sides agree on | An API specifies how clients identify an album and what they can retry |
| **Trust boundary** | A place where the system checks assumptions about identity, permissions, or input | The browser crosses the public edge. Support checks access to the specific order. |
| **Telemetry** | Measurements and records emitted while the system runs | A request count, a warning log, and a span for the database lookup |

| Study question | Start here |
| --- | --- |
| What can the client ask for? | [REST, GraphQL, and gRPC](#rest-graphql-and-grpc) |
| How does the request reach the right service? | [Architecture, gateways, and service communication](#architecture-gateways-and-service-communication) |
| Who can do this, and how much traffic can they send? | [Security](#security-across-the-request-path) and [rate limiting](#rate-limiting-and-throttling) |
| What happened, how often, and where was the delay? | [Logs](#distributed-logging), [metrics](#metrics-in-a-distributed-system), [alerts](#alerting-in-a-distributed-system), and [traces](#distributed-tracing) |

## REST, GraphQL, and gRPC

An API design decides **how callers express a request**. REST exposes resources, GraphQL lets callers select fields, and gRPC exposes typed operations. All three can coexist in one system. For example, a browser can use an HTTP resource API while Support calls Evidence over gRPC.

### REST and HTTP Semantics

**Representational State Transfer (REST)** is an architectural style. A **resource** is something the API identifies, such as user 123 or an evidence album. A **Uniform Resource Identifier (URI)** identifies it, and a **representation**, often JSON, carries its data. HTTP methods contribute meaning to requests, including the familiar create, read, update, and delete operations known as **CRUD**.

- **Client/server separation.** The client owns presentation and interaction. The server owns the contract and business rules.
- **Stateless interactions.** Each request contains the information needed to interpret it, including credentials where required. The server can still persist users, sessions, and orders. A deployment can route requests to different replicas when their dependencies can support that.
- **Uniform interface.** Resources have identifiers, clients act on representations, messages describe how to interpret them, and hypermedia can advertise next actions. Many HTTP JSON APIs apply part of this style.
- **Cacheability.** Response metadata tells clients and intermediaries what they may reuse. Shared caches need explicit care for private responses.
- **Layers.** Clients can go through proxies, gateways, or caches while interacting with the same interface. Code on demand is an optional REST constraint. [Fielding’s REST dissertation chapter](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) · [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) · [HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html)

| Method | User API example | Meaning | Retry consideration |
| --- | --- | --- | --- |
| **GET** | `GET /api/v1/users` or `GET /api/v1/users/123` | Retrieve a representation | Safe and idempotent by HTTP semantics |
| **POST** | `POST /api/v1/users` | Submit data for processing, here to create a user | Define an application idempotency contract for retryable creation |
| **PUT** | `PUT /api/v1/users/123` | Create or replace the representation at that URI as allowed by the contract | Idempotent by HTTP semantics |
| **PATCH** | `PATCH /api/v1/users/123` | Apply a patch, such as a display-name change | Depends on the selected patch operation and contract |
| **DELETE** | `DELETE /api/v1/users/123` | Remove the target association | Idempotent effect. A repeat can return a different status. |

**Safe** methods ask for read-only behavior. **Idempotent** means repeating the same request has the same intended effect as applying it once. A status can change across attempts. For a refund or other money movement, persist an idempotency key and its outcome with the business action, and define how a repeat with a different payload is handled. [HTTP method properties](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2) · [PATCH](https://www.rfc-editor.org/rfc/rfc5789.html)

| Status | What the client learns | Example |
| --- | --- | --- |
| `200 OK` | The request succeeded | Album returned |
| `201 Created` | A resource was created | New user, with a `Location` header where appropriate |
| `204 No Content` | The request succeeded with an empty response body | User removed |
| `400 Bad Request` | The request is invalid | A required field is missing |
| `401 Unauthorized` | Valid authentication credentials are required | Missing or invalid access token |
| `403 Forbidden` | The server understands the request and refuses it | Agent lacks access to the order |
| `404 Not Found` | The resource is absent or the server chooses to hide its existence | Unknown album |
| `409 Conflict` | The request conflicts with current state | Idempotency key reused with a different payload |
| `429 Too Many Requests` | The applicable rate limit was exceeded | Client is sending above its budget |
| `500 Internal Server Error` | An unexpected server error prevented completion | Album handler fails |
| `503 Service Unavailable` | The service is temporarily unable to handle the request | Evidence is overloaded |

Use predictable noun-based paths and consistent naming, such as kebab-case for multiword paths. Choose pagination, filtering, and sorting together and specify stable ordering and page limits. Use additive changes where possible, document a deprecation period, and version incompatible contracts with a scheme such as `/api/v1`. Cache eligible reads with `Cache-Control` and consider validators such as ETags. For error responses, define a stable shape such as `application/problem+json` and keep implementation details in internal logs. [HTTP Problem Details](https://www.rfc-editor.org/rfc/rfc9457.html)

A `401` response includes an applicable `WWW-Authenticate` challenge. Credentials and case evidence should stay out of URLs and shared caches. [HTTP authentication](https://www.rfc-editor.org/rfc/rfc9110.html#section-11)

```http
GET /api/v1/albums/alb-481 HTTP/1.1
Host: support.example
Accept: application/json
```

**cURL** can inspect headers and status in a terminal. **Postman** can save an equivalent request and show its response. The example host is illustrative. REST is often a good fit for public APIs, CRUD, admin tools, and content-management systems. A granular contract may require several round trips for a nested screen. A larger representation can deliver unused fields. [cURL documentation](https://curl.se/docs/) · [Postman request guide](https://learning.postman.com/docs/sending-requests/requests/)

#### Designing the Contract with OpenAPI and Swagger

> **OpenAPI describes the HTTP API contract. Swagger UI turns that description into interactive documentation.**

In **design-first** work, the system architect or designer leads the contract design with the teams building and using the API. Agree on the operations, data shapes, access requirements, and expected failures before implementing the handlers. Review changes with API consumers and test that the implementation still matches the contract.

An OpenAPI document can be written in YAML or JSON. **Swagger Editor** helps author and validate it, and **Swagger UI** displays the operations, schemas, and examples for readers. Swagger UI can also send requests when an endpoint is configured and reachable. Design-first projects often use the document for review, documentation, mocks, or code generation. In a code-first project, the API framework can generate the document from the implementation. Both workflows need compatibility checks as the API evolves. [OpenAPI 3.1 specification](https://spec.openapis.org/oas/v3.1.0.html) · [Swagger Editor](https://swagger.io/open-source/swagger-editor/) · [Swagger UI](https://swagger.io/open-source/swagger-ui/)

This OpenAPI 3.1 example describes the aggregate album read from order #481. The `id` path parameter selects the album. A successful response returns its assets and their comments. The common error body uses the HTTP Problem Details format.

```yaml
openapi: 3.1.0
info:
  title: Support Evidence API
  version: 1.0.0
paths:
  /api/v1/albums/{id}:
    get:
      operationId: getAlbum
      summary: Read an evidence album
      security:
        - bearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
          schema: {type: string}
          example: alb-481
      responses:
        '200':
          description: Album and its evidence assets
          content:
            application/json:
              schema: {$ref: '#/components/schemas/Album'}
              example:
                id: alb-481
                assets:
                  - id: a-1
                    comments: [{text: Receipt checked}]
                  - id: a-2
                    comments: [{text: Delivery photo checked}]
        '401':
          description: Valid authentication credentials are required
          headers:
            WWW-Authenticate:
              schema: {type: string}
              example: Bearer
          content:
            application/problem+json:
              schema: {$ref: '#/components/schemas/Problem'}
        '403':
          description: The caller lacks permission to read this album
          content:
            application/problem+json:
              schema: {$ref: '#/components/schemas/Problem'}
        '404':
          description: Album not found
          content:
            application/problem+json:
              schema: {$ref: '#/components/schemas/Problem'}
        '429':
          description: Request budget exceeded
          headers:
            Retry-After:
              schema: {type: string}
              example: '30'
          content:
            application/problem+json:
              schema: {$ref: '#/components/schemas/Problem'}
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    Album:
      type: object
      required: [id, assets]
      properties:
        id: {type: string}
        assets:
          type: array
          items: {$ref: '#/components/schemas/Asset'}
    Asset:
      type: object
      required: [id, comments]
      properties:
        id: {type: string}
        comments:
          type: array
          items: {$ref: '#/components/schemas/Comment'}
    Comment:
      type: object
      required: [text]
      properties:
        text: {type: string}
    Problem:
      type: object
      required: [title, status]
      properties:
        title: {type: string}
        status: {type: integer}
```

The gateway and service implement the behaviors described by this document. The gateway validates the token and applies the request budget. Support checks whether the caller may read the album for order #481. Contract tests can check the successful response and the expected `401`, `403`, `404`, and `429` cases. [Gateway request flow](#api-gateway) · [HTTP Problem Details](https://www.rfc-editor.org/rfc/rfc9457.html)

### GraphQL and Field Selection

**GraphQL** is a query language and execution model for APIs. A **schema** describes the types and operations. **Schema Definition Language (SDL)** is one way to write that contract. A **resolver** supplies a field’s value from application data. The client asks for a tree of fields, and the execution engine builds the corresponding result.

```graphql
type Query {
  album(id: ID!): Album
}
type Mutation {
  addAlbumComment(assetId: ID!, text: String!): Comment!
}
type Subscription {
  albumUpdated(albumId: ID!): Album!
}
type Album {
  id: ID!
  assets: [Asset!]!
}
type Asset {
  id: ID!
  comments: [Comment!]!
}
type Comment {
  id: ID!
  text: String!
}
```

| Operation | Album example | When it fits |
| --- | --- | --- |
| **Query** | Read the album, asset IDs, and comment text | A screen needs a selected representation |
| **Mutation** | `addAlbumComment(assetId: "a-1", text: "Receipt checked") { id text }` | An authorized caller changes state |
| **Subscription** | `albumUpdated(albumId: "alb-481") { id }` | A client needs ongoing updates |

```graphql
mutation AddEvidenceComment {
  addAlbumComment(assetId: "a-1", text: "Receipt checked") {
    id
    text
  }
}

subscription WatchEvidenceAlbum {
  albumUpdated(albumId: "alb-481") {
    id
  }
}
```

Send the mutation and subscription as separate operations. The mutation adds a comment, and the subscription observes future album changes.

A common design serves queries and mutations at `/graphql`, often with HTTP POST. A server can also support GET for eligible read queries. Subscription transport is an implementation choice, for example WebSockets or a supported streaming HTTP transport. The schema specifies what a client can request. Resolvers still enforce authorization and may perform multiple backend operations. A response can contain partial `data` and an `errors` list, so clients also inspect the response body.

Use meaningful types, limit page sizes, and consider a connection model with **edges** and cursors for large collections. A nested selection may trigger **N+1** work if one resolver loads the assets and then separately queries comments for each asset. **DataLoader** can batch lookups and reuse results within the request. Apply field authorization, complexity or depth limits, and bounded resolver timeouts. Plan cache keys for the query, variables, and permission scope. Deprecate fields and give clients a migration window.

`GraphiQL` is an interactive GraphQL IDE. **GraphQL Playground** is another IDE found in older projects. These are useful when testing a schema. React, Vue, and Angular single-page apps, mobile clients, developer portals, and gateway aggregation can benefit when different screens need different fields. Query planning, authorization, caching, and debug effort grow with the complexity of the schema. [GraphQL Learn](https://graphql.org/learn/) · [GraphQL over HTTP](https://graphql.org/learn/serving-over-http/) · [Subscriptions](https://graphql.org/learn/subscriptions/) · [DataLoader](https://github.com/graphql/dataloader) · [GraphiQL](https://github.com/graphql/graphiql) · [GraphQL Playground](https://github.com/graphql/graphql-playground) · [React](https://react.dev/) · [Vue](https://vuejs.org/) · [Angular](https://angular.dev/)

### gRPC and Typed Remote Calls

**gRPC** is a remote procedure call framework. The client invokes a named method through a generated client **stub**. The call crosses the network and the server runs the handler. With the usual Protocol Buffers setup, a `.proto` file defines the service and message fields. Tooling generates code for each supported language. Deploy client and server changes compatibly and reserve removed field numbers so they cannot be reused by accident.

```proto
syntax = "proto3";

service EvidenceService {
  rpc GetAlbum (GetAlbumRequest) returns (Album);
}

message GetAlbumRequest {
  string id = 1;
}

message Album {
  string id = 1;
  repeated Asset assets = 2;
}

message Asset {
  string id = 1;
  repeated Comment comments = 2;
}

message Comment {
  string text = 1;
}
```

**What is a generated client?** It is code that a tool creates from an API contract so the calling application can use the API. Here, the Protobuf compiler and gRPC plugin use the `.proto` file to generate the message types and a client **stub**, a local object with methods for calling the remote service. [gRPC core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)

For example, the Support Service creates a `GetAlbumRequest` with ID `alb-481` and calls the stub method for `GetAlbum`. The stub and gRPC runtime encode and send the request to Evidence and decode the reply as an `Album`. The Support application's own code decides when to call, which album to request, and what to do if the call times out. The Evidence application implements the server handler. [gRPC core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)

| Call shape | What flows | Example |
| --- | --- | --- |
| **Unary** | One request and one response | Get the evidence album |
| **Server streaming** | One request and multiple server messages | Watch review updates |
| **Client streaming** | Multiple client messages and one response | Submit a stream of capture metadata |
| **Bidirectional streaming** | Both sides send streams of messages | Exchange device status and commands |

> **HTTP/2 lets several calls share one TCP connection.** The client can send a second request while it is still waiting for the first reply. HTTP/2 uses separate streams to keep each request and its reply together. This is called **multiplexing**.

Protobuf gives a compact typed encoding. End-to-end latency still depends on payloads, the contract shape, processing, connections, and infrastructure. Configure deadlines, cancellation, TLS and call credentials as needed, and use a compatible load-balancing setup. Generated types help polyglot teams, such as a Java service calling a Node.js service, while binary payloads and contract rollout add debugging and tooling work. Browsers usually use **gRPC-Web** through compatible infrastructure, with streaming capabilities that depend on the client and transport. Typed internal services and some interactive or device workloads are common fits. [gRPC core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) · [gRPC-Web](https://github.com/grpc/grpc-web) · [Protobuf schema evolution](https://protobuf.dev/programming-guides/proto3/#updating)

#### Follow One gRPC Call

The Support Service calls `GetAlbum` for `alb-481` using a stub attached to a **channel**. A channel is the reusable client-side connection abstraction for a service target. The gRPC runtime resolves the target as needed and uses the configured load-balancing policy to pick an endpoint. Each attempt in native gRPC uses its own HTTP/2 stream and can share an existing connection with other calls. [gRPC lifecycle](https://grpc.io/docs/what-is-grpc/core-concepts/) · [gRPC service configuration](https://grpc.io/docs/guides/service-config/)

```mermaid
sequenceDiagram
    participant S as Support app
    participant G as Generated stub
    participant C as gRPC channel
    participant E as Evidence handler
    S->>G: GetAlbum for alb-481
    G->>C: Start RPC with typed request
    Note over C: Resolve as needed and select endpoint
    C->>E: Send request on HTTP/2 stream
    E-->>C: Album response and OK status
    C-->>G: Decode response and report status
    G-->>S: Return typed Album
```

**Interceptors** are hooks that run around RPCs on the client or server. For example, a client interceptor can attach trace context and a server interceptor can record the call's latency and status. [gRPC interceptors](https://grpc.io/docs/guides/interceptors/) · [Distributed tracing](#distributed-tracing)

**Deadline and retry example.** Suppose the incoming request has a **250 ms** budget. If Support spends **60 ms** before calling Evidence, at most **190 ms** remains. Pass the remaining budget to Evidence, leaving room for any work Support still needs to do. A retry of `GetAlbum` may be appropriate after a transient failure if the retry policy allows it and enough time remains. Waiting, backoff, and all attempts use the same budget. [gRPC deadlines](https://grpc.io/docs/guides/deadlines/) · [gRPC retries](https://grpc.io/docs/guides/retry/)

When the deadline expires, the caller can see `DEADLINE_EXCEEDED`. When the RPC is cancelled, the handler should stop its local and downstream work where possible. If a write times out, the server may already have committed it. Retry a write only under an idempotency contract that makes repeated attempts safe. [gRPC cancellation](https://grpc.io/docs/guides/cancellation/) · [Refund-review retry example](Distributed-Messaging-and-Event-Driven-Architecture.md#worked-design-refund-review-for-order-481)

#### Testing and Debugging gRPC

| Tool | Use it to |
| --- | --- |
| [`grpcurl`](https://github.com/fullstorydev/grpcurl) | Invoke a gRPC method from the terminal, enter the request as JSON, and read the decoded response. |
| [Postman](https://learning.postman.com/docs/use/send-requests/protocols/grpc/grpc-request-interface/) | Send gRPC requests in a graphical interface and inspect replies, gRPC status codes, and metadata. |
| [`grpcui`](https://github.com/fullstorydev/grpcui) | Open a browser form generated from the service definition and call methods interactively. |
| [`grpcdebug`](https://grpc.io/docs/guides/debugging/) | Inspect channel statistics and diagnose connection or routing problems when the relevant gRPC diagnostic services are enabled. |

**Which tool is like Swagger UI?** For browsing an API and trying calls in a browser, **`grpcui` is the closest counterpart**. It reads the gRPC service definition from `.proto` files or discovers it through server reflection when enabled. [OpenAPI and Swagger](#designing-the-contract-with-openapi-and-swagger) · [grpcui documentation](https://github.com/fullstorydev/grpcui)

| Role | REST over HTTP | gRPC |
| --- | --- | --- |
| API contract | OpenAPI document | `.proto` file |
| Interactive browser tool | Swagger UI | `grpcui` |

To test the album call in `grpcurl` or Postman, use the `GetAlbum` method on `EvidenceService` and enter `{"id":"alb-481"}`. The tool encodes that input as binary Protobuf and displays the decoded reply. A successful call returns an `Album` and gRPC status `OK`. Supply the `.proto` file or use **server reflection**, which lets the server share its service and message definitions with the tool when enabled. [grpcurl schema support](https://github.com/fullstorydev/grpcurl) · [Postman service definitions](https://learning.postman.com/docs/use/send-requests/protocols/grpc/grpc-request-interface/)

### One Album, Three API Designs

![The same album can be retrieved as REST resources, as a GraphQL field selection, or as a typed gRPC GetAlbum call. All three show two evidence assets and their comments.](assets/api-styles-album-comparison.svg)

Use album `alb-481`, with asset `a-1` and comment **Receipt checked**, and asset `a-2` and comment **Delivery photo checked**.

- **REST.** Request `GET /api/v1/albums/alb-481/assets`, then `GET /api/v1/assets/a-1/comments` and the same path for `a-2`. That design uses three requests. An aggregate endpoint such as the album resource can return the whole view in one response.
- **GraphQL.** Send the query below. The client receives the fields it selected. Backend work still depends on batching and the schema’s resolvers.
- **gRPC.** Call `GetAlbum` with `id = "alb-481"`. The typed response contains the two assets and their comment records.

```graphql
query EvidenceAlbum {
  album(id: "alb-481") {
    id
    assets {
      id
      comments { text }
    }
  }
}
```

```json
{
  "data": {
    "album": {
      "id": "alb-481",
      "assets": [
        {"id": "a-1", "comments": [{"text": "Receipt checked"}]},
        {"id": "a-2", "comments": [{"text": "Delivery photo checked"}]}
      ]
    }
  }
}
```

| Question | REST over HTTP | GraphQL | gRPC |
| --- | --- | --- | --- |
| **What does the caller specify?** | Resource and HTTP method | Operation and selected fields | Named typed method and request |
| **Common representation** | JSON is common. HTTP supports other formats. | JSON responses over HTTP are common. | Protobuf binary is the usual encoding. |
| **Browser and tooling** | Native HTTP, cURL, Postman | Native HTTP for queries and mutations, plus schema tooling | gRPC-Web for browsers, generated clients for services, and [gRPC-aware test tools](#testing-and-debugging-grpc) |
| **Caching** | Resource responses can use HTTP cache rules | Often varies by selection, variables, and identity | Commonly handled by application or proxy policy |
| **Streaming** | An HTTP design can expose a stream, for example server-sent events. | Subscriptions can deliver ongoing updates. | The four RPC shapes have explicit stream contracts. |
| **Good fit to evaluate** | Public APIs, CRUD, admin views, broad compatibility | Complex UI views and client-selected data | Typed service APIs and streaming calls |

REST and GraphQL can use HTTP/1.1, HTTP/2, or HTTP/3 where supported by the stack. Standard native gRPC uses HTTP/2. Compare the application contracts separately from the transport and its version.

> **Count the work done for the screen, including backend calls. An API style alone cannot predict request count, payload size, or latency.**

### How to Choose an API Style

First decide whether the caller needs the result now, can check it later, or is informing other services. See the [interaction choice guide](#choose-an-interaction-style).

Choose for each caller and boundary. For **synchronous service-to-service calls**, evaluate **gRPC first** when your team controls both ends and needs a shared typed RPC contract, generated stubs across languages, or streaming. Check client and proxy support before choosing it. REST clients can also be generated from an OpenAPI contract. [gRPC core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) · [OpenAPI Specification](https://spec.openapis.org/oas/v3.1.1.html#introduction)

| Requirement | Evaluate first | Why it fits | What to verify |
| --- | --- | --- | --- |
| Public resource API, broad client compatibility, or cacheable reads | **REST** | Standard HTTP methods, status codes, and cache controls | Test client and intermediary support. Verify which responses may be cached and whether a shared cache may reuse them across users. |
| Web or mobile screens need different fields from related data | **GraphQL** | Clients select the fields they need from a shared schema | Check field-level authorization, resolver work and batching, and latency for representative queries. |
| Internal services need a typed RPC contract with generated stubs or typed streaming | **gRPC** | A shared service definition gives callers typed methods and messages, with explicit streaming contracts | Verify client and proxy support, mixed-version compatibility, and deadline and latency behavior under load. |

**Worked choice for order #481.** The browser needs a predictable album view with broad client support, so expose a **REST** album resource. Support and Evidence are under the same team's control and share the typed `GetAlbum` contract, so use **gRPC** for that internal call. Verify the browser's access checks and cache policy, then test the RPC through the production-style proxy with a deadline and mixed client/server versions. If web and mobile screens later need substantially different fields from the album and related data, evaluate **GraphQL** for the client-facing boundary and measure the resolver workload. [HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) · [GraphQL field selection](https://graphql.org/learn/queries/) · [Protobuf schema evolution](https://protobuf.dev/programming-guides/proto3/#updating)

## Architecture, Gateways, and Service Communication

### Monoliths, Microservices, and Serverless

A **monolith** deploys an application together. A **modular monolith** keeps boundaries within one deployable application. **Microservices** put selected business boundaries into independently deployable services. **Serverless** describes how execution is provided and operated, so a system with either architecture can use serverless components.

| Choice | Example | Why it fits | What to evaluate |
| --- | --- | --- | --- |
| **Monolith or modular monolith** | A small store deploys catalog, cart, and orders together | A small team can test and ship one unit. Modules can keep ownership clear. | Shared releases and scaling. How will module boundaries remain clear? |
| **Microservices** | Checkout scales separately from recommendations or support | Teams can own, deploy, and scale distinct services. | Network delays, dependency failures, local testing, CI/CD, ownership, and operational cost |
| **Serverless functions** | Resize an image on upload or send a signup email | HTTP, database changes, and queues can trigger managed execution. This can suit bursty or intermittent tasks. | Cold starts, concurrency, duration limits, local testing, workflow design, and billing under actual traffic |

A monolith can run on multiple replicas. Splitting it can help isolate failures and releases when service boundaries, fallback behavior, and data ownership support those goals. Independently scaling services may also add operational work. **AWS Lambda** is a managed function platform. A standard Lambda function timeout can be configured up to 900 seconds under the documented limits. Google’s **Cloud Run functions**, formerly Cloud Functions, also runs functions triggered by requests or events. Providers manage infrastructure while the team owns the application, configuration, and behavior under failure. [AWS Lambda timeout](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html) · [Cloud Run functions](https://docs.cloud.google.com/run/docs/functions-with-run) · [Google naming note](https://cloud.google.com/blog/products/serverless/google-cloud-functions-is-now-cloud-run-functions)

### API Gateway

An **API gateway** is an entry point that applies routing and policy across APIs. It can be deployed redundantly. Routing sends the request to the right service. Load balancing selects an available instance for that service. Gateway features vary, and a system can distribute these responsibilities across several components.

```mermaid
sequenceDiagram
    participant Browser
    participant Edge as API gateway
    participant Support as Support Service
    participant Evidence as Evidence Service
    Browser->>Edge: GET album for order 481
    alt Invalid authentication
        Edge-->>Browser: 401
    else Valid identity
        alt Request budget exceeded
            Edge-->>Browser: 429
        else Quota available
            Edge->>Support: Forward request and verified identity context
            alt No permission for this order
                Support-->>Edge: 403
                Edge-->>Browser: 403
            else Permission granted
                Support->>Evidence: Get album
                Evidence-->>Support: Album details
                Support-->>Edge: 200
                Edge-->>Browser: 200
            end
        end
    end
```

| Responsibility | Example |
| --- | --- |
| **Authenticate and apply coarse policy** | Validate an access token at the edge. Support still checks access to this order. |
| **Route and balance** | Route album requests to Support and distribute traffic among healthy Support replicas. |
| **Apply limits** | Give a caller a defined request budget and protect the backend during a surge. |
| **Cache eligible responses** | Share public `GET /categories` responses for an illustrative 60 seconds. Keep permission-scoped album responses private. |
| **Record traffic** | Track request volume, error rate, slow routes, and request IDs. Aggregate geography when it supports a legitimate operational need. |

| Product | Where it fits |
| --- | --- |
| [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) | Managed APIs, with documented integration choices including Lambda, IAM, and CloudWatch |
| [Kong Gateway](https://developer.konghq.com/gateway/) | Gateway with plugins for authentication, limits, logging, and other policies |
| [NGINX](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/) | Reverse proxy, routing, load balancing, and traffic controls |
| [Apigee](https://docs.cloud.google.com/apigee/docs/api-platform/get-started/what-apigee) | API management with policies, analytics, developer portals, and supported monetization options |

### Service Discovery

**Service discovery** helps an application find the current address of a service. Register an instance when it becomes available, make it discoverable once it passes readiness or health checks, and remove it when it leaves or fails. Health checks can use HTTP or heartbeats. Timeouts, cached addresses, and propagation delays matter during restarts.

```mermaid
flowchart TB
    subgraph ClientSide["Client-side discovery"]
        C["Support client"] -->|Lookup| R["Service registry"]
        R -->|Endpoint list| C
        C -->|Client selects| E["Evidence instance"]
    end
    subgraph ServerSide["Server-side discovery"]
        A["Support client"] -->|Stable address| L["Proxy or load balancer"]
        L -->|Uses endpoint information| S["Registry or control plane"]
        L -->|Proxy selects| B["Evidence instance"]
    end
```

Client-side selection offers control over which endpoint to call and puts discovery and balancing logic in each client. Proxy-side selection keeps the calling service simple and centralizes routing, with a network hop and proxy capacity to account for.

| Implementation | Where the endpoints come from and who chooses |
| --- | --- |
| [HashiCorp Consul](https://developer.hashicorp.com/consul/docs/discover) | The service catalog and checks supply endpoint information via DNS or API. A client or proxy uses the results. Consul also offers KV and mesh capabilities. |
| [Netflix Eureka and Spring Cloud Netflix](https://docs.spring.io/spring-cloud-netflix/reference/spring-cloud-netflix.html) | Eureka provides registry information. Netflix Ribbon is a historical client-balancing example. Current Spring integrations can use [Spring Cloud LoadBalancer](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/loadbalancer.html). |
| [Kubernetes Service DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/) | Kubernetes publishes stable Service names, such as `evidence.default.svc.cluster.local`. The Service data path normally routes to an endpoint. With a headless Service, clients can get endpoint addresses and select directly. |
| [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) | The selected controller implements HTTP routing to Services. The Ingress resource, Gateway API, retired community `ingress-nginx` controller, and NGINX products have distinct roles and lifecycles. |
| [AWS Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html) | The load balancer selects from configured eligible targets and uses health checks. Target registration can be automated by the deployment platform. |

See the [worked Consul example](Distributed-Systems-Building-Blocks.md#consul-service-discovery-and-service-mesh) and the [Kubernetes gateways and Ingress notes](Distributed-Systems-Building-Blocks.md#kubernetes-gateways-and-ingress). For lifecycle details, see the [Kubernetes statement on ingress-nginx](https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/).

### Service Meshes and Proxies

A **service mesh** manages how services communicate. Its **control plane** distributes settings and policies. Its **data plane** carries actual calls and applies the settings, often through proxies. **Envoy** is one proxy that can be used in a mesh or on its own.

| Technology | Who configures communication? | What handles the call? | When to evaluate it |
| --- | --- | --- | --- |
| [Istio](https://istio.io/latest/docs/ops/deployment/architecture/) | Istio’s control plane distributes traffic and security configuration. | Sidecar mode uses Envoy. Ambient mode uses [ztunnel and optional Envoy waypoints](https://istio.io/latest/docs/ambient/architecture/data-plane/) for different layers. | A Kubernetes mesh where you need traffic routing, mTLS, and policy with a choice of data-plane models |
| [HashiCorp Consul service mesh](https://developer.hashicorp.com/consul/docs/architecture/data-plane) | Consul supplies discovery information, identities, and configured connection rules called **intentions**. | Envoy proxies handle traffic in the illustrated Consul mesh, using the configuration they receive. | Service discovery and a mesh across environments such as VMs and Kubernetes |
| [Linkerd](https://linkerd.io/docs/reference/architecture/) | Linkerd’s Kubernetes control plane supplies identity, discovery, and policy information. | Linkerd’s own Rust-based proxy carries the calls. | A Kubernetes mesh where automatic mTLS and service telemetry are central requirements |
| [Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/what_is_envoy.html) | Operators can supply configuration directly or through a compatible control plane. | Envoy itself proxies traffic and applies the configured routing, TLS, and filters. | A standalone edge or service proxy, or a data-plane component in a larger system |

![Proxy map for three service meshes. Istio sidecar mode uses Envoy in each pod. Ambient mode uses ztunnel on each node for Layer 4 and optional Envoy waypoints for Layer 7. Consul mesh uses Envoy. Linkerd uses its own Rust-based Linkerd2-proxy.](assets/service-mesh-proxy-map.svg)

Istio ambient mode puts the Layer 4 (transport) proxy on the node. Add an Envoy waypoint when the traffic needs Layer 7 processing, such as HTTP routing. Consul can provide discovery on its own, and Envoy can run as a standalone proxy. [Istio ambient architecture](https://istio.io/latest/docs/ambient/overview/) · [Consul service discovery](https://developer.hashicorp.com/consul/docs/discover) · [Envoy overview](https://www.envoyproxy.io/docs/envoy/latest/intro/what_is_envoy.html)

For the **Support → Evidence** call, suppose the deployment uses Consul mesh. The operator defines an intention that permits the Support service identity to connect to Evidence. Consul distributes the configuration, and the Envoy data plane handles the connection and applies the applicable mesh policy. mTLS verifies the service identities. Support still checks whether the signed-in agent may read order #481. [Consul intentions](https://developer.hashicorp.com/consul/docs/secure-mesh/intention) · [Consul discovery and mesh walkthrough](Distributed-Systems-Building-Blocks.md#consul-service-discovery-and-service-mesh)

> **Discovery finds the endpoint. The control plane supplies the rules. The data plane handles the traffic. Application authorization checks the business action.**

#### Worked Example: Istio Sidecars in Kubernetes

An AI Agent calls a retrieval-augmented generation (RAG) service to retrieve documents for an answer. Both pods are enrolled in Istio sidecar mode and the mesh policy permits the call. Each pod runs its application and an Envoy sidecar. [Istio architecture](https://istio.io/latest/docs/ops/deployment/architecture/)

![Istio sidecar mode for an AI Agent calling a RAG Service. Dashed arrows show istiod sending configuration to the Envoy proxy in each pod. The request travels from the agent to its local Envoy, across mTLS to the RAG pod's Envoy, and on to the service. The response travels back along the same path.](assets/istio-sidecar-request-flow.svg)

1. **Configure.** The Istio control plane, `istiod`, distributes routing and security settings to both proxies.
2. **Call.** The agent sends its HTTP request. Its local Envoy forwards it to the destination Envoy, which passes it to the RAG Service. The response travels back along the same path.
3. **Check access.** Mutual TLS (mTLS) authenticates the workloads and encrypts traffic between the proxies. The RAG application still checks which documents the requesting user may access. [Istio mTLS](https://istio.io/latest/docs/concepts/security/#mutual-tls-authentication) · [TLS vs. mTLS](Distributed-Systems-Building-Blocks.md#tls-vs-mtls-who-authenticates-whom)

#### How to Choose a Mesh or Proxy

Start with the communication requirement. Use this map to choose what to evaluate first and what evidence would justify adopting it.

| Requirement | Evaluate first | Why it fits | What to verify |
| --- | --- | --- | --- |
| Existing controls meet discovery, routing, and security needs | Kubernetes Services and existing application or gateway controls | Keeps the deployment simpler | Confirm that the controls cover the required internal calls. |
| One boundary needs a programmable reverse proxy or load balancer | Standalone Envoy | Adds traffic processing at that boundary | Test routing, TLS, and failure behavior. |
| Kubernetes workloads need mTLS and per-service traffic metrics | Linkerd | Provides both through its mesh proxies | Test workload coverage, certificate rotation, and resource use. |
| Kubernetes workloads need advanced HTTP routing, such as a weighted canary | Istio | Supports traffic splitting and a choice of data-plane modes | Test the traffic split and rollback. In ambient mode, verify that the waypoint handles the relevant calls. |
| Services on Kubernetes and VMs need shared discovery and optional mesh policy | Consul | Supports discovery and mesh across those environments | Test discovery and connectivity across both runtimes. If the mesh is enabled, also test workload identity and policy enforcement. |

These are starting candidates with overlapping capabilities. A mesh adds proxies and policies to operate. Weigh that cost against the need for consistent workload identity, routing, or telemetry across services. [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/) · [Linkerd automatic mTLS](https://linkerd.io/docs/features/automatic-mtls/) · [Istio traffic management](https://istio.io/latest/docs/concepts/traffic-management/) · [Consul overview](https://developer.hashicorp.com/consul/docs/intro)

**Worked choice.** The AI Agent → RAG call needs workload mTLS and a canary that sends about 5% of HTTP requests to the new RAG version. Evaluate Istio because it can provide both on that path. In a trial, measure the request share under representative traffic, verify the expected workload identities, compare p95 latency with the baseline, and test routing all requests back to the stable version. [Istio traffic shifting](https://istio.io/latest/docs/tasks/traffic-management/traffic-shifting/)

If you shortlist Consul, include the certificate authority and its renewal ownership in the design. [Consul certificate example](Distributed-Systems-Building-Blocks.md#example-order-service-calls-payment-service)

> **Kubernetes runs the pods. Kafka carries asynchronous messages. The mesh applies network policy to service traffic. The proxy handles the traffic it receives.**

See [Kafka on Kubernetes](Distributed-Messaging-and-Event-Driven-Architecture.md#kafka-on-kubernetes-one-order-three-messaging-concepts) for the asynchronous path.

#### How to Validate a Mesh Choice

Use the same **AI Agent → RAG Service** call for a small trial. Agree on acceptable latency, errors, resource use, and recovery before expanding the rollout.

**Measure the cost on the request path.** Compare with your current setup at normal and peak traffic. Record **p95 and p99 latency, error rate, CPU, and memory**. When comparing meshes, keep request rates, payloads, protocols, and enabled security and telemetry comparable. Check control-plane CPU and memory separately during deployments and policy updates. [Istio performance and scalability](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)

**Use mesh telemetry to find the affected call.** Track request rate, success or error rate, and latency. With Istio, Prometheus can collect metrics and Kiali can show service dependencies and traffic health. Linkerd Viz offers a dashboard for these traffic signals. If Agent → RAG latency rises, use application spans to see how much time was spent retrieving documents, querying a database, or calling a model. The application or its instrumentation propagates trace context so the spans can be joined. [Istio observability](https://istio.io/latest/docs/concepts/observability/) · [Kiali](https://istio.io/latest/docs/ops/integrations/kiali/) · [Linkerd Viz](https://linkerd.io/docs/features/dashboard/) · [Distributed tracing](#distributed-tracing)

**Rehearse day-to-day operations.**

- **Upgrade and roll back.** The application canary routes some requests to a new RAG version. An Istio sidecar mesh upgrade canary runs a new control-plane revision alongside the current one, then moves selected workloads to the new revision first. Check traffic and policy before expanding, and practice returning those workloads to the original revision. Linkerd's `linkerd check --pre` checks cluster readiness before installation. [Istio canary upgrades](https://istio.io/latest/docs/setup/upgrade/canary/) · [Linkerd preflight checks](https://linkerd.io/docs/tasks/install/)
- **Renew certificates.** Test that the same workloads can still connect after certificate renewal and that policy still rejects an unauthorized workload. Linkerd automatically renews workload certificates. The issuer certificate and trust anchor have their own renewal procedures. [Linkerd automatic mTLS](https://linkerd.io/docs/features/automatic-mtls/) · [Linkerd credential rotation](https://linkerd.io/docs/tasks/manually-rotating-control-plane-tls-credentials/)
- **Assign a failure owner.** Decide who investigates failed calls, stale proxy configuration, and certificate problems. Rehearse a control-plane failure and check whether existing calls and new policy updates behave as expected. For Consul, include server quorum in that exercise. [Consul quorum and recovery considerations](Distributed-Systems-Building-Blocks.md#responsibilities-and-practical-limits)

### Synchronous and Asynchronous Communication

**Synchronous** calls wait for a result. Read a profile or the evidence album through HTTP or gRPC when the page needs it now. Each dependency adds latency and can exhaust the caller’s deadline. **Asynchronous** messaging lets the caller hand off work and continue. Accept an uploaded photo, publish an event, and let workers resize it later. Ordering, duplicate handling, backlog, and expected completion time become part of the design.

| Messaging role | Technologies to recognize | Design question |
| --- | --- | --- |
| **Distribute work** | [RabbitMQ](https://www.rabbitmq.com/docs/queues), [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html), [Apache ActiveMQ](https://activemq.apache.org/components/) | When is work acknowledged, and how do retries behave? |
| **Retain a replayable stream** | [Apache Kafka](https://kafka.apache.org/43/getting-started/introduction/), [Apache Pulsar](https://pulsar.apache.org/docs/next/concepts-overview/), [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/) | How are records partitioned, retained, and replayed? |
| **Fan out to independently managed subscribers** | [Google Cloud Pub/Sub](https://docs.cloud.google.com/pubsub/docs/overview), plus platforms that support independent groups or subscriptions | Which subscribers need their own progress and delivery policy? |

Use **timeouts** to bound waiting, **retry budgets** with backoff and jitter to avoid overloading a dependency, **circuit breakers** to pause repeated failing calls, and **backpressure** to slow or reject work when queues fill. Retry writes only under a defined idempotency contract. Plan a fallback where the business operation can tolerate incomplete data.

- **Saga.** A trip-booking workflow performs local flight, hotel, and car transactions. If a later step fails, earlier bookings can require explicit compensating actions. Compensation can fail and needs tracking and retry. Orchestration and choreography are options. [AWS Saga pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga.html)
- **Transactional outbox.** Write the refund-review record and its outbox entry in one local transaction. A relay publishes the pending event and records confirmation. If it publishes again after an interruption, the destination consumer handles the duplicate. [Refund-review outbox](Distributed-Messaging-and-Event-Driven-Architecture.md#worked-design-refund-review-for-order-481)
- **Event sourcing.** Use retained domain events as the authoritative history for reconstructing state. A subscription or analytics event stream can also be used with a database that holds current state. [Event sourcing and CQRS](Distributed-Messaging-and-Event-Driven-Architecture.md#cqrs-and-event-sourcing)

> **Waiting for a reply is a user-experience decision. Durability, retries, and safe repeat processing are system-design decisions.**

#### Choose an Interaction Style

Ask when the caller needs the result, how many services should act, and whether the caller expects a business reply. A business reply reports the result of the work. An acknowledgment can simply confirm that the work was accepted.

| Caller need | Services involved | Interaction | Example |
| --- | --- | --- | --- |
| Continue after receiving the result or an error | One service answers | **Immediate request–reply** | Support reads the evidence album before completing the page response. |
| Continue now and check the result later | One service handles the work | **Deferred request–reply** | The store accepts a refund-review request and gives the shopper a status link. |
| Hand off a task without expecting a business reply | One logical consumer handles each task | **One-way command** | A worker generates a thumbnail and acknowledges processing to the broker. |
| Inform independent services about a change | Multiple subscribers may act | **Publish/subscribe** | Notification and Reporting react to `RefundReviewOpened`. |
| Combine replies from multiple services | Multiple responders send results | **Scatter–gather** | Ask several carriers for quotes and compare the replies received before a deadline. Define how to handle missing replies. |

A nonblocking gRPC client can do other work while the RPC is in flight and still need its result to finish the workflow. An HTTP endpoint can return `202 Accepted` while a worker finishes the business operation later. A caller that sends through a broker and waits for a reply still depends on that reply. Use the interaction requirement to guide the [API style choice](#how-to-choose-an-api-style). [Asynchronous request–reply](https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply) · [Scatter–gather](https://www.enterpriseintegrationpatterns.com/patterns/messaging/BroadcastAggregate.html)

## Rate Limiting and Throttling

**Rate limiting** gives a caller a budget for requests or units of work. **Throttling** is how a system slows or restricts traffic under a policy. An implementation can reject early, queue within a bounded budget, or apply backpressure. This protects capacity, controls cost, and keeps one caller from crowding out others.

Use the same arrivals to compare the algorithms. At **12:00:09.9** two requests arrive together. At **12:00:10.1** two more arrive. Each algorithm starts with its full available budget before the first pair, and no other traffic arrives.

| Algorithm | What it remembers | What happens in this example | Cost and fit |
| --- | --- | --- | --- |
| [**Fixed-window counter**](#fixed-window-counter-worked-example) | Count in the current aligned ten-second window | All four pass with a limit of two per window. The counter resets at 12:00:10. | Simple and small state. Bursts can cross the window boundary. |
| [**Sliding-window log**](#sliding-window-log-worked-example) | Request timestamps in the preceding ten seconds | The first two pass. The next two are rejected because the first pair is still in the window. | Precise rolling limit with storage and cleanup for timestamps |
| [**Sliding-window counter**](#sliding-window-counter-worked-example) | Counts in the current and previous ten-second windows | The first two pass. For either later request, 99% of the previous count plus the new request is 2.98, above the limit of two. Both are rejected. | Estimates a rolling count with two counters. Accuracy depends on when earlier requests arrived. |
| [**Leaky bucket**](#leaky-bucket-worked-example) | A bounded queue that drains at a steady rate in this design | Two requests fill the queue at 12:00:09.9. The first departure is at 12:00:10.9, so the second pair is rejected. | Smooths bursts and trades queue delay for a steady output rate. |
| [**Token bucket**](#token-bucket-worked-example) | Up to two tokens refilled at 0.2 tokens per second here | The first pair uses both tokens. After 0.2 seconds, only 0.04 token has accrued, so neither later request can spend a whole token. | Allows a burst up to the saved balance and a lower sustained rate. |

```mermaid
flowchart TD
    A["Request arrives"] --> B["Refill up to the token capacity"]
    B --> C{"Enough tokens?"}
    C -->|Yes| D["Spend token and admit"]
    C -->|No| E["Reject with 429"]
```

Define the key, time window, units, burst allowance, and behavior on failure. A budget can apply to a user, tenant, application, API key, route, or costly operation. Per-instance state is simple but a caller sent to several replicas can use several budgets. A shared limiter can enforce a common budget, with a dependency and a latency budget of its own. **Redis** counters or **Lua** can make decisions and state changes atomic on the relevant server. For example, a limiter may use separate sustained and burst limits for paid traffic, or separate bounded queues for different priorities. [Redis scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/) · [Envoy rate limiting](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/local_rate_limiting) · [NGINX rate limiting](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) · [Istio rate limiting](https://istio.io/latest/docs/tasks/policy-enforcement/rate-limit/)

When rejecting because a client has exhausted its allowance, use **`429 Too Many Requests`**, and send `Retry-After` when an appropriate delay is known. If the API exposes quota headers, document what they count, which callers and operations they cover, and how clients should interpret any reset information. Clients should back off, add jitter, and retry unsafe writes only under the API’s idempotency contract. Track rates, rejections, queue delay, and affected routes. Decide how admission behaves when the limiter is unavailable and choose stricter behavior for operations that must preserve a quota or security boundary.

GitHub documents a primary REST API limit of **60 requests per hour** for unauthenticated traffic per originating IP and **5,000 per hour** for many authenticated requests. Exceptions and secondary limits apply. Its response includes headers such as `X-RateLimit-Remaining`. AWS API Gateway can return `429` when it throttles REST requests. [GitHub REST API rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) · [AWS API Gateway throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html) · [HTTP 429](https://www.rfc-editor.org/rfc/rfc6585.html#section-4)

### Leaky Bucket Worked Example

The tap represents incoming requests. The bucket is a **first-in, first-out (FIFO) queue with five waiting slots**. The drain forwards up to **two requests per second** while the queue has work, oldest first. When all five slots are occupied, an additional arrival is rejected.

![Leaky bucket with five waiting slots. Four requests arrive in the first second. At the start of the second second, two requests are still waiting and four more arrive. Three fit and one is rejected. The queue reaches five and drains to three, one, and then zero as requests are forwarded at up to two per second.](assets/leaky-bucket-rate-limiting.svg)

For this walkthrough, the queue starts empty. Each second's arrivals are handled before that second's forwarding slots are used.

| Second | Already waiting | New arrivals | Admitted | Rejected | Forwarded | Still waiting |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 0 | 4 | 4 | 0 | 2 | 2 |
| 2 | 2 | 4 | 3 | 1 | 2 | 3 |
| 3 | 3 | 0 | 0 | 0 | 2 | 1 |
| 4 | 1 | 0 | 0 | 0 | 1 | 0 |

In second 2, the two waiting requests leave room for only three of the four new arrivals. One request is rejected. By the end, **seven of the eight arrivals have been forwarded**.

During a flash sale, a queue like this can smooth bursts sent to a backend that can tolerate a short wait. The forwarding rate controls when work reaches the backend. The backend determines how long each request takes to complete. [NGINX leaky-bucket rate limiting](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)

> **A leaky bucket smooths the forwarding rate. Requests may wait in the queue, and new arrivals are rejected when it fills.**

### Token Bucket Worked Example

A **token** is permission to admit a request. Each request spends one token and can go through immediately if a token is available. In this API example, a request that finds an empty bucket receives `429 Too Many Requests`.

The bucket starts empty and holds up to **five tokens**. At the start of each second, before requests arrive, the limiter adds up to **three tokens**. The balance stops at five, so only two of the three refill tokens fit in second 4.

![Four token-bucket snapshots. The balances after refill are 3, 4, 3, and 5. After requests, the balances are 1, 0, 3, and 5. One request is rejected in second 2. In second 4, only two of the three refill tokens fit.](assets/token-bucket-rate-limiting.svg)

| Second | Starting tokens | Tokens added | Available | Requests | Admitted | Rejected | Tokens left |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 0 | 3 | 3 | 2 | 2 | 0 | 1 |
| 2 | 1 | 3 | 4 | 5 | 4 | 1 | 0 |
| 3 | 0 | 3 | 3 | 0 | 0 | 0 | 3 |
| 4 | 3 | 2 | 5 | 0 | 0 | 0 | 5 |

The token saved from second 1 lets the limiter admit **four requests in second 2**. Across the four seconds, it admits **six of seven requests** and ends with a full bucket.

> **Capacity controls the burst. Refill rate controls sustained admission.** A full five-token bucket can admit five requests together, so downstream traffic can still be bursty.

This fits a public API that allows short bursts per client. Each independently limited client needs its own balance and refill state. Size the bucket for the bursts the backend can absorb and set the refill rate for the load it can sustain. Amazon API Gateway and the Amazon EC2 API document token-bucket throttling. API Gateway treats its rate and burst settings as best-effort targets. [Amazon API Gateway throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html) · [Amazon EC2 API throttling](https://docs.aws.amazon.com/ec2/latest/devguide/ec2-api-throttling.html)

### Fixed-Window Counter Worked Example

> **Each clock window starts with a fresh quota. Once it runs out, the limiter rejects additional requests in that window.**

Each client gets a quota of **five requests per clock-aligned minute**. The example follows one client. The first window starts at `00:00` and ends just before `01:00`, when a new counter starts at zero. Each admitted request adds one to the current counter. Excess requests receive `429 Too Many Requests` immediately and leave the count unchanged. [Redis fixed-window rate limiting](https://www.redis.io/learn/develop/java/spring/rate-limiting/fixed-window)

![Three one-minute windows with a limit of five requests each. Two requests are rejected at 00:40 after the first minute reaches five. The next two windows each admit four. Eight requests are admitted between 01:40 and 02:10 across the 02:00 reset.](assets/fixed-window-counter-rate-limiting.svg)

| Arrival time | Requests | Admitted | Rejected | Counter after |
| --- | ---: | ---: | ---: | ---: |
| `00:10` | 2 | 2 | 0 | 2 |
| `00:30` | 3 | 3 | 0 | 5 |
| `00:40` | 2 | 0 | 2 | 5 |
| `01:40` | 1 | 1 | 0 | 1 |
| `01:50` | 3 | 3 | 0 | 4 |
| `02:10` | 4 | 4 | 0 | 4 |

The limiter admits **13 of 15 requests**. From `01:40` to `02:10`, it admits **eight in 30 seconds**: four before the reset and four after it. A request arriving exactly at `02:00` uses the new quota. With a limit of five, a burst of five just before the reset and another five just after can both pass. The quota applies to each clock minute, so a rolling 60-second interval that crosses a reset can contain more than five admitted requests.

The **fixed-window counter** resets at clock boundaries. The [**token bucket**](#token-bucket-worked-example) refills over time and carries unused tokens forward up to its capacity.

### Sliding-Window Log Worked Example

> **On each arrival, look back ten seconds. Admit the request if fewer than three requests are still counted. Each admitted request frees its own slot ten seconds later.**

Follow one client with a limit of **three admissions per rolling ten seconds**. At time `t`, first remove timestamps at or before `t - 10`. If fewer than three entries remain, admit the request and record its timestamp. Otherwise, return `429 Too Many Requests` and leave the rejected attempt out of the log. [Redis sliding-window log](https://redis.io/tutorials/howtos/ratelimiting/)

![Seven requests arrive at 1, 3, 8, 9, 12, 14, and 15 seconds. The limiter rejects 9 and 15. Three aligned bands show the ten-second windows ending at 12, 14, and 15 and their resulting logs.](assets/sliding-window-log-rate-limiting.svg)

| Arrival | Expired entries removed | Decision | Log after the decision |
| ---: | --- | --- | --- |
| 1 s | None | Admit | `1` |
| 3 s | None | Admit | `1, 3` |
| 8 s | None | Admit | `1, 3, 8` |
| 9 s | None | Reject | `1, 3, 8` |
| 12 s | `1` | Admit | `3, 8, 12` |
| 14 s | `3` | Admit | `8, 12, 14` |
| 15 s | None | Reject | `8, 12, 14` |

The limiter admits **five of seven requests**. At `12 s`, the request at `1 s` has expired, so one slot is free. The request at `9 s` was rejected and uses no slot. By `15 s`, all three entries from `8 s`, `12 s`, and `14 s` are still inside the window.

In the [fixed-window example](#fixed-window-counter-worked-example), the whole quota resets at a clock boundary. With a sliding log, each admission expires on its own schedule. Three requests can still pass together when the log is empty. Each active client needs up to one entry per allowed request, and the limiter checks for expired entries on each arrival. Requests that share a timestamp still take one slot each. If several replicas enforce the same quota, make pruning, counting, and recording one atomic operation for that quota.

### Sliding-Window Counter Worked Example

> **Keep two counts. Count every admission in the current window, and use the overlapping share of the previous window to estimate how many earlier admissions still count.**

Each client has a current counter and a previous counter. When a new window starts, the window that just ended becomes the previous one and the current counter starts at zero. Let `x` be the fraction of the current window that has elapsed. The estimated count before the new request is `(1 - x) × previous count + current count`. Admit if the estimate **plus one** is at most the limit, then increment the current counter. The calculation assumes the previous window's admissions were spread evenly through it. [Cloudflare's sliding-window counter explanation](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/#sliding-windows-to-the-rescue)

Follow one client with a limit of **three requests per five seconds**. In this example, a request exactly on a boundary belongs to the window ending there. The first window, `(0, 5]`, admits requests at `3`, `4`, and `5 s`. The next window, `(5, 10]`, starts with a previous count of three and a current count of zero.

In `1 - x`, the `1` represents **100%**. Subtract the fraction of the current window that has elapsed to find how much of the previous window still falls within the last five seconds.

- At **6 s**, 1 of 5 seconds has elapsed since `5 s`. That is `x = 1/5 = 0.2` (20%), so `1 - 0.2 = 0.8` (**80% overlap**).
- At **7 s**, 2 of 5 seconds have elapsed since `5 s`. That is `x = 2/5 = 0.4` (40%), so `1 - 0.4 = 0.6` (**60% overlap**).

![Timeline with six stacked five-second bands for arrivals from 6 through 11 seconds. The previous-window share falls from 80 percent to zero at 10 seconds, then rises to 80 percent of the newly previous window at 11 seconds. The request at 10 seconds is admitted at the limit and the request at 11 seconds is rejected after the counters roll over.](assets/sliding-window-counter-rate-limiting.svg)

| Arrival | Previous window overlap | Previous count | Current count before | Estimate with new request | Decision | Current count after |
| ---: | ---: | ---: | ---: | --- | --- | ---: |
| 6 s | 80% | 3 | 0 | `0.8 × 3 + 0 + 1 = 3.4` | Reject | 0 |
| 7 s | 60% | 3 | 0 | `0.6 × 3 + 0 + 1 = 2.8` | Admit | 1 |
| 8 s | 40% | 3 | 1 | `0.4 × 3 + 1 + 1 = 3.2` | Reject | 1 |
| 9 s | 20% | 3 | 1 | `0.2 × 3 + 1 + 1 = 2.6` | Admit | 2 |
| 10 s | 0% | 3 | 2 | `0 × 3 + 2 + 1 = 3.0` | Admit | 3 |
| 11 s | 80% | 3 | 0 | `0.8 × 3 + 0 + 1 = 3.4` | Reject | 0 |

At `10 s`, no part of the previous window overlaps. The request is admitted exactly at the limit and brings the second window's count to three. After `10 s`, that count becomes the previous count, and the third window starts with a current count of zero. At `11 s`, 80% of the previous window still overlaps, so the new request is rejected even though the current count is zero.

> <u>Important</u>: At `7 s`, the estimate including the new request is **2.8**, while the actual interval `(2, 7]` contains **four admissions** at `3`, `4`, `5`, and `7 s`. The [sliding-window log](#sliding-window-log-worked-example) would count the three earlier admissions still in that interval and reject the fourth. Keeping two counters reduces per-client state, but clustering can make the estimate too high or too low.

### Choose a Rate Limiting Algorithm

| Requirement | Algorithm to evaluate | Typical use case | Pros | Cons |
| --- | --- | --- | --- | --- |
| Send work downstream at a steady pace | [Leaky bucket](#leaky-bucket-worked-example) | Smooth bursts sent to a flash-sale backend that can tolerate a short wait. | Paces forwarding and bounds how many requests can wait. | Adds queue delay and rejects new arrivals when the queue fills. |
| Allow short bursts within a sustained request budget | [Token bucket](#token-bucket-worked-example) | Give each public API client a sustained rate and a burst allowance. | Saves unused admission capacity up to a cap. Requests with tokens can go through immediately. | Bursts still reach the backend. Each independently limited client needs refill state. |
| Reset a quota at fixed clock boundaries | [Fixed-window counter](#fixed-window-counter-worked-example) | A public API with a documented quota per clock minute. | Simple counting and little state per client. | Bursts can cross a reset and exceed the quota over a rolling interval. |
| Enforce an exact quota over the preceding time window | [Sliding-window log](#sliding-window-log-worked-example) | A public API that allows at most three report exports per client in any rolling ten seconds. | Counts admissions exactly and avoids bursts caused by fixed-window resets. | Stores one timestamp per admission in the window and checks for expired entries on each arrival. |
| Approximate a rolling quota with less state than a timestamp log | [Sliding-window counter](#sliding-window-counter-worked-example) | A public API with a per-client quota that can tolerate estimation error. | Keeps two counters per client and reduces bursts around fixed resets. | Clustered requests can make the estimate overcount or undercount actual admissions. |

## Security Across the Request Path

> **Authenticate the caller, authorize the action on the resource, limit what the action can reach, and record the result.**

### Security Foundations and OWASP

The **CIA triad** gives a simple starting point. **Confidentiality** keeps album evidence private. **Integrity** preserves the evidence and ensures changes are legitimate. **Availability** keeps the service usable within its objectives. A **threat model** identifies what needs protection, where trust changes, how controls can fail, and how the team will check the design.

Use **defense in depth** across the gateway, service, database, and network. Default to denial when an access rule is absent. Give each user, service, and build job only the permissions it needs. Review the design before launch, maintain configurations and dependencies, and rehearse response and recovery. <ins>Check permissions at the resource boundary.</ins> A broadly valid token can still belong to someone who cannot see order #481.

The [OWASP Top 10:2025](https://top10.owasp.org/2025/) describes broad web application risks. The table maps it to the [2021 edition](https://top10.owasp.org/2021/) for reading older material. The [OWASP API Security Top 10:2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) gives a separate API-specific view. The [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) turns many controls into checkable requirements.

| Risk in OWASP Top 10:2025 | How it connects to the 2021 categories | Design response |
| --- | --- | --- |
| **A01 Broken Access Control** | A01 broken access control and the earlier standalone A10 SSRF category | Check object and function permissions server-side. Constrain outbound requests. |
| **A02 Security Misconfiguration** | A05 security misconfiguration | Disable unused interfaces, remove default credentials where applicable, restrict errors and administrative access, and review configuration changes. |
| **A03 Software Supply Chain Failures** | Expands A06 vulnerable and outdated components | Keep an **SBOM**, review dependencies and build inputs, scan for known vulnerabilities, and patch supported releases. |
| **A04 Cryptographic Failures** | A02 cryptographic failures, called sensitive data exposure in older editions | Use maintained cryptographic libraries, protect and rotate keys, and apply suitable transport and storage protection. |
| **A05 Injection** | A03 injection | Keep data separate from SQL, commands, and browser code. Bind values and encode output for its context. |
| **A06 Insecure Design** | A04 insecure design | Threat-model policies such as transfer limits, design safe defaults, and test the intended invariant early. |
| **A07 Authentication Failures** | A07 identification and authentication failures | Use MFA where needed, protect recovery and sessions, and expire or revoke credentials appropriately. |
| **A08 Software or Data Integrity Failures** | A08 software and data integrity failures | Verify signatures and artifacts and restrict production deployment permissions. |
| **A09 Security Logging and Alerting Failures** | A09 security logging and monitoring failures | Emit useful security events, test actionable alerts, and rehearse the response. |
| **A10 Mishandling of Exceptional Conditions** | Its own category in the 2025 edition | Handle timeouts, malformed input, resource exhaustion, and unexpected states deliberately. Fail safely at trust boundaries. |

OWASP also covers SSRF as API7:2023. **Snyk** and **OWASP Dependency-Check** illustrate dependency visibility and vulnerability matching. A **software bill of materials (SBOM)** records which components make up an application or artifact. The **Apache Log4j/Log4Shell** incident illustrates why inventory, patching, and monitoring matter even for a widely reused logging library. Compare scanner results with the inventory and track fixes for affected applications. [OWASP API SSRF](https://owasp.org/API-Security/editions/2023/en/0xa7-server-side-request-forgery/) · [Snyk Open Source](https://docs.snyk.io/developer-tools/snyk-cli/scan-and-maintain-projects-using-the-cli/snyk-cli-for-open-source) · [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) · [Apache Log4j security advisories](https://logging.apache.org/log4j/2.x/security.html)

### Authentication and Authorization

![Authentication confirms the caller’s identity. Authorization checks whether that identity may access the evidence for order 481. Missing or invalid credentials produce 401 and insufficient permission produces 403 in the example.](assets/api-authentication-authorization.svg)

| Concept | What it does | Example |
| --- | --- | --- |
| **Password and MFA** | Check a secret and, for MFA, evidence from another factor. An OTP is a one-time passcode. Its factor depends on how it is obtained. | A support agent signs in using a password and a supported second factor. |
| **Biometrics** | Verify a physical characteristic. A biometric can unlock a device-held authenticator. | A fingerprint or face unlocks an authenticator on the agent’s device. |
| **API key** | Identifies or authenticates a calling application when the service defines it that way. Some gateways use it only to measure usage. | Apply a quota to an integration. Store the key securely and send it over TLS. |
| **OAuth 2.0** | Delegates limited access to a client using access tokens | Let an integration read approved documents under configured scopes. |
| **OpenID Connect (OIDC)** | Adds authentication to OAuth 2.0 | A relying app gets an ID token for sign-in, such as an OIDC sign-in integration. |
| **Single sign-on (SSO) and SAML** | SSO allows a sign-in session to be reused across apps. SAML is an XML-based federation standard that can support it. | An identity provider sends an authentication assertion to an enterprise app. |
| **JWT, JWS, and JWE** | A JSON Web Token carries claims. JSON Web Signature protects integrity with a signature or message authentication code (MAC). JSON Web Encryption protects confidentiality. A MAC uses a shared secret. | Validate the integrity and claims of an access token according to the issuer’s contract. |

An access token can be opaque or a JWT. Use maintained validation libraries, verify the issuer, audience, expiry and the expected algorithm and trusted keys, and check relevant scopes. Use refresh and revocation behavior appropriate to the flow. Browser sessions need a lifecycle as well as appropriate `Secure`, `HttpOnly`, and `SameSite` cookie settings. An ID token identifies a sign-in to its intended client. The resource API expects an access token intended for that API. Match the OAuth flow to the client. Authorization Code with PKCE is a common choice for interactive clients, client credentials can suit workloads, and device authorization can suit constrained devices. [OAuth security guidance](https://www.rfc-editor.org/rfc/rfc9700.html) · [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html) · [JWT BCP](https://www.rfc-editor.org/rfc/rfc8725.html) · [JWS](https://www.rfc-editor.org/rfc/rfc7515.html) · [JWE](https://www.rfc-editor.org/rfc/rfc7516.html) · [OASIS SAML](https://www.oasis-open.org/standard/saml/) · [NIST authentication guidance](https://pages.nist.gov/800-63-4/sp800-63b.html)

| Authorization model | Question it answers | Order #481 example |
| --- | --- | --- |
| **Role-based access control (RBAC)** | Which actions does this role allow? | A Support Reviewer can read review evidence. |
| **Attribute-based access control (ABAC)** | Do the subject, resource, and environmental attributes meet policy? | The reviewer can read albums for orders assigned to their region. |
| **OAuth scopes** | What has this client been granted? | An `album:read` scope limits the client. Support also checks the agent’s access to the order. |
| **Access control list (ACL)** | Which principals have which rights on this resource? | The case album grants read access to its assigned review group. |

**From sign-in to API access.** Sarah signs in through Keycloak, which can use LDAP to look up her directory account and group memberships. When she opens another integrated app, she can reuse her sign-in session through SSO if policy allows it. When she requests the evidence for order #481, the Support API checks whether her role permits reading evidence and whether she has access to that order. [LDAP and directory records](Identity-and-Access-Management.md#what-a-directory-contains) · [SSO and federation](Identity-and-Access-Management.md#sso-and-federation) · [Mapping directory groups to application roles](Identity-and-Access-Management.md#enforcing-access-to-real-resources)

A gateway can return `401` for an invalid credential. Support still checks the particular order and can return `403` even for a valid identity. For a bank, a customer can read an account they own, a teller can process permitted requests, and a security administrator can manage policies. This is **separation of duties**. Review access regularly, revoke unneeded privileges, and audit the decision. See the existing [IAM walkthrough](Identity-and-Access-Management.md#authorization-in-practice) for user lifecycle, access enforcement, OAuth delegation, and workload identities.

#### Choose Access Controls by Requirement

**Authentication (AuthN)** verifies the caller's identity. **Authorization (AuthZ)** decides what that caller may do. A single request can require several of these controls.

| Requirement | Control to evaluate |
| --- | --- |
| Employees sign in across company apps | **AuthN:** Use OIDC or SAML through the identity provider for single sign-on (SSO), with MFA as required. |
| Verify which service is calling an internal API | **AuthN:** Use workload identity with mutual TLS (mTLS). |
| Give employees with the same job the same basic permissions | **AuthZ:** Use RBAC to assign permissions through a role. |
| Decide access based on the order's region or the caller's device | **AuthZ:** Use ABAC to evaluate those attributes against a rule. |
| Share one case with specific people or groups | **AuthZ:** Use an ACL to record the grants for that case. |
| Limit an integration to reading albums | **AuthZ:** Require an OAuth scope such as `album:read` and check access to the specific order. |

**Sarah's evidence request.** SSO lets Sarah reuse her Keycloak sign-in session. RBAC gives the Support Reviewer role permission to read evidence. ABAC checks whether the order is in Sarah's assigned region. The API requires both authorization checks to pass. [SSO and federation](Identity-and-Access-Management.md#sso-and-federation) · [IAM authorization examples](Identity-and-Access-Management.md#rbac-abac-and-acls-compared) · [TLS and mTLS](Distributed-Systems-Building-Blocks.md#tls-vs-mtls-who-authenticates-whom)

#### Implementing the Access Controls

> **Architect's handoff for order #481.** Employees sign in through the company identity provider and complete MFA when policy requires it. Support and Evidence authenticate each other using workload certificates over mTLS. Evidence accepts this call from the authorized Support workload. The Support API lets a support reviewer read evidence for orders in their assigned region. Restricted cases also require an explicit read grant for the user or one of their groups. A delegated integration needs the `album:read` scope and permission to access the specific order.

**Acceptance checks.** Confirm that a new sign-in prompts for MFA when required and that an authorized, same-region reviewer can read an ordinary case. Verify that a wrong region, missing reviewer role, missing restricted-case grant, or missing integration scope blocks the relevant request. Check that Evidence rejects the call from an unauthorized workload.

| Platform requirement | Choices | What the platform team configures |
| --- | --- | --- |
| **Employee SSO with MFA** | Keycloak, Microsoft Entra ID, or Okta as the identity provider | Register each app and configure MFA at the identity provider. Use OIDC for this example. Use SAML for an integrated app that requires it. [OIDC login walkthrough](Identity-and-Access-Management.md#oidc-login-walkthrough) · [Keycloak](https://www.keycloak.org/docs/latest/server_admin/index.html) · [Microsoft Entra SSO](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/understand-microsoft-sso-model) · [Okta sign-in policies](https://developer.okta.com/docs/guides/configure-signon-policy/main/) |
| **Service identity with mTLS** | Istio with Envoy sidecars, Consul with Envoy, or Linkerd with Linkerd2-proxy | Enroll the workloads, configure trust and certificate renewal, and verify that mTLS applies to the Support → Evidence path. Set a service authorization policy that permits the expected Support identity. [Istio sidecar walkthrough](#worked-example-istio-sidecars-in-kubernetes) · [Istio security](https://istio.io/latest/docs/concepts/security/) · [Consul mesh walkthrough](Distributed-Systems-Building-Blocks.md#consul-service-discovery-and-service-mesh) · [Linkerd mTLS](https://linkerd.io/docs/features/automatic-mtls/) |

The application team integrates sign-in and enforces access at the evidence operation. For case-specific grants, an application can use a shared relational design such as a PostgreSQL table of cases, users or groups, and permissions.

| Application control | Example technology | Java with Spring Security | C# with ASP.NET Core | Python with FastAPI |
| --- | --- | --- | --- | --- |
| **OIDC sign-in** | OIDC client library | Use Spring Security OAuth2 Login. | Configure `AddOpenIdConnect` for the web app. | Use Authlib's Starlette integration to handle the OIDC callback and establish the app session. |
| **RBAC** · What does the role allow? | Application security framework, such as Spring Security | Map the trusted reviewer role to `ROLE_SUPPORT_REVIEWER` and require `hasRole('SUPPORT_REVIEWER')`. | Check `IsInRole("SUPPORT_REVIEWER")` in the authorization policy. | Check the caller's verified roles in `require_evidence_access`. |
| **ABAC** · Do the regions match? | Application policy code | Compare the reviewer's assigned region with the order's region in the service. | Compare the regions in the resource-based `ReadEvidence` policy. | Compare the regions in `require_evidence_access`. |
| **ACL** · Who has a read grant? | PostgreSQL + application code | Query the case's read grants from an application repository. | Query case grants from the resource authorization handler. | Query case grants in the access dependency. |
| **OAuth scope** | OAuth resource server library | Validate the access token as a resource server and require `hasAuthority('SCOPE_album:read')`. | Use `AddJwtBearer` for JWT access tokens and check for `album:read` among the token's scopes. | Use `Security(require_integration, scopes=["album:read"])` with a dependency that validates the token and checks the requested scopes. |

For JWT access tokens, configure validation for the trusted issuer, expected audience, signature, and validity times. Apply the integration's order-access rule after the scope check. [Spring OIDC login](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/index.html) · [Spring JWT validation](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html) · [ASP.NET Core OIDC](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-oidc-web-authentication) · [ASP.NET Core JWT authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication) · [Authlib](https://docs.authlib.org/en/stable/oauth2/client/web/index.html) · [FastAPI scopes](https://fastapi.tiangolo.com/advanced/security/oauth2-scopes/)

**One evidence-read rule in three languages.** These fragments show the employee role and region checks for an ordinary case. The API has authenticated the caller and resolved the order from the requested album ID. Load role and region information from validated claims or trusted application records. Run the checks before reading the evidence.

**Java with Spring Security.** Enable method security and call this public service method from another bean through Spring's proxy. Resolve `reviewer` from the authenticated caller. [Spring method security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)

```java
@PreAuthorize("hasRole('SUPPORT_REVIEWER')")
public void requireEvidenceRead(Reviewer reviewer, Order order) {
    String region = reviewer.assignedRegion();
    if (region == null || region.isBlank() || !region.equals(order.region())) {
        throw new AccessDeniedException("Evidence access denied");
    }
}
```

**C# with ASP.NET Core.** Register a policy that receives the loaded order as its resource. This example uses an `assigned_region` claim from the validated identity. [ASP.NET Core resource-based authorization](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/resource-based)

```csharp
options.AddPolicy("ReadEvidence", policy => policy
    .RequireAuthenticatedUser()
    .RequireAssertion(context =>
        context.User.IsInRole("SUPPORT_REVIEWER") &&
        context.Resource is Order order &&
        context.User.FindFirst("assigned_region")?.Value is string region &&
        !string.IsNullOrWhiteSpace(region) &&
        string.Equals(region, order.Region, StringComparison.Ordinal)));

// In the authenticated endpoint, after loading the order.
var decision = await authorizationService.AuthorizeAsync(User, order, "ReadEvidence");
if (!decision.Succeeded)
{
    return Forbid();
}
```

**Python with FastAPI.** Declare the access check as a dependency. The route can use an `order: Annotated[Order, Depends(require_evidence_access)]` parameter to receive the authorized order. [FastAPI dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/)

```python
def require_evidence_access(
    reviewer: Annotated[Reviewer, Depends(get_verified_reviewer)],
    order: Annotated[Order, Depends(load_order_for_album)],
) -> Order:
    region = reviewer.assigned_region
    if (
        "SUPPORT_REVIEWER" not in reviewer.roles
        or not region
        or not region.strip()
        or region != order.region
    ):
        raise HTTPException(status_code=403)
    return order
```

The handoff is **language-agnostic**. The same policy and acceptance checks apply in Java, C#, Python, Go, TypeScript, or another stack.

### Encryption and Data Protection

**Encryption** protects confidentiality using a key. **Authentication and integrity** require separate attention when choosing the protocol and scheme. For example, an authenticated encryption mode verifies whether ciphertext was changed. Use established implementations and plan key storage, authorization, rotation, revocation, and recovery.

| Concept | What it does | Technologies |
| --- | --- | --- |
| **Symmetric encryption** | Uses shared secret key material. Suitable for protecting files, database pages, and network traffic with an appropriate protocol. | **AES**, including AES-256. **DES** is historical and unsuitable for new designs. |
| **Public-key cryptography** | Uses a public/private key pair for operations such as signatures, key agreement, or encryption, depending on the algorithm | **RSA** and **elliptic-curve cryptography (ECC)**. Select algorithms and parameters for the protocol and platform. |
| **Hashing and password storage** | A hash summarizes data. A password hash deliberately makes guessing more expensive through a salt and configurable work. | **SHA-256** for suitable integrity uses with an authenticated expectation where needed. **Argon2id**, **scrypt**, **bcrypt**, and **PBKDF2** are password hashing or derivation choices with different deployment constraints. |
| **Transport protection** | Encrypts traffic and authenticates peers according to the chosen mode | **HTTPS** uses **TLS**. Use supported TLS 1.2/1.3 configurations and verify certificates. **mTLS** also authenticates the client. **SSL** is historical. |

TLS 1.3 uses authenticated encryption for records and has no static RSA key-transport mode. RSA can still be relevant for signatures in supported configurations. Base64 encoding and ordinary signed JWT contents remain readable. JWE can protect claims where that is part of a defined protocol. HTTPS typically protects the entire HTTP exchange in transit between TLS endpoints. If a gateway terminates TLS, decide how to protect the next hop as well.

- **At rest.** Encrypt evidence objects, database storage, snapshots, and backups as appropriate. Consider application-level field encryption for data that must stay encrypted through intermediate storage. Data minimization and access controls still govern which application identities may decrypt it.
- **In transit.** Use verified TLS between browser and edge, then protect gateway-to-service and service-to-data hops appropriate to their trust boundaries. Use mTLS where both peers must prove an identity.
- **Keys and passwords.** Use **AWS KMS**, **Azure Key Vault**, or **HashiCorp Vault** capabilities according to the deployment. **Amazon EBS encryption** and **LUKS** illustrate storage-volume protection. Store salted password hashes with a suitable work factor and a maintained library. Track rotation and whether historical data or backups still need an older key.

[NIST AES standard](https://csrc.nist.gov/pubs/fips/197/final) · [NIST DES withdrawal](https://csrc.nist.gov/pubs/fips/46-3/final) · [TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) · [OWASP password storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) · [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) · [Vault Transit](https://developer.hashicorp.com/vault/docs/secrets/transit) · [Amazon EBS encryption](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html) · [LUKS and cryptsetup](https://gitlab.com/cryptsetup/cryptsetup) · [TLS and mTLS in the existing notes](Distributed-Systems-Building-Blocks.md#tls-vs-mtls-who-authenticates-whom) · [Vault for workload credentials](Identity-and-Access-Management.md#example-vault-supplies-database-credentials)

### API and Browser Security

| Risk | What to check in the study application | Defensive design |
| --- | --- | --- |
| **Broken object, field, or function authorization** | Ask whether the agent may access album 481 and see each returned field. | Check the requested object, action, and fields. Return an explicit response shape, mask or omit sensitive fields, and audit changes. |
| **Abuse and denial of service** | Watch expensive searches and repeated login attempts. | Apply quotas, rate limits, bounded work, and monitoring. **CAPTCHA** or **reCAPTCHA** can add abuse friction to selected browser flows. |
| **SQL, NoSQL, and command injection** | Check that a search string is treated as data throughout the request. | Bind SQL values, use typed or allowlisted NoSQL operators, and use a library or fixed argument interface for commands. Apply least privilege. |
| **Cross-site scripting (XSS)** | A comment such as `<review pending>` should display as text. | Apply context-appropriate output encoding. **React** and **Angular** help in default text contexts. Review explicit HTML insertion and sanitize deliberately allowed rich content. Use CSP as an additional layer. |
| **Cross-site request forgery (CSRF)** | A cookie-authenticated write should satisfy the request’s anti-forgery policy. | Use CSRF tokens where appropriate, `SameSite` cookies, origin checks, and safe methods for reads. Browser same-origin and CORS controls have separate responsibilities. |
| **Server-side request forgery (SSRF)** | A preview feature may be permitted to fetch only approved destinations. | Restrict outbound destinations, validate URLs according to policy, and use network and cloud metadata protections. |
| **Clickjacking** | Decide whether the support page may appear inside a frame. | Use CSP `frame-ancestors` and compatible `X-Frame-Options` values for applicable clients. Older framebusting scripts and `X-XSS-Protection` are historical. |
| **Security misconfiguration** | Inspect normal responses and failures for exposed diagnostics, sensitive values, and unsuitable cache headers. | Use HTTPS, suitable security headers, minimal error responses, authenticated administrative access, maintained dependencies, and automated checks. |

Use parameter binding even when an ORM is present. Here are two **defensive binding shapes** using a synthetic email:

```python
# SQLAlchemy with a configured database connection
statement = text("SELECT id FROM users WHERE email = :email")
result = connection.execute(statement, {"email": "learner@example.test"})
```

```java
// Hibernate with a configured session and entity mapping
var query = session.createQuery("from User u where u.email = :email", User.class);
query.setParameter("email", "learner@example.test");
```

For browser endpoints, validate input for business rules and encode output for where it is placed. Allowlist CORS origins where cross-origin requests are needed. A cookie-backed mutation should also pass its CSRF checks. Use `Content-Security-Policy` with a policy designed for the site, and `X-Frame-Options: DENY` where framing must be blocked and older browser behavior matters. Set the API response to contain only needed fields, since browser headers do not remove secrets already returned in a response.

Use owned and authorized test environments for security review. **ZAP**, formerly known as OWASP ZAP, and **Burp Suite** can help inspect an application’s HTTP traffic and verify response headers and policies. For teaching checks, inspect ordinary traffic and assert expected permissions and security headers. Pair review with unit and integration tests for denied requests and dependency scans.

[OWASP cheat sheets](https://cheatsheetseries.owasp.org/) · [OWASP secure headers](https://secure-headers-project.owasp.org/response-headers/) · [SQLAlchemy parameter binding](https://docs.sqlalchemy.org/en/20/core/sqlelement.html#sqlalchemy.sql.expression.bindparam) · [Hibernate Query Language](https://docs.hibernate.org/orm/current/querylanguage/html_single/Hibernate_Query_Language.html) · [reCAPTCHA](https://developers.google.com/recaptcha/intro) · [ZAP naming](https://www.zaproxy.org/docs/nowaspzap/) · [Burp Suite documentation](https://portswigger.net/burp/documentation)

### Database Security

Keep database endpoints on restricted networks and grant access through scoped application identities. Use separate read and write privileges and a separate identity for analytics when appropriate. A read-only replica can isolate analytical load and may lag, so check what reports can safely read. Limit account use, remove unnecessary default access, require suitable administrative authentication, and restrict and audit privileged operations.

| Engine or service | What to recognize |
| --- | --- |
| **PostgreSQL** | Roles and privileges, encrypted connections, column-level options and storage encryption choices. Check the documented version or distribution when evaluating transparent encryption. WAL archiving with base backups supports point-in-time recovery. **pgAudit** can record SQL activity. |
| **MySQL** | Roles and privileges, and InnoDB data-at-rest encryption for supported objects. Confirm key management and version constraints. |
| **SQL Server and Oracle** | Both document **Transparent Data Encryption (TDE)**. Check edition and deployment details and preserve the key material needed to restore encrypted backups. |
| **Amazon RDS** | Engine- and configuration-dependent encryption, automated backups and point-in-time restore, and replication or failover. **CloudTrail** tracks AWS service API operations. Use engine audit logs, pgAudit, or supported database activity streams for database activity. |

A storage-layer encryption control reduces exposure from stolen media and copies. A database identity allowed to query a protected field may still receive plaintext. Protect sensitive fields and payment data according to the application’s needs, and use password hashes for credentials. Configure encrypted and access-controlled backups, assign retention, practice restores, and test recovery against accidental deletion and data corruption. Replication supports availability. Independent recovery copies and tested restores cover a different failure path.

Monitor anomalous queries, unusual export volume, failed logins, privilege changes, and patch status. **CloudWatch, Splunk, or the Elastic Stack** can centralize appropriate database logs. Restrict who can read them and decide how much query text is safe to retain. [PostgreSQL encryption options](https://www.postgresql.org/docs/current/encryption-options.html) · [PostgreSQL continuous archiving](https://www.postgresql.org/docs/current/continuous-archiving.html) · [pgAudit](https://github.com/pgaudit/pgaudit) · [MySQL encryption](https://dev.mysql.com/doc/refman/en/innodb-data-encryption.html) · [SQL Server TDE](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) · [Oracle TDE](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/introduction-to-transparent-data-encryption.html) · [RDS backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html) · [CloudTrail scope for RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/logging-using-cloudtrail.html) · [RDS database activity streams](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/DBActivityStreams.html)

#### Vault and Leased Database Credentials

In the album example, Evidence needs a database identity to read the album. **HashiCorp Vault** can supply that identity through its database secrets engine. Give Evidence permission to request only its read-only database role.

1. **Authenticate the workload.** Evidence proves its workload identity to Vault using a supported authentication method.
2. **Request a scoped credential.** Vault’s database secrets engine issues a username and password from the configured read-only role and returns a **lease**. The lease tracks how long the credential is valid under the configuration.
3. **Use and replace it.** Evidence connects over TLS and manages renewal or replacement before expiry. Its connection pool needs a plan to open fresh connections with the new credential and retire old ones. Vault can revoke a leased credential according to the configured backend.

Support uses the agent’s access token when checking permission for the application action. The database credential belongs to Evidence and limits what it can do in the database. The Evidence Service keeps that credential out of responses and logs. [Vault database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases) · [Vault leases](https://developer.hashicorp.com/vault/docs/concepts/lease) · [IAM walkthrough](Identity-and-Access-Management.md#example-vault-supplies-database-credentials)

### Network and Infrastructure Security

| Concern | Design choices |
| --- | --- |
| **Unneeded network exposure** | Close unused ports. Use **VPCs**, **subnets**, security groups, network ACLs, and equivalent cloud controls to limit allowed paths. Apply microsegmentation where finer workload boundaries matter. |
| **DDoS and resource exhaustion** | Use appropriate edge and DNS protection, CDN capacity, WAF rules, and rate limits. **Cloudflare** and **Akamai** illustrate edge protection. **Auto Scaling** can help absorb legitimate bursts. Backend protection and capacity limits still matter. |
| **Interception and remote access** | Verify TLS peers and use mTLS where client authentication is required. Use VPNs or secure tunnels for appropriate remote paths. A VPN protects transport while service and resource policies govern access. |
| **Cloud configuration errors and lateral movement** | Limit IAM roles, protect S3 buckets and Azure Blob containers, encrypt data, use MFA for appropriate human access, and apply **Zero Trust Network Access (ZTNA)** decisions to workloads and requests. |
| **Drift, patching, and response** | Review changes to **Terraform** or **AWS CloudFormation**, check configuration with **Checkov**, **tfsec**, or **Trivy**, patch supported versions, and route findings to a responsible team. |
| **Insider misuse and suspicious activity** | Use an **intrusion detection system (IDS)** and security logs appropriate to the environment. **Security information and event management (SIEM)** correlates events and supports investigation. **Cloud security posture management (CSPM)** finds cloud configuration issues. |

| Service or tool | Role |
| --- | --- |
| [AWS security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) and [Azure network security groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) | Apply network access policies for supported resources |
| [AWS Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html) and [Azure VPN Gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways) | Managed encrypted access and connectivity options |
| [Cloudflare DDoS protection](https://developers.cloudflare.com/ddos-protection/) and [Akamai Prolexic](https://www.akamai.com/products/prolexic-solutions) | Edge and network mitigation capabilities |
| [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html), [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security.html), and [Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/security-recommendations) | Elastic application capacity and protected object storage |
| [AWS Security Hub CSPM](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html), [GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html), and [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html) | Posture checks and findings, threat detection, and configuration history or evaluation, respectively |
| [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) and [AWS X-Ray](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) | Operational telemetry and tracing. For X-Ray, follow the SDK and daemon support timeline separately from the service. |
| [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction) and [Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/overview) | Cloud security posture and protection, and SIEM and security operations. Older material may use **Azure Security Center** and **Azure Sentinel**. |
| [Google Cloud Security Command Center](https://docs.cloud.google.com/security-command-center/docs/security-command-center-overview) and [Forseti Security](https://github.com/forseti-security/forseti-security) | Google Cloud findings and posture. The Forseti repository is archived and remains useful as historical context. |
| [Terraform](https://developer.hashicorp.com/terraform/intro), [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html), [Checkov](https://www.checkov.io/), [tfsec](https://github.com/aquasecurity/tfsec), and [Trivy](https://trivy.dev/latest/) | Infrastructure as code and checks for unsafe configurations. The upstream tfsec project directs new scanning development toward Trivy. |
| [Splunk](https://www.splunk.com/en_us/products/enterprise-security.html) and [Elastic Security](https://www.elastic.co/security) | Examples of security analytics and SIEM implementations |

The **Mirai** incident illustrates why connected devices need secure defaults, patching, limited management exposure, and network visibility. DDoS controls are layered across the edge, origin, and dependencies. Apply the same approach to the refund-review service. Limit external entry points, allow only intended service-to-database paths, and require a verified identity and authorization for every protected action. [U.S. Department of Justice account of the Mirai cases](https://www.justice.gov/usao-ak/pr/justice-department-announces-charges-and-guilty-pleas-three-computer-crime-cases) · [NIST Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) · [X-Ray SDK and daemon support timeline](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html)

#### Demilitarized Zone and Private Services

A **demilitarized zone (DMZ)** is a network zone that sits between an untrusted network and a private network. Put the public-facing entry points that need to accept external traffic in this zone. Allow only required connections from those entry points to private services.

![The Internet reaches an API gateway in the DMZ over HTTPS. The gateway can route to the Support Service in the private application zone. Support calls Evidence over gRPC with TLS, and Evidence connects over TLS to a database in the restricted data zone.](assets/api-dmz-trust-boundaries.svg)

| Allowed connection in the example | Purpose |
| --- | --- |
| **Internet → DMZ gateway** over HTTPS | Give the browser a public entry point. |
| **DMZ gateway → private Support Service** over HTTPS | Forward the intended request to the application. |
| **Support → Evidence** over gRPC with TLS | Pass the request to the service that reads the album. |
| **Evidence → restricted database** over TLS | Read evidence with its scoped database credential. |

Network rules deny other inbound paths by default in this design. The database accepts the intended connection from Evidence. The gateway still authenticates the caller, and Support still checks the order-level permission. In a cloud VPC, subnets, routing, and access controls can implement the zones. A public subnet describes routing. A DMZ describes the role of the zone and the boundaries enforced around it. [NIST DMZ definition](https://csrc.nist.gov/glossary/term/demilitarized_zone) · [AWS VPC subnet types](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)

## Distributed Logging

A **log** records something that happened. On one machine, log files can be searched locally. Across several services, **centralized logging** collects records into a shared place.

**Why centralize logs?**

- **Search in one place.** Find events across services without opening each server's logs.
- **Connect related events.** Use timestamps to order events and shared IDs to follow a request across services.
- **Retain useful history.** Archive logs according to operational and audit requirements.

![Support, Evidence, and the API gateway send logs to Logstash for collection and transformation. Elasticsearch stores and indexes the records. Kibana searches and visualizes them through Elasticsearch.](assets/distributed-logging-pipeline.svg)

| Stage | What it does | Example |
| --- | --- | --- |
| **Collect and transform** | Read events, parse their format, normalize fields, and remove sensitive values | [Logstash](https://www.elastic.co/guide/en/logstash/current/introduction.html) or [Fluentd](https://docs.fluentd.org/) |
| **Store, index, and search** | Make records queryable by fields and time | [Elasticsearch](https://www.elastic.co/elasticsearch) |
| **Explore and visualize** | Query the indexed records and show trends | [Kibana](https://www.elastic.co/kibana) |
| **Integrated log management** | Offer a combined path for collection, search, and operational review | [Graylog](https://go2docs.graylog.org/), [Splunk](https://www.splunk.com/en_us/products/splunk-enterprise.html), or [Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html) |

The **Elastic Stack**, often called **ELK** for Elasticsearch, Logstash, and Kibana, is one implementation. In the diagram, Kibana queries Elasticsearch. Keep log collection and storage independent enough that a downstream interruption has a defined outcome. Use bounded buffering, monitor lost records, and define retention based on operational and audit needs.

**What should a log entry contain?**

- **Timestamp.** Record when the event occurred, in UTC.
- **Service name.** Identify the service that recorded it.
- **Severity.** Use `INFO` for routine events, `WARN` for unexpected conditions the service can handle, and `ERROR` for failures worth investigating. Apply these levels consistently across services.
- **Message.** Describe what happened in a short, clear sentence.
- **Context, when useful.** Include fields that help investigate the event, such as a route, request ID, transaction ID, or trace ID.

A log for the Evidence Service might look like this:

```json
{
  "timestamp": "2026-11-06T10:08:00.280Z",
  "service": "evidence",
  "severity": "WARN",
  "message": "Album lookup exceeded its target",
  "route": "GET /api/v1/albums/{id}",
  "review_id": "req-481-1",
  "trace_id": "48100000000000000000000000000001",
  "span_id": "0000000000000481",
  "datastore_ms": 180
}
```

Use consistent field names across services. Handle exceptions with actionable context and protected stack traces. Rotate files and expire or archive indexed logs by policy. Protect archive access and filter credentials, tokens, sensitive payment data, and customer evidence before export. Treat audit records according to their integrity, access, and retention requirements. Timestamps help order a search, and shared identifiers help correlate records when clocks or ingestion timing differ. [OWASP logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) · [Audit and SIEM in IAM](Identity-and-Access-Management.md#audit-events-and-siem)

## Metrics in a Distributed System

A **metric** is a numerical measurement you can track over time. Use metrics to detect changes in system health, see bottlenecks, and decide when to investigate or add capacity.

| Category | Examples | Question it answers |
| --- | --- | --- |
| **System metrics** | CPU, memory, disk I/O, network I/O | Is an underlying resource saturated? *Provide insights into the resource usage of your system.* |
| **Application metrics** | Requests per second, failed requests, latency distribution | Is the album API healthy from the caller’s point of view? *Provide insights into the performance and reliability of your application.* |
| **Business metrics** | Sign-ups, placed orders, opened refund reviews | Is the system completing the work users expect? *Provide insights into the business impact of your system.* |

A **counter** accumulates events and can reset when the process restarts. A **gauge** reports a value that can move up or down, such as queue depth. A **histogram** counts observations across buckets and can support estimates such as p95 latency. A p95 of 400 ms means about 95% of the measured requests finished in 400 ms or less. Avoid averaging percentiles from separate instances. Use compatible distributions and aggregation suited to the metric.

**Metrics Implementation Checklist**

- **Start with the SLO.** Pick metrics that reflect what users experience, because not all metrics are equally important. Identify key metrics that directly impact your SLOs and focus on them. For the album API, track the share of eligible requests that succeed within 200 ms. See [SLIs, SLOs, and SLAs](#slis-slos-and-slas).
- **Standardize names, units, and labels.** Use consistent names and units across services, as this makes it easier to search and analyze metrics. This is especially important in a distributed system where metrics are generated by different services. Use low-cardinality labels such as route templates, status classes, and service names. Keep unique order IDs and trace IDs in logs or traces.
- **Monitor errors and latency.** Configure alerts on sustained problems or when bad requests consume the error budget quickly. See [Alerting in a Distributed System](#alerting-in-a-distributed-system).
- **Build a dashboard.** visualize your metrics to show request rate, errors, latency, and resource saturation together to spot trends and investigate changes or anomalies that might not be apparent in raw data.

Each album API replica exposes its own metrics. Prometheus scrapes and stores samples from every replica. Grafana sends PromQL queries to Prometheus, which combines the replicas' series by route for the request panels. [Prometheus data collection](https://prometheus.io/docs/introduction/overview/) · [Grafana Prometheus data source](https://grafana.com/docs/grafana/latest/datasources/prometheus/)

```mermaid
flowchart LR
    R1["Album API replica 1"] --> P["Prometheus collects samples"]
    R2["Album API replica 2"] --> P
    R3["Album API replica 3"] --> P
    P --> Q["PromQL combines series by route"]
    Q --> G["Grafana displays results"]
```

![Illustrative album API dashboard with charts for request rate, 5xx errors, p95 latency, and CPU utilization. A dashed line marks 200 ms on the latency chart. The 30-day good-request rate is 99.8% against a 99.9% SLO.](assets/album-api-metrics-dashboard.svg)

The charts show the last hour. Use the dashed **200 ms** line to read p95 latency. The [30-day SLI](#slis-slos-and-slas) shown above the charts measures the share of eligible requests that succeeded within 200 ms.

This **PromQL** example computes requests per second from a counter and groups the result by route.

```promql
sum by (route) (
  rate(http_requests_total{service="support"}[5m])
)
```

| Technology | Role |
| --- | --- |
| [Prometheus and PromQL](https://prometheus.io/docs/introduction/overview/) | Collect and query labeled metrics and evaluate rules |
| [Graphite and Graphite-web](https://graphite.readthedocs.io/en/latest/overview.html) | Store numeric time series and provide graphing and query tools |
| [Grafana](https://grafana.com/docs/grafana/latest/) | Build dashboards across supported data sources and define alerts |
| [Datadog](https://docs.datadoghq.com/metrics/) | Managed monitoring and analysis across applications and infrastructure |

[Prometheus metric types](https://prometheus.io/docs/concepts/metric_types/) · [Prometheus naming practices](https://prometheus.io/docs/practices/naming/)

### SLIs, SLOs, and SLAs

> **SLI** measures what users experience. **SLO** sets a target. **SLA** states what customers are promised and what happens if the agreement is missed.

For the evidence album API, count an eligible request as **good** when it succeeds within **200 ms**. Count server errors, timeouts, and slower successful responses as bad. Define which requests count up front, including any exclusions for invalid requests.

| Term | Question | Album API example |
| --- | --- | --- |
| **Service level indicator (SLI)** | What did users experience? | Good requests ÷ all eligible requests. In the last 30 days, 9,980 of 10,000 were good (**99.8%**). |
| **Service level objective (SLO)** | What is our reliability target? | Aim for at least **99.9%** good requests over a rolling 30-day window. |
| **Service level agreement (SLA)** | What terms apply to customers? | In this example, customers may qualify for a service credit if good requests fall below **99.5%** over the same window, under the agreement’s terms. |

At **99.8%**, the team misses its internal target and still meets the example SLA threshold. The **error budget** for the 99.9% SLO allows 10 bad requests out of 10,000. The 20 observed bad requests have used twice that budget. [Google SRE on objectives and agreements](https://sre.google/sre-book/service-level-objectives/) · [Checkout error-budget example](Understanding-System-Design.md#error-budgets-and-incident-learning)

**Automate tracking.** Prometheus can calculate the rolling SLI from request metrics, and Grafana can show it alongside the target and remaining error budget. Configure an alert for a sustained high **burn rate**, meaning bad requests are using the budget quickly. This gives the team time to act while the 30-day SLI may still be above target. Datadog and New Relic also support burn-rate alerts. [Google SRE on SLO alerting](https://sre.google/workbook/alerting-on-slos/) · [Datadog burn-rate alerts](https://docs.datadoghq.com/service_level_objectives/burn_rate/) · [New Relic service-level alerts](https://docs.newrelic.com/docs/service-level-management/alerts-slm/)

**Choose a realistic target.** Start with what customers need, compare it with measured performance, and weigh the cost of improving reliability. A **100%** target leaves zero room for failures, so it is rarely a practical operating goal. [Google SRE on choosing SLOs](https://sre.google/workbook/implementing-slos/)

## Alerting in a Distributed System

An **alert** asks someone to take action when a measured condition or an operational event needs attention. Choose severity by user impact and urgency. A short CPU spike can be useful on a dashboard. Sustained errors on a critical route can warrant an on-call page. A **page** is an urgent notification asking the on-call engineer to respond now.

```mermaid
flowchart TD
    M["Album API metrics"] --> R["Evaluate alert rules"]
    R -->|Rule fires| G["Group repeated alerts"]
    G --> U{"How urgent is it?"}
    U -->|Respond now| P["Page the on-call engineer"]
    U -->|Review during working hours| T["Create a ticket"]
```

![Example page to Support on-call. The Album API has been above the 2% server error threshold since 14:00 UTC. The alert fires at 14:05 UTC with a latest reading of 6%. Some customers cannot open albums. The page includes a first check and labels for dashboard, logs, and runbook links.](assets/album-api-alert-page.svg)

For the study example, page when the album route’s **5xx rate exceeds 2% for five consecutive minutes** and the measured traffic is large enough to support the signal. A rolling five-minute sample with 60 server errors among 1,000 requests gives **6%**. In the illustrated page, the rate stays above 2% from 14:00 through 14:05 UTC with enough traffic to meet the rule. At 14:05 the condition has held for five minutes, so the rule fires. This is an illustrative rule. For SLO-driven production alerts, consider how fast the system is consuming its error budget and use signals that match user experience.

- **Match the alert to the urgency.** Page the on-call engineer when an issue needs immediate attention. Create a ticket or warning when it can wait until working hours.
- **Make it actionable.** The person receiving the alert should know what to check or do first.
- **Give enough context.** Include the affected service, when the issue started, and what users are experiencing. Link to relevant logs, a dashboard, or a runbook with steps to follow.
- **Reduce noise.** Too many alerts can make people ignore them. That is why, group related failures, deduplicate repeated alerts about the same problem, and mute alerts already explained by a known incident where appropriate, so the team can focus on fixing it. Review thresholds and how long a condition must last when alerts fire for changes that need no action.
- **Test alerts regularly.** Trigger a test alert during routine testing or a controlled failure exercise. Check that it reaches the right person with enough information to act and reaches the backup responder when escalation is expected.
- **Document the response.** Write a short runbook for each alert type. Include the first troubleshooting steps and who to contact if the issue needs escalation.

### Choose Alerting Tools by Requirement

| Requirement | Tool to evaluate | What it handles | License and deployment |
| --- | --- | --- | --- |
| Evaluate rules on Prometheus metrics and route the alerts | **Prometheus + [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)** | Prometheus checks the rules. Alertmanager groups related alerts, combines duplicates, and routes notifications to the configured destinations. | Both are open source under Apache 2.0 and can be self-hosted. [Prometheus repository](https://github.com/prometheus/prometheus) · [Alertmanager repository](https://github.com/prometheus/alertmanager) |
| Manage rules alongside dashboards or alert on metrics and logs from several supported sources | [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/) | Grafana-managed rules query supported data sources. Grafana can send notifications through contact points such as email, Slack, and webhooks. | Available in self-hosted Grafana OSS under AGPLv3 and in managed Grafana Cloud. [Grafana licensing](https://grafana.com/licensing/) |
| Find who is on call, track acknowledgment, and escalate if nobody responds | [PagerDuty](https://support.pagerduty.com/main/docs/expected-notification-behavior) | Uses on-call schedules to find the right responder. It can notify them by email, SMS, phone, or push and contact a backup if nobody acknowledges. | Proprietary hosted service. [PagerDuty terms](https://www.pagerduty.com/terms-of-service/) · [Escalation policies](https://docs.pagerduty.com/incident-management/schedules/escalation-policies) |

For the **Album API**, Prometheus can detect sustained errors, Alertmanager can route the alert, and PagerDuty can page the Support on-call engineer and escalate if needed. Grafana displays the dashboard the engineer opens to investigate. [PagerDuty integration for Prometheus Alertmanager](https://www.pagerduty.com/docs/guides/prometheus-integration-guide/)

Decide where rules run, where notifications go, who owns escalation, and which alert details may leave your environment.

[Prometheus alerting overview](https://prometheus.io/docs/alerting/latest/overview/) · [Google SRE guidance on alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

## Distributed Tracing

> **Distributed tracing follows one request as it moves across services.** Each recorded step is a **span**, such as handling the request at the gateway or waiting for a database. Together, the spans form a **trace** that shows which services were called, how long each recorded step took, and where errors were reported. This helps you see where a request slowed down or failed.

**Why use distributed tracing?**

- **Find bottlenecks.** See where a request spent its time so you know what to investigate first.
- **Investigate failures.** Find the step that reported an error, then use related logs and metrics to check the cause.
- **Understand the request path.** See which services a request actually calls. Use that view to onboard teammates or check which dependencies a planned change might affect.

### How Python Services Produce a Trace

Follow order **#481** through the Album API. The browser and gateway are already instrumented and export through their configured telemetry paths. In the Python example, Support serves the HTTP route with FastAPI and calls Evidence over the existing gRPC contract. The solid arrows show the request or a trace search. The dashed arrows show telemetry leaving each component. [W3C Trace Context](https://www.w3.org/TR/trace-context/)

```mermaid
flowchart TB
    subgraph PATH["Album API request"]
        direction LR
        B["Browser"] -->|"HTTPS with traceparent"| G["API gateway"]
        G -->|"HTTPS with traceparent"| S["Python Support · FastAPI"]
        S -->|"gRPC with trace context in metadata"| E["Python Evidence · gRPC server"]
        E -->|"Read album"| D["Datastore"]
    end
    B -.-> H["Configured browser and gateway exporters"]
    G -.-> H
    S -.-> P["Python OpenTelemetry SDKs"]
    E -.-> P
    H -.-> C["OpenTelemetry Collector"]
    P -.->|"Batch and push spans over OTLP/gRPC"| C
    C -.->|"Forward spans over OTLP/gRPC"| J["Jaeger and trace storage"]
    V["Trace viewer"] -->|"Search by trace ID"| J
```

**Trace context** travels with the request so each service can add spans to the same trace. The **SDK exports completed spans** in batches over a separate connection. The Collector receives and forwards them. Jaeger writes them to trace storage and serves searches for the viewer. [Python exporters](https://opentelemetry.io/docs/languages/python/exporters/) · [Jaeger architecture](https://www.jaegertracing.io/docs/2.dev/architecture/)

**Configure the Python SDK once per process.** The shared setup below goes in `tracing.py`. Set `OTEL_SERVICE_NAME=support` for Support and `OTEL_SERVICE_NAME=evidence` for Evidence. In both processes, set `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://otel-collector.example:4317` to the illustrative Collector address. The gRPC exporter reads that setting. The excerpts assume the services' generated protobuf modules, secure client and server setup, and application helpers already exist. [Python instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/) · [OTLP exporter settings](https://opentelemetry.io/docs/specs/otel/protocol/exporter/)

```python
import os

from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor


def configure_tracing():
    resource = Resource.create({"service.name": os.environ["OTEL_SERVICE_NAME"]})
    provider = TracerProvider(resource=resource)
    provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
    trace.set_tracer_provider(provider)
    return trace.get_tracer("album_api")
```

**Support creates an HTTP server span and an outgoing gRPC client span.** The FastAPI instrumentation reads incoming trace context. Instrument the gRPC client before creating its channel so the client instrumentation adds context to the outgoing call. The application records authorization as an internal step. [FastAPI instrumentation](https://opentelemetry-python-contrib.readthedocs.io/en/latest/instrumentation/fastapi/fastapi.html) · [gRPC client and server instrumentation](https://opentelemetry-python-contrib.readthedocs.io/en/latest/instrumentation/grpc/grpc.html)

```python
from fastapi import FastAPI, Request
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.grpc import GrpcInstrumentorClient

from evidence_pb2 import GetAlbumRequest
from tracing import configure_tracing

tracer = configure_tracing()
app = FastAPI()
FastAPIInstrumentor.instrument_app(app)
GrpcInstrumentorClient().instrument()
evidence_stub = make_evidence_stub()  # Existing stub over a TLS channel.


@app.get("/api/v1/albums/{id}")
def get_album(id: str, request: Request):
    with tracer.start_as_current_span("Order authorization"):
        require_order_access(request, id)

    album = evidence_stub.GetAlbum(GetAlbumRequest(id=id))
    return album_to_json(album)
```

**Evidence joins the trace and records its datastore wait.** Instrument the gRPC server before creating it. The server instrumentation reads the incoming metadata and creates the handler span. The application adds child spans for the datastore call and response construction.

```python
from opentelemetry.instrumentation.grpc import GrpcInstrumentorServer
from opentelemetry.trace import SpanKind

from evidence_pb2_grpc import EvidenceServiceServicer
from tracing import configure_tracing

tracer = configure_tracing()
GrpcInstrumentorServer().instrument()


class EvidenceService(EvidenceServiceServicer):
    def GetAlbum(self, request, context):
        with tracer.start_as_current_span("Evidence datastore call", kind=SpanKind.CLIENT):
            record = load_album(request.id)

        with tracer.start_as_current_span("Build response"):
            return build_album_reply(record)
```

**The Collector forwards spans to Jaeger.** This is the trace pipeline only. The illustrative endpoints assume a trusted TLS certificate at each receiver. [Collector configuration](https://opentelemetry.io/docs/collector/configuration/)

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        tls:
          cert_file: /etc/otel/tls/tls.crt
          key_file: /etc/otel/tls/tls.key
processors:
  batch: {}
exporters:
  otlp_grpc/jaeger:
    endpoint: jaeger.example:4317
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_grpc/jaeger]
```

### Read the Album API Trace Viewer

A span records its start and end times and can have a parent span. The waterfall puts the eight displayed spans on one timeline so you can see their order and overlap.

![Trace viewer for a successful 360 ms Album API request. The gateway span covers 337 ms and Support handles the request for 310 ms. Eight bars distinguish request entry, in-process work, and outgoing calls. The Evidence datastore call is highlighted from 70 to 250 ms, a duration of 180 ms.](assets/distributed-trace-waterfall.svg)

**Start with the highlighted datastore call.** It took **180 ms**, half of this sampled request's **360 ms** elapsed time. That wait is already included in the parent span durations. Search the [Evidence Service log](#distributed-logging) with the trace ID shown in the panel. Compare the wait with failed requests before deciding whether the datastore contributed to the alert.

| Example span | Time from browser start | What to read from it |
| --- | --- | --- |
| **Browser request** | 0–360 ms | Root span and visible request duration in this example |
| **Gateway handler** | 8–345 ms | Gateway entry span and backend elapsed time in this example |
| **Support handler** | 20–330 ms | Entry to the Support Service and the time spent in its HTTP handler |
| **Order authorization** | 26–42 ms | In-process work inside Support |
| **Support call to Evidence** | 45–290 ms | Outgoing client span across a process boundary |
| **Evidence handler** | 55–280 ms | Receive and handle the call in the receiving service |
| **Evidence datastore call** | 70–250 ms | Outgoing datastore span, 180 ms in this trace |
| **Build response** | 254–271 ms | In-process work inside Evidence |

The trace covers each instrumented operation. The root span happens to enclose the complete example. Background spans can have separate timing and may be linked instead of nested. Parent and child durations overlap. Summing them would count time more than once.

**Tracing Implementation Checklist**

- **Instrument important operations.** Use a tracing library to record spans for incoming requests, calls to other services, and database operations. Add spans for application steps you need to inspect.
- **Pass trace context between services.** On HTTP calls, send the W3C `traceparent` header. It carries the trace ID, the sending span's ID, and flags so the receiving service can join the same trace. Tracing libraries can also pass context through supported RPC or message metadata. [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- **Name spans consistently.** Use a stable operation name such as `EvidenceService.GetAlbum` so calls to the same operation are easy to find.
- **Add useful span attributes.** Record details with a limited set of values, such as the operation or result category. Keep credentials, personal data, and sensitive payloads out of span attributes.
- **Connect traces to logs and control volume.** Include the trace ID in related logs and use a sampling policy to decide which traces to keep. Use a sampled trace to investigate a particular request and metrics to estimate how often the problem occurs. [OpenTelemetry traces](https://opentelemetry.io/docs/concepts/signals/traces/)

### Choose Tracing Tools by Requirement

| Customer or team need | Architecture requirement | Technology and what it handles | Typical use case | License and deployment |
| --- | --- | --- | --- | --- |
| Follow a request across services built by different teams | Use common instrumentation and export telemetry to a compatible backend | [OpenTelemetry](https://opentelemetry.io/docs/concepts/signals/) instruments applications. Its [Collector](https://opentelemetry.io/docs/collector/) receives, processes, and forwards traces, metrics, and logs. | Record the Support and Evidence steps in one trace. | **Open source, Apache 2.0.** Run the Collector on-premises or in your cloud environment and export to a compatible backend. [Specification](https://github.com/open-telemetry/opentelemetry-specification) · [Collector repository](https://github.com/open-telemetry/opentelemetry-collector) |
| Investigate latency and errors while keeping traces in an approved environment | Run a backend that accepts OpenTelemetry Protocol (OTLP) and supports approved persistent storage | [Jaeger](https://www.jaegertracing.io/docs/2.dev/) receives spans, writes them to storage, and provides trace search and waterfalls. | See how much of an album request was spent waiting for Evidence or its datastore. | **Open source, Apache 2.0.** Self-host on-premises or in your own cloud environment. [Jaeger repository](https://github.com/jaegertracing/jaeger) |
| Keep an existing Zipkin-based workflow | Accept spans from existing Zipkin clients and retain them in supported storage | [Zipkin](https://zipkin.io/pages/architecture.html) collects, indexes, and displays spans from compatible clients. | A strong fit for Java and Spring Boot services using Brave or Micrometer Tracing. Its language-agnostic backend also accepts spans from Go, JavaScript, Ruby, and Python services. | **Open source, Apache 2.0.** Self-host on-premises or in your own cloud environment. [Zipkin repository](https://github.com/openzipkin/zipkin) |
| Investigate traces alongside the application's existing managed monitoring | Use a hosted backend with approved telemetry export, access, and retention | [New Relic distributed tracing](https://docs.newrelic.com/docs/distributed-tracing/concepts/introduction-distributed-tracing/) provides managed trace search and waterfall views. | Open a slow Album API trace in the platform the team already uses for application monitoring. | **Proprietary hosted service.** [New Relic service terms](https://newrelic.com/termsandconditions/paid) |
| Find out why an AI assistant gave a poor answer or took too long | Inspect retrieval, model calls, and tool calls with sensitive data redacted | [Langfuse](#langfuse-for-ai-and-agent-traces) records and displays AI application steps and their context. | Check whether the assistant retrieved the wrong return policy or waited on an order lookup. | **Open-source core, MIT.** Self-hosted and managed cloud options. Some enterprise features use a commercial license. [Langfuse licensing](https://langfuse.com/faq/all/self-hosting-langfuse) |
| Learn how large systems trace requests with low overhead | Study a published design for shared instrumentation and sampling | [Google Dapper](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/) is a historical design reference that influenced later tracing systems such as Jaeger and Zipkin. | Use the paper when designing how much traffic to trace across many services. | **Google internal system.** The design is publicly documented. |

**How the open-source tools work**

- **OpenTelemetry.** Language SDKs and instrumentation create spans in the applications. Support passes trace context to Evidence, so Evidence records its work under the same trace ID. A Collector can receive and process those spans, then export them to Jaeger. It can also make application metrics available to Prometheus through a configured metrics pipeline. [OpenTelemetry instrumentation and components](https://opentelemetry.io/docs/what-is-opentelemetry/) · [Collector](https://opentelemetry.io/docs/collector/)
- **Jaeger.** Originally developed at Uber, Jaeger gives operators a place to search stored traces and open a waterfall to see where requests spent time. Persistent storage options include Elasticsearch, OpenSearch, and Cassandra. In a deployment that uses Kafka, Kafka buffers incoming spans, and an ingester writes them to the trace store. [Jaeger repository](https://github.com/jaegertracing/jaeger) · [Jaeger architecture](https://www.jaegertracing.io/docs/2.dev/architecture/) · [Jaeger storage backends](https://www.jaegertracing.io/docs/2.dev/storage/)
- **Zipkin.** Instrumentation such as Brave sends spans to the Zipkin collector. Zipkin indexes them so engineers can search by fields such as service or look up a trace by ID and inspect the timing. In-memory storage is useful for a local exercise. Use a supported persistent backend when traces must survive a restart. Documented options include MySQL, Cassandra, and Elasticsearch. [Zipkin client libraries](https://zipkin.io/pages/tracers_instrumentation.html) · [Zipkin storage options](https://zipkin.io/pages/extensions_choices)

**Album API design decision**

- **Traces must stay in an approved environment.** Evaluate OpenTelemetry with self-hosted Jaeger and approved storage.
- **Services already report to Zipkin.** Keep the existing pipeline if it meets trace search and retention requirements. This avoids migrating working instrumentation and queries.
- **Hosted export is approved and the team wants fewer components to operate.** If it already uses New Relic, evaluate sending OTLP spans there from the Collector. [New Relic OTLP endpoint](https://docs.newrelic.com/docs/opentelemetry/best-practices/opentelemetry-otlp/)

Record where traces may go, who may read them, how long to keep them, which requests to sample, and who will operate the backend.

### Langfuse for AI and Agent Traces

For an AI assistant handling order #481, **Langfuse** can show a request as separate observations for document retrieval, a model call, and a tool call such as reading the order status. That view helps diagnose an agent’s behavior alongside infrastructure telemetry such as gateway latency and database spans. Instrument the steps you need and redact sensitive prompts, tool arguments, and results before exporting them. [Langfuse observability](https://langfuse.com/docs/observability/overview) · [Langfuse in the AI systems notes](AI-Systems-Design.md#langfuse-tracing-and-evaluating-llm-applications)

## Worked Incident and Recall

![Incident flow for the Album API. A sustained server-error page leads to the metrics dashboard, representative traces, and the matching log. If the cause is unclear, compare failed traces and dependency metrics and check again. After mitigation, verify recovery and update the runbook.](assets/album-api-incident-flow.svg)

1. **See the impact.** The [alert](#alerting-in-a-distributed-system) reports a sustained 5xx increase on the album route. Check request volume, errors, and latency in the [metrics dashboard](#metrics-in-a-distributed-system) for the affected route and time window.
2. **Find where a request waited.** Open the [trace viewer](#read-the-album-api-trace-viewer) for a slow successful album request for order #481. The root took 360 ms and the Evidence datastore call took 180 ms. Compare more traces, including failed requests, before attributing the alert to the same dependency.
3. **Read the matching log.** Search the [Evidence Service logs](#distributed-logging) by trace ID. The warning records the datastore duration and request context that can be shared safely with the incident team.
4. **Check the cause.** Compare datastore spans, connection wait, query timing, and storage metrics across the affected interval. A long client span shows where the client waited. If the evidence is still unclear, compare more requests and dependency measurements before choosing a fix.
5. **Close the loop.** After mitigation, verify that the route's error rate and latency recover. Record the outcome and update the alert rules or runbook if the response exposed a gap.

> **Metrics show how often. Logs describe what happened. Traces show where one request spent its time. Alerts bring an actionable signal to the people who can respond.**

## Final Design Review Checklist

1. **Choose the API style that fits the callers.** Compare REST, gRPC, and GraphQL against client compatibility, query needs, and performance. Define the contract, failure responses, and safe retries. See [How to Choose an API Style](#how-to-choose-an-api-style).
2. **Protect the request path.** Decide where callers are authenticated and permissions are checked. Encrypt traffic and apply rate limits where needed. See [Security Across the Request Path](#security-across-the-request-path) and [Rate Limiting and Throttling](#rate-limiting-and-throttling).
3. **Centralize useful logs.** Use consistent fields and shared IDs so the team can find and connect events across services. Filter sensitive data and set a retention policy. See [Distributed Logging](#distributed-logging).
4. **Monitor what matters.** Choose system, application, and business metrics that help the team measure user experience or make operational decisions. See [Metrics in a Distributed System](#metrics-in-a-distributed-system).
5. **Make alerts actionable.** Tell responders what happened and what to check first. In a controlled exercise, test that alerts reach the right person and escalate when needed. See [Alerting in a Distributed System](#alerting-in-a-distributed-system).
6. **Trace requests across services.** Carry trace context between services and use spans to locate delays. Use trace IDs to connect them to related logs without exposing sensitive data. See [Distributed Tracing](#distributed-tracing).
7. **Review how the system behaves under stress.** Walk through traffic spikes and partial failures. Check how service discovery, rate limits, timeouts, and backpressure behave under those conditions. Test recovery, including restoring data. See [Service Discovery](#service-discovery), [Choose an Interaction Style](#choose-an-interaction-style), and [Database Security](#database-security).

> **Before signing off on a design, walk one request through normal operation, a traffic spike, a partial failure, and recovery.**

## Related Notes and Source Coverage

| Source chapter | Where its material is covered |
| --- | --- |
| **System Design Guide for Software Professionals**, chapter 8, *Design and Implementation of System Components* | API styles and security, the authentication illustration, centralized logging, metrics, alerting, and the trace waterfall |
| **System Design: A Guide to Building Scalable, Reliable, and High-Performance Systems**, chapter 6, *API Design and Microservices Architecture* | REST, GraphQL, gRPC, gateways, discovery, architecture choices, communication patterns, and rate limits |
| **System Design: A Guide to Building Scalable, Reliable, and High-Performance Systems**, chapter 8, *Security in System Design* | OWASP, authentication, authorization, encryption, API/browser controls, database security, and network and infrastructure defenses |

Some technology examples describe products that change over time. The service names, lifecycle notes, documented quotas, and versioned references in this chapter were reviewed on **30 November 2026**. Examples use the study application and synthetic data.

| Source example | Teaching connection |
| --- | --- |
| [Uber](https://www.uber.com/us/en/ride/how-it-works/) and [Google Maps Platform](https://developers.google.com/maps) | A ride request illustrates several API operations, such as finding a nearby ride and showing a route. Google Maps Platform illustrates mapping and routing APIs. |
| [Netflix](https://netflixtechblog.com/) and [Amazon](https://aws.amazon.com/builders-library/) | Large teams can distribute ownership across services. Playback, search, and checkout are examples of separable responsibilities. |
| [Google sign-in](https://developers.google.com/identity/gsi/web) and [Facebook Login](https://developers.facebook.com/docs/facebook-login/) | Examples of provider sign-in. Apply the documented identity and token flow for the provider. |
| [Microsoft 365](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/what-is-single-sign-on) and [Salesforce](https://help.salesforce.com/s/articleView?id=xcloud.sso_about.htm&type=5) | Examples of enterprise SSO settings across applications |
| [Google Drive](https://developers.google.com/workspace/drive/api/guides/api-specific-auth) and [Google Docs sharing](https://support.google.com/docs/answer/2494822) | Drive scopes illustrate delegated access. Document viewer and editor permissions illustrate resource-level rights. |
| [Chase](https://www.chase.com/digital) and [HSBC](https://www.hsbc.com/) | Online banking as a context for the illustrative customer, teller, and administrator roles |
| [GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [X/Twitter](https://docs.x.com/x-api/fundamentals/rate-limits), and [Stripe](https://docs.stripe.com/api/payment_methods/object) | API budgets vary by provider and endpoint. Stripe’s card `last4` field illustrates returning only selected payment information. |

- [Digital identity, tokens, permissions, and audit](Identity-and-Access-Management.md)
- [TLS termination, gateways, and service discovery](Distributed-Systems-Building-Blocks.md)
- [HTTP connection reuse](Networking-Fundamentals-for-System-Design.md#http-connection-reuse-and-the-ai-gateway-example)
- [Distributed cache and freshness](Distributed-Cache.md)
- [Messaging and event-driven workflows](Distributed-Messaging-and-Event-Driven-Architecture.md)
- [Database architecture, failure handling, and storage](Databases-and-Storage.md)
- [AI evaluation and observability](AI-Systems-Design.md#evaluation-and-observability)
