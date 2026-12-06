# SQS / SNS Mastery Plan (Spring Boot on EKS)

**Goal:** become the person who can design, operate and debug SQS-based flows in production — not just use `@SqsListener`.
**Method:** audit real services first, then a *reduced* lab with deliberate failure experiments, then apply the findings back to production.
**Time:** about 8–10 hours per week (2 h deep block, 3 × 1–2 h build, 1 h notes/review).
**Rule:** every step ends with a one-page note: *what broke, what I learned, what to check in production*.

---

## ⭐ Recommended path (start here)

This document is a menu; the path below is the order to follow. Everything not listed is **Later / on demand**.

| Step | What                                                                                                                | Output                                             | Time        |
|------|---------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|-------------|
| 1    | **Phase 0 audit of your real services** (queues, DLQs, `maxReceiveCount`, visibility timeouts, idempotency, alarms) | Gap list with risk ranking; tickets for the top 3  | 1 afternoon |
| 2    | **Classify each consumer** with the *Idempotency decision guide*                                                    | Table: consumer → duplicate impact → approach      | ~2 h        |
| 3    | **Reduced lab (2 services only):** `order-service` + `payment-worker`, milestones **M1–M6**                         | Working repo; experiments **1–6 and 8** documented | 3–4 weeks   |
| 4    | **Real-AWS check:** re-run experiments 1–6 once on an AWS dev account                                               | Notes on any emulator vs AWS differences           | ~1 day      |
| 5    | **Back to production:** fix top gaps, write the DLQ runbook, write the *SQS consumer standard* (ADR)                | Merged fixes, runbook, ADR                         | 1–2 weeks   |
| 6    | **Game day:** kill a consumer, inject a poison message, slow a dependency                                           | Findings + alarm/recovery fixes                    | ~1 day      |

### How to use this document
Read this section once (~5 min), then do the steps in order. Read each later section only when its step starts — don't read everything first.

| Step | Read this                                                        | Then do                                      |
|------|------------------------------------------------------------------|----------------------------------------------|
| 1    | *Phase 0 — Baseline*                                             | Audit your real services                     |
| 2    | *Idempotency decision guide* (inside the Implementation Project) | Fill in the classification table             |
| 3    | *Phases 1–3* and project milestones **M1–M6**, as you build      | Build the lab; run experiments 1–6 and 8     |
| 4–6  | *Phase 5 — Apply to production*                                  | Real-AWS check, production fixes, game day   |

Skip Phase 4, Spike Handling and [sqs-advanced.md](sqs-advanced.md) until a real need comes up.

**Success after step 6:** your real consumers are idempotent where it matters, every queue has a DLQ with an alarm and a runbook, and the team has one consumer standard.

### Later / on demand (pull in only when a real need appears)
- **Spike & autoscaling (KEDA)** and experiments 13–18 → when you next touch scaling or after a backlog incident
- **SNS fan-out, filter policies, FIFO (M7–M8)** → when a real flow needs them
- **Observability/tracing (M9), Terraform (M11)** → when you standardize across services
- **Lambda variant (M12)** → when you change a Lambda consumer
- **[Advanced Track](sqs-advanced.md)** (saga, multi-region, CDC, tool choice) → driven by real design work

### Scope guard
- Max **2 services** in the lab until step 3 is done.
- Max **one** phase in progress at a time.
- If a topic produces no finding or decision, drop it.
- Don't run this at full intensity alongside DDIA and the reading list; pick the main track each week.

> **Verify before relying:** limits and parameter names (SQS quotas, KEDA scaler options, Spring Cloud AWS properties, Lambda guidance) change over time. Check them against the current AWS/KEDA/Spring docs when you reach that step.

---

## Reference: full plan
The sections below are the detailed reference. Use them to execute the steps above.

### Phase order and rough sizing (if you do everything)
- Phases 0–4 + core project (M1–M12): roughly 6–8 weeks
- Spike/autoscaling: +1–2 weeks
- Advanced track ([sqs-advanced.md](sqs-advanced.md)): ongoing

### Where things are
Phases and the project come first; the **failure-experiment tables (1–12 and 13–18)** and **Spike Handling** follow the project. The Advanced Track lives in [sqs-advanced.md](sqs-advanced.md). Milestones reference experiments by number. **Phase 5 starts early:** audit each pattern in production right after you learn it.

---

## Phase 0 — Baseline (before building, ~2 h)
Write down, from memory, how your current services use SQS/SNS. This is your "before" snapshot.

- [ ] List queues, DLQs, `maxReceiveCount`, visibility timeouts, retention, and who consumes them
- [ ] Note current retry behavior, error handling, and whether consumers are idempotent
- [ ] Note existing alarms (queue depth, age of oldest message, DLQ count)
- [ ] Read 2–3 sources only (AWS SQS developer guide on visibility timeout, DLQs, FIFO; plus *Message Queues in System Design* and *Common Problems in Message Queues* from README section 3)

**Output:** a short "current state + suspected gaps" note. Use it to prioritize the experiments below.

---

## Phase 1 — Core semantics
**Build:** Spring Boot service + Postgres + AWS emulator (Floci/MiniStack) for SQS/SNS. Producer sends order events; a consumer processes them.

Learn by testing each behavior, not by reading:

- [ ] **At-least-once delivery:** force a duplicate (kill the consumer after processing, before delete) and observe the redelivery
- [ ] **Visibility timeout:** set it shorter than processing time; observe double-processing. Then fix it (right timeout, extending visibility)
- [ ] **Long polling vs short polling:** compare empty receives and latency/cost
- [ ] **Batching:** send/receive/delete in batches; handle partial batch failures
- [ ] **Message attributes vs body**, size limit (256 KB) and the S3 pointer pattern for large payloads
- [ ] **Delay queues / per-message delay** and message retention
- [ ] **SQS basics to confirm in the docs:** max messages per receive (10), long-poll wait (up to 20 s), max visibility timeout, retention range, message size limit, in-flight limits, and `ChangeMessageVisibility`

**Questions you must be able to answer:** Why can the same message be processed twice? What exactly happens to a message when the consumer throws? What happens if processing takes longer than the visibility timeout?

---

## Phase 2 — Failure handling
**Build on the same project.**

- [ ] **DLQ + `maxReceiveCount`:** send a poison message and watch it land in the DLQ
- [ ] **DLQ configuration details:** DLQ type must match the source (standard/FIFO); DLQ retention should be longer than the source queue's (the original enqueue timestamp is kept); alarm on DLQ depth > 0
- [ ] **Redrive:** DLQ-to-source redrive; build a safe runbook (inspect, fix, redrive, verify)
- [ ] **Retry strategy:** immediate retry vs backoff. SQS has no native backoff — implement it by changing visibility timeout per attempt, or with a delay/retry queue
- [ ] **Poison message handling:** distinguish retryable (timeouts, 5xx) from non-retryable (validation) errors and route accordingly
- [ ] **Idempotent consumer:** choose the approach per consumer (see *Idempotency decision guide* below); test duplicate deliveries and concurrent consumers
- [ ] **Graceful shutdown:** stop polling, finish in-flight messages, then exit (critical on EKS — pod termination/SIGTERM)

**Questions:** How do you make a consumer safe to run twice? How do you replay a DLQ without causing a second incident? What is your retry budget before dead-lettering?

---

## Phase 3 — Reliable publishing & fan-out
- [ ] **Transactional outbox:** write the order and an outbox row in one DB transaction; a publisher sends to SNS/SQS. Test: crash between DB commit and publish — nothing is lost
- [ ] **Outbox publisher correctness:** polling vs CDC, ordering, duplicate publishes (must be tolerated by consumers), cleanup of sent rows
- [ ] **SNS → SQS fanout:** multiple queues subscribed to a topic; raw message delivery; **filter policies**; per-subscriber DLQs
- [ ] **FIFO queues:** message group ID (ordering scope), deduplication ID, throughput limits, effect of a poison message blocking a group
- [ ] **Standard vs FIFO decision:** write a decision note for when each is worth it (cost, throughput, ordering needs)
- [ ] **Message contract:** schema, versioning, backward-compatible changes, correlation IDs in message attributes

**Questions:** What guarantees does "exactly once" really give with FIFO? Where does ordering break? How do you evolve a message schema without breaking consumers?

---

## Phase 4 — Scaling, Lambda & operations
- [ ] **Scaling on EKS:** scale the **consumer pods** (not SQS, which scales itself) on queue depth/age (KEDA or custom metrics) instead of CPU; set concurrency per pod and verify throughput limits — details in *Spike Handling & Autoscaling* below
- [ ] **Backpressure:** what happens when downstream (DB, API) is slow? Limit concurrency, avoid draining the queue into a failing dependency
- [ ] **Lambda + SQS:** batch size, batch window, `ReportBatchItemFailures`, event-source concurrency limit, and Lambda timeout vs visibility timeout (set visibility ≥ 6× function timeout)
- [ ] **Observability:** metrics (`ApproximateNumberOfMessagesVisible`, `ApproximateAgeOfOldestMessage`, `NumberOfMessagesReceived`, DLQ depth), alarms, logs with message ID and correlation ID, tracing across SNS/SQS hops (OpenTelemetry)
- [ ] **Security:** least-privilege IAM (IRSA / Pod Identity), encryption at rest (SSE-KMS), queue policies, SNS→SQS permissions
- [ ] **Cost:** polling costs, batching, retention, KMS call costs
- [ ] **Infrastructure as code:** reuse and extend `terraform\aws\s3-sqs-integration` to define queue, DLQ, topic, subscriptions and alarms

---

## Phase 5 — Apply to production (start early, keep going)
Convert learning into real impact. This phase is what makes you a better engineer, not a better tutorial reader.

- [ ] Audit every production queue against a checklist: DLQ present, sensible `maxReceiveCount`, visibility timeout vs processing time, idempotent consumer, alarms on age and DLQ, least-privilege IAM, graceful shutdown
- [ ] Create tickets for each gap, ranked by risk
- [ ] Write a DLQ redrive runbook and run a drill with the team
- [ ] Add a short "SQS consumer standard" (ADR) for the team: idempotency, retries, error classification, metrics, naming
- [ ] Consider a shared starter/library for the standard patterns, if repeated across services
- [ ] Run one game day: kill a consumer, inject a poison message, make a dependency slow — verify alerts and recovery
- [ ] Present findings to the team (design-review style)

---

## Implementation Project — Order Processing with Spring Boot

A small but production-shaped system. Build it incrementally alongside the phases above; every experiment below runs against it.

### Architecture
```
Client → order-service (REST) ──┬─> Postgres (orders + outbox + processed_messages)
                                │
                    outbox publisher (scheduled)
                                │
                                v
                       SNS topic: order-events
                      ┌─────────┼──────────┐
                      v         v          v
            SQS: payment-q  SQS: inventory-q  SQS: notification-q   (each with its own DLQ)
                      │         │          │
              payment-worker  inventory-worker  notification-worker  (Spring Boot consumers)
```
Start with order-service + one consumer (payment-worker); add the others in Phase 3.

### Stack
- Java 21, Spring Boot 3.x, Maven or Gradle
- Spring Cloud AWS (`@SqsListener`) and AWS SDK v2 for SNS/SQS
- PostgreSQL + Flyway migrations, Spring Data JPA (or JDBC for the outbox publisher)
- An AWS emulator via Docker Compose for SNS/SQS (**Floci** preferred; **MiniStack** as alternative — keep the endpoint configurable so you can switch); Testcontainers for integration tests (`testcontainers-floci` / `testcontainers-ministack`)
- **Fidelity check:** emulators may differ from real AWS on edge cases (visibility timeout, redrive, FIFO, `ApproximateReceiveCount`, metrics). Re-run the key experiments (1–6, 9, 11) once against a real AWS dev account before trusting the conclusions.
- Micrometer + Actuator for metrics and health; OpenTelemetry for tracing (Phase 4)
- Terraform (reuse `terraform\aws\s3-sqs-integration`) for queues, DLQs, topic, subscriptions

### Suggested repo layout
```
sqs-order-platform/
  docker-compose.yml        # postgres, aws emulator (floci/ministack)
  infra/                    # terraform or emulator init scripts
  order-service/            # REST API + outbox + publisher
  payment-worker/           # SQS consumer (idempotent)
  inventory-worker/         # added in Phase 3
  notification-worker/      # added in Phase 3
  common-events/            # event schemas / DTOs, versioned
  docs/                     # experiment notes, ADRs, runbook
```

### Data model
- `orders(id, customer_id, status, total, created_at)`
- `outbox(id, aggregate_id, event_type, payload, headers, created_at, published_at NULL)` — index on `published_at IS NULL`
- `processed_messages(message_id, consumer, processed_at)` with a **unique constraint on (message_id, consumer)**

### Event contract
- Envelope: `eventId` (UUID), `eventType`, `eventVersion`, `occurredAt`, `correlationId`, `payload`
- `eventId` is the idempotency key
- Only backward-compatible changes (add optional fields); bump `eventVersion` otherwise

### Milestones (map to phases)
| #   | Milestone                                                                                    | Done when                                                                   |
|-----|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| M1  | order-service creates orders; publishes directly to SQS; payment-worker consumes             | Happy path works end to end locally (Phase 1)                               |
| M2  | Visibility timeout, long polling, batching, and delete-after-success understood              | Experiments 1–2 written up                                                  |
| M3  | DLQ, `maxReceiveCount`, retry with backoff, error classification                             | Experiments 3–4 written up; redrive runbook drafted (Phase 2)               |
| M4  | Idempotent consumer using `processed_messages`                                               | Duplicate and concurrent deliveries produce one effect                      |
| M5  | Graceful shutdown in consumers                                                               | Experiment 8 passes; no lost or half-processed messages                     |
| M6  | Transactional outbox + publisher (replace direct publishing)                                 | Experiments 5–6 pass (Phase 3)                                              |
| M7  | SNS fanout to 3 queues with filter policies and per-queue DLQs                               | Each worker receives only its events                                        |
| M8  | FIFO variant for one flow (e.g. payment per order, group ID = orderId)                       | Experiment 9 written up                                                     |
| M9  | Metrics, alarms, tracing across hops                                                         | Dashboard shows depth, age, DLQ count; trace spans the whole flow (Phase 4) |
| M10 | Autoscaling on queue depth (KEDA) in a local/dev Kubernetes cluster (optional if no cluster) | Experiments 7, 10 and 13–18 written up                                      |
| M11 | Terraform for all queues/topics/alarms                                                       | Environment recreated from code                                             |
| M12 | Lambda consumer variant for one queue (partial batch failures, visibility vs timeout)        | Experiment 11 written up; compare with the pod-based consumer               |

### Idempotency decision guide
The `processed_messages` table is the learning default (M4), not a rule for every consumer. Choose per consumer by asking: *what is the cost of a duplicate, and of a lost message?*

| Situation                                                 | Approach                                                                                       |
|-----------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Harmful if repeated (payments, orders, stock)             | DB in the **same transaction**: unique constraint, conditional update, or `processed_messages` |
| Naturally idempotent (set status, upsert by key)          | No tracking needed                                                                             |
| State machine transition                                  | `UPDATE ... WHERE status='PENDING'` (0 rows = duplicate)                                       |
| Minor nuisance if repeated (notifications, cache refresh) | Redis `SET NX EX` or accept duplicates                                                         |
| External side effect (email, third-party API)             | Pass an idempotency key to that system                                                         |

Redis caveats: no shared transaction with your DB (mark-first can lose work on crash, process-first can duplicate), keys can be lost on failover/eviction, and the TTL must exceed the maximum redelivery window. A hybrid (Redis as a fast filter + DB unique constraint as the final guard) also works. Clean up old `processed_messages` rows.

**Exercise:** classify every consumer in Phase 0 with this table and record the result in an ADR.

### Key implementation details
- **Consumer acknowledgement:** use manual or on-success acknowledgement; confirm the message is deleted only after the DB transaction commits.
- **Idempotency:** insert into `processed_messages` and apply the business change in the **same transaction**; a unique-violation means "already processed, ack and skip".
- **Error classification:** throw a non-retryable exception type for validation/business errors (send to DLQ quickly), and let transient errors retry.
- **Backoff:** change the message visibility timeout based on `ApproximateReceiveCount` (e.g. 10s, 30s, 2m…), or use a delay/retry queue.
- **Outbox publisher:** poll unpublished rows in small batches with `FOR UPDATE SKIP LOCKED`, publish, then mark `published_at`. Duplicate publishes are possible, so consumers must stay idempotent.
- **Concurrency limits:** set max concurrent messages per listener and tie it to downstream capacity.
- **Graceful shutdown:** `server.shutdown=graceful`, a sensible `spring.lifecycle.timeout-per-shutdown-phase`, and stop the listener container before closing the DB pool. In Kubernetes, align `terminationGracePeriodSeconds` with the visibility timeout and processing time.
- **Observability:** put `eventId`/`correlationId` in the logging MDC; expose custom metrics for processed, failed, retried and dead-lettered messages.
- **Config:** externalize queue names, timeouts, and concurrency in `application.yml`; use emulator endpoint overrides in a `local` profile only.

### Testing strategy
- **Unit:** idempotency logic, error classification, backoff calculation
- **Integration (Testcontainers: Postgres + AWS emulator):**
  - happy path: order → outbox → SNS → SQS → worker → DB effect
  - duplicate message produces a single effect
  - poison message ends in the DLQ after `maxReceiveCount`
  - crash after DB commit but before publish: the outbox publisher still delivers
- **Chaos/failure scripts:** the 18 experiments (checklist and spike tables), scripted where possible so you can re-run them
- **Load test (k6 or a simple producer):** backlog spike to verify autoscaling and alarms

### Deliverables from the project
- Working repo with `docker-compose up` bringing the full system up locally
- `docs/experiments.md` (one entry per experiment: setup, observed behavior, fix)
- `docs/runbook-dlq.md` (inspect, fix, redrive, verify)
- ADRs: standard vs FIFO, retry/backoff approach, idempotency approach
- A reusable "consumer template" you can port into real services

---

## Spike Handling & Autoscaling (SQS consumers on EKS)

### How load is distributed
- SQS is a **pull** queue. Each consumer polls and receives messages; a received message becomes invisible to others for the visibility timeout. There is no load balancer — **competing consumers** share the queue naturally, and faster consumers pull more.
- Standard queues: any pod can get any message (no ordering). FIFO: messages in the same group go to one consumer at a time, so **parallelism = number of active message groups**.
- Total throughput ≈ pods × concurrent messages per pod ÷ processing time.

### What happens in a sudden spike
1. Queue depth and the age of the oldest message rise; the queue absorbs the burst (that is its job).
2. Existing pods keep working at their capacity.
3. The autoscaler adds pods until backlog drains. Scaling is **not instant** (metric delay + pod start + JVM warm-up), so the queue is the buffer.
4. Watch downstream: more consumers can overwhelm the DB or APIs.

### Scaling approach
- [ ] Do **not** scale on CPU alone — consumers can be idle on I/O while the backlog grows.
- [ ] Scale on **backlog per pod** with KEDA's `aws-sqs-queue` scaler (`queueLength` = target messages per pod; use visible + in-flight) or on age of oldest message.
- [ ] Set `minReplicaCount` (avoid cold start), `maxReplicaCount` (protect downstream), `pollingInterval`, and `cooldownPeriod`; allow scale-to-zero only if cold start is acceptable.
- [ ] Use IRSA/Pod Identity so KEDA and pods can read queue attributes.
- [ ] Ensure the cluster can add nodes (Karpenter/Cluster Autoscaler) — pending pods are a common hidden bottleneck.
- [ ] Reduce start time: readiness only after the listener is ready, tuned JVM flags, CDS/AOT or warmed images; consider a small buffer of warm pods.

### Protecting the system
- [ ] **Concurrency cap per pod** (e.g. max concurrent messages) sized to downstream capacity; `maxReplicas × concurrency` must not exceed what the DB/API can handle.
- [ ] **Backpressure:** if the dependency is slow, stop polling (circuit breaker) instead of draining the queue into failures.
- [ ] **Visibility timeout** longer than worst-case processing under load, otherwise a backlog causes redelivery and **duplicate work that makes the spike worse**.
- [ ] **Retry with backoff + jitter**, so retries don't create a second spike.
- [ ] **Priority isolation:** separate queues/consumers for critical vs bulk traffic, so a bulk spike doesn't delay important messages.
- [ ] **Per-tenant isolation or throttling** for hot tenants.
- [ ] **Producer side:** rate-limit or batch publishers; check Lambda/SNS fan-out amplification (one message becoming N).
- [ ] **Alarms:** backlog age, queue depth, DLQ count, max-replicas reached, pod pending time.

### Experiments (add to the checklist)
| #  | Experiment                                    | What you learn                       |
|----|-----------------------------------------------|--------------------------------------|
| 13 | Push 50,000 messages in one minute            | Drain time, scaling lag, bottlenecks |
| 14 | Same, with `maxReplicas` too high for the DB  | Downstream saturation                |
| 15 | Same, with visibility timeout too short       | Duplicate storm under load           |
| 16 | Scale-from-zero vs `minReplicas=2`            | Cold-start impact on latency         |
| 17 | Pods pending (no node capacity)               | Node autoscaling as hidden limit     |
| 18 | Bulk and critical traffic on one queue vs two | Priority isolation                   |

### Back-of-the-envelope drill
Given: 20,000 messages, 200 ms per message, 10 concurrent per pod, target drain in 5 minutes.
Per pod ≈ 10 ÷ 0.2 s = 50 msg/s. Needed ≈ 20,000 ÷ 300 s ≈ 67 msg/s, so about **2 pods** in steady state. Real limits: scaling lag, DB capacity, and the visibility timeout.

---

## Failure-experiment checklist (the heart of the plan)
Run each, write down the observed behavior and the fix:

| #  | Experiment                                              | What you learn                                 |
|----|---------------------------------------------------------|------------------------------------------------|
| 1  | Kill consumer after processing, before delete           | Duplicate delivery, need for idempotency       |
| 2  | Processing time > visibility timeout                    | Double-processing, timeout tuning              |
| 3  | Poison message                                          | DLQ flow, retry budget                         |
| 4  | Redrive DLQ after a bug fix                             | Safe replay                                    |
| 5  | Crash between DB commit and publish                     | Outbox necessity                               |
| 6  | Duplicate publish from the outbox                       | Consumer dedup                                 |
| 7  | Slow downstream dependency                              | Backpressure, concurrency limits               |
| 8  | Pod receives SIGTERM mid-batch                          | Graceful shutdown                              |
| 9  | Poison message in a FIFO group                          | Head-of-line blocking                          |
| 10 | Queue backlog spike                                     | Autoscaling and alert behaviour                |
| 11 | Lambda timeout shorter than the message processing time | Batch failure handling and visibility settings |
| 12 | Schema change in producer                               | Contract compatibility                         |

---

## Resources (keep it short)
- AWS SQS Developer Guide: visibility timeout, DLQs, FIFO, long polling, best practices
- AWS SNS Developer Guide: SQS subscriptions, filter policies
- AWS Lambda docs: SQS event source mapping, partial batch response
- DDIA: Ch. 11 (Stream Processing / messaging) and Ch. 7 (Transactions, for outbox reasoning)
- README section 3 articles: *Message Queues in System Design*, *Common Problems in Message Queues*, *Message Deduplication System*

## Definition of done

**Core (steps 1–6 of the recommended path):**
- [ ] Phase 0 audit done and tickets created for the top gaps
- [ ] Every production consumer classified with the idempotency decision guide
- [ ] Lab with outbox, idempotent consumer, DLQ/redrive and graceful shutdown; experiments 1–6 and 8 documented
- [ ] Key experiments re-checked once on real AWS
- [ ] Team standard (ADR) and DLQ runbook written; one game day run
- [ ] You can explain, without notes, delivery guarantees, visibility timeout, DLQ strategy and outbox trade-offs

**Extended (only if pursued):**
- [ ] All 18 experiments (1–12 and 13–18) run and documented
- [ ] Spike drill completed: you can compute pod count and drain time for a backlog and explain what limits it
- [ ] Fan-out, FIFO, Lambda variant and observability milestones done
