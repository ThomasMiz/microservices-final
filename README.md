# CHotel | Distributed Hotel Management Platform

A polyglot hotel-management system built as six independently deployable microservices. It combines synchronous REST APIs, asynchronous event-driven workflows, compensating transactions, end-to-end delivery pipelines, and Kubernetes infrastructure on AWS.

CHotel was the final group project for the **Microservice Architectures** course (73.40) at ITBA, developed from September to December 2025 by a team of four, and graded 10/10. The goal was not simply to split a CRUD application into services; we designed bounded contexts with Domain-Driven Design and Event Storming, made them communicate across boundaries, and used GitLab CI/CD pipelines to automate their delivery to a Kubernetes cluster running on AWS EC2.

> [!NOTE]
> **This is an archived project.** It was originally developed in nine private GitLab repositories, and this repository consolidates a final snapshot of each. The pipelines ran on GitLab and the AWS resources lived in an AWS Academy lab account, all of which has since been torn down. The pipelines and deployment configuration are kept for reference and won't run as-is.

## What makes this project interesting

- **Technologically diverse:** the team deliberately used a different stack for almost every service. The microservices are written in Rust, Java (Micronaut and Quarkus), Go and Python, with TypeScript for the end-to-end tests, and use PostgreSQL, MongoDB, Redis and Kafka.
- **Real distributed workflows:** REST is used where an immediate decision is needed; Kafka and Redis Streams decouple lifecycle updates and long-running work.
- **Business consistency without a shared database:** the Room Service flow is orchestrated as a distributed transaction with explicit confirmation, cancellation, and compensation paths.
- **Delivery as part of the system:** every service has its own GitLab CI/CD pipeline, Helm chart, isolated Kubernetes namespaces, staging deployment, E2E test gate, and production promotion.
- **Designed to be observable:** OpenTelemetry traces, metrics, and structured logs are collected centrally in OpenObserve, including context propagated through asynchronous messaging.

## System at a glance

```mermaid
flowchart LR
    UI[Hotel staff / guest UI] --> ING[Traefik ingress]
    ING --> R[Reservations]
    ING --> L[Lobby]
    ING --> RS[Room Service]
    ING --> C[Cleaning]
    ING --> K[Kitchen]
    ING --> B[Billing]

    R -->|REST: billing folder & tickets| B
    L -->|REST: reservation & payment checks| R
    L -->|REST: reservation & payment checks| B
    RS -->|REST: validate stay / create ticket| R
    RS -->|REST: create / cancel ticket| B

    L -->|check-in / check-out events| KAFKA[(Kafka)]
    KAFKA --> C
    RS <-->|commands & outcomes| STREAMS[(Redis Streams)]
    STREAMS <-->|commands & outcomes| K

    OTEL[OpenTelemetry Collector] -. traces, metrics, logs .-> OO[OpenObserve]
```

Each service owns its data. PostgreSQL backs transactional domains, MongoDB supports Lobby's document-oriented workflow, and Redis supports both Kitchen state and the Room Service messaging streams. Services never read each other's databases.

## Bounded contexts and services

| Service | Responsibility | Tech stack | Key integrations |
| --- | --- | --- | --- |
| **Reservations** | Room inventory, availability, and the reservation lifecycle. | Java, Micronaut, PostgreSQL | Creates the billing folder associated with a stay; queried by Lobby and Room Service. |
| **Billing** | Ticket folders, individual charges, payment state, and outstanding-balance checks. | Rust, Axum, PostgreSQL | Synchronous API consumed by Reservations, Lobby, Cleaning, and Room Service. |
| **Lobby** | Check-in and check-out workflows, including reservation and payment validation. | Python, FastAPI, MongoDB | Calls Reservations and Billing; publishes room-lifecycle events. |
| **Cleaning** | Room occupancy, cleaning work, staff workflow, and damage reporting. | Java, Micronaut, PostgreSQL | Consumes `check-in` and `check-out` Kafka events; can create damage charges through Billing. |
| **Room Service** | Menu, guest orders, order state, and the distributed order workflow. | Go, Gin, PostgreSQL + Redis Streams | Orchestrates Reservations, Billing, and Kitchen. |
| **Kitchen** | Kitchen work queue, preparation state, and ingredient stock validation. | Java, Quarkus, Redis | Consumes and emits Room Service workflow messages through Redis Streams. |

## Event Storming

The bounded contexts came out of Event Storming sessions, which mapped each business flow as a timeline of commands, domain events, policies and the external services involved. Two of the resulting boards are shown below (the original sticky notes are in Spanish; click an image to view it at full size).

**Lobby context: check-in and check-out.** The Lobby verifies the guest's reservation and charges any unpaid check-in ticket through Billing ("Servicio Cobranzas"); a successful check-in announces that the room is occupied and schedules its cleaning. At check-out, every pending ticket for the stay must be paid before the room is announced as released and sent for cleaning.

<p align="center">
  <a href="readme/event-storming-lobby.png"><img src="readme/event-storming-lobby.png" alt="Event Storming board for the Lobby context, covering check-in and check-out" width="850"></a>
</p>

**Room service context: placing an order.** A guest places an order, the Kitchen is notified, and the order either completes or is cancelled with the guest informed of the problem. This board is from the initial modeling; in the final implementation, the Billing ticket is created before the Kitchen starts preparing the order, as described in the next section.

<p align="center">
  <a href="readme/event-storming-roomservice.png"><img src="readme/event-storming-roomservice.png" alt="Event Storming board for the Room Service context, covering a guest's food order" width="850"></a>
</p>

## Distributed transaction: a room-service order

The room-service order demonstrates the architectural trade-off at the center of the project. A conventional database transaction cannot atomically span Room Service, Kitchen, and Billing, so **Room Service acts as the orchestrator** and preserves business consistency with state transitions and compensating operations.

1. A guest creates an order. Room Service validates the stay and persists the pending order.
2. It sends an order command through a queue. Kitchen validates the menu and available stock, then accepts or rejects the request.
3. After Kitchen accepts, Room Service creates the corresponding charge in the reservation's Billing folder through Billing's REST API.
4. On success, Room Service publishes confirmation and Kitchen begins preparation. Kitchen later emits preparation/completion outcomes asynchronously.
5. If a dependency rejects or fails the operation, the orchestrator marks the order as cancelled. If a billing ticket was already created, it explicitly cancels that ticket; the reservation's billing folder is retained because it belongs to the stay, not to the order.

This is a saga-style, orchestrated distributed transaction rather than a cross-service ACID transaction. It makes the failure handling visible in the domain model: `pending`, `preparing`, `completed`, and `cancelled` are meaningful business states, not incidental implementation details.

The other event-driven workflow is room occupancy: Lobby publishes `check-in` and `check-out` events to Kafka, and Cleaning consumes them to keep its local view and cleaning schedule up to date. Trace context is propagated with the events so an operator can follow the work across service boundaries.

## Deployment and delivery pipeline

The project used a **multi-repository** setup because every service has a different toolchain and release lifecycle. The same deployment shape is repeated across services while leaving each pipeline free to run its native build and test steps.

```mermaid
flowchart LR
    A[Commit / merge to main] --> B[Build, unit tests and lint where relevant]
    B --> C[Push image to GitLab Container Registry]
    C --> D[Deploy Helm release to staging via GitLab Agent]
    D --> E[Run downstream E2E scenarios]
    E -->|passing| F{Manual production approval}
    F --> G[Deploy Helm release to production]
```

- GitLab Agents provide the CI jobs with controlled access to the Kubernetes clusters; the pipeline runs `kubectl` and `helm` through the agent rather than exposing cluster credentials to every repository.
- Staging and production are separate clusters, each connected to GitLab through its own agent: a self-hosted k3s cluster for staging, and the self-managed cluster on AWS EC2 for production. In both, every microservice is deployed to its own namespace.
- Every service pipeline also includes GitLab's SAST and Secret Detection scans.
- A service change automatically deploys to staging and triggers the dedicated downstream E2E test repository. Production deployment is deliberately a manual approval after those tests pass.
- Helm charts package the Deployments, Services, Ingress routes, resource configuration, and environment-specific dependency URLs for each service.

## Infrastructure and observability

The production cluster is self-managed rather than running on EKS: Terraform provisions the EC2 instances, and setup scripts install Kubernetes on them with kubeadm and CRI-O. The Terraform and cluster scripts are based on a guide provided by the course, written by Franco Rupnik; the team extended them to assign an IAM role to the instances and to host the frontend in an S3 bucket (see [`shared-infrastructure/ec2-deploy`](shared-infrastructure/ec2-deploy)). Since AWS doesn't manage this cluster, integrations such as EBS volumes and the Application Load Balancer had to be installed and configured on it directly.

The shared-infrastructure repository then deploys the platform components as Helm releases:

- PostgreSQL, MongoDB, Redis, and Kafka
- Traefik ingress controller, exposed through an AWS Application Load Balancer
- AWS EBS CSI driver and a gp3-backed StorageClass for persistent workloads
- OpenTelemetry Collector and OpenObserve for traces, metrics, and structured logs

The architecture intentionally treats observability as a first-class platform concern. Services export telemetry through OTLP to the Collector, which forwards it to OpenObserve. That makes a cross-service request diagnosable from one trace instead of a hunt through six unrelated log streams.

<p align="center">
  <img src="readme/reservations-trace.png" alt="Distributed trace for a Reservations request in OpenObserve" width="850">
</p>

<p align="center">
  <img src="readme/aws-infra.png" alt="AWS infrastructure overview" width="850">
</p>

## Challenges

- **Tracing across five frameworks:** Rust (Axum), Go (Gin), Python (FastAPI), Micronaut and Quarkus each needed their own OpenTelemetry setup, and trace context had to be carried through Kafka and Redis Streams so that asynchronous work appears in the same trace as the request that caused it.
- **The distributed transaction:** designing the room-service order flow so that every failure, whether a Kitchen rejection, a Billing error or a failed preparation, leaves Room Service, Kitchen and Billing in a consistent state.
- **AWS on a self-managed cluster:** getting persistent storage (EBS CSI driver) and ingress through an Application Load Balancer to work on a kubeadm cluster, within the permissions of an AWS Academy lab account.
- **Pipelines for six toolchains:** keeping one deployment shape (staging, E2E gate, manual promotion to production) across Rust, Java, Go and Python builds.

## Final demonstration

For the final presentation, the team deployed the whole system live, starting from an empty cluster. After `terraform apply` created the infrastructure and the GitLab Agent was installed on the cluster, the pipelines deployed the shared infrastructure and then every microservice. The team then walked through the business flows from the frontend and followed a room-service order across services in its distributed trace in OpenObserve.

## Repository map

| Directory | Contents |
| --- | --- |
| `microservice-billing` | Rust/Axum billing API and Helm release. |
| `microservice-cleaning` | Micronaut cleaning workflow and Kafka consumer. |
| `microservice-reservations` | Micronaut reservations and availability domain. |
| `microservice-kitchen` | Quarkus kitchen and Redis-backed order processing. |
| `microservice-lobby` | FastAPI check-in/check-out service and Kafka producer. |
| `microservice-roomservice` | Go room-service domain, order orchestrator, and Redis Streams integration. |
| `shared-infrastructure` | Terraform, Helm charts, ingress, storage, messaging, databases, and observability stack. |
| `end-2-end-tests` | Bun/TypeScript scenarios that validate reservation, room-service, and cleaning flows. |
| `chotel-front` | Minimal static frontend used for the project demo. |

## End-to-end tests

The E2E test suite validates business flows against the staging environment rather than testing services in isolation. Representative scenarios include:

- Creating and confirming a reservation while preventing double-booking;
- Checking a guest in and out, then verifying the resulting Kafka lifecycle events and cleaning work;
- Creating a room-service order, asserting Kitchen messaging and Billing ticket creation, completing the order, and checking out.

## Team

- Santiago Ballerini
- Juan Ignacio Causse
- Guido De Caro
- Thomas Mizrahi