# SQS Advanced Track — Distributed Systems & Architecture

Companion to [sqs-plan.md](sqs-plan.md). Do this after M12, or interleave with real design work.


Each item builds on the project; do it as an extension or a written design exercise.

### A. Delivery guarantees & correctness
- [ ] **"Exactly-once" is a myth:** write a one-page explanation of at-least-once + idempotency = effectively-once, and where FIFO dedup (5-minute window) does and doesn't help
- [ ] **Idempotency at scale:** idempotency keys with TTL, dedup store choice (Postgres vs Redis vs DynamoDB conditional writes), and what happens when the dedup store is down
- [ ] **Inbox pattern:** the consumer-side counterpart to the outbox
- [ ] **Ordering:** where it's guaranteed (FIFO group), where it isn't, and designing consumers that tolerate reordering (version numbers, last-write-wins, state machines)

### B. Distributed transactions
- [ ] **Saga (orchestration vs choreography):** extend the order flow to order → payment → inventory, with compensations (refund, release stock)
- [ ] **Failure design:** what happens if a compensation itself fails; timeouts and stuck sagas; a saga state table with a sweeper
- [ ] **Why not 2PC** across SQS and a DB, and when a saga is the wrong tool

### C. Data & consistency
- [ ] **Eventual consistency:** read-your-writes problems after async flows; UX and API design for "pending" states
- [ ] **CDC (Debezium) vs polling outbox:** trade-offs in latency, ops load, and ordering
- [ ] **Event schema governance:** versioning, compatibility rules, schema registry options, consumer-driven contract tests (Pact)
- [ ] **Event-carried state vs notification events,** and when to use event sourcing (and when not to)

### D. Resilience & flow control
- [ ] **Retry storms and thundering herds:** backoff with jitter, retry budgets
- [ ] **Backpressure and load shedding:** protecting downstream systems; priority queues (separate queues per priority)
- [ ] **Circuit breakers around consumer dependencies** (Resilience4j) and how they interact with visibility timeouts
- [ ] **Poison-message and hot-tenant isolation:** per-tenant queues or throttling so one tenant can't starve others
- [ ] **Bulkheads:** separate queues and consumer pools per workload

### E. Scale & multi-region
- [ ] **Throughput limits:** standard vs FIFO (and high-throughput FIFO), and when you must shard queues
- [ ] **Multi-region/DR:** what SQS does and doesn't replicate; designing for region failure (dual publishing, SNS cross-region, replay from the source of truth)
- [ ] **Capacity & cost modeling:** messages/sec, payload size, polling cost, KMS cost, consumer sizing

### F. Operations at organization level
- [ ] **SLOs for async flows:** end-to-end latency (event age), success rate, DLQ rate; burn-rate alerts
- [ ] **Distributed tracing across async hops** (propagate trace context in message attributes)
- [ ] **Replay and audit:** archiving events to S3, replaying safely
- [ ] **Platform thinking:** a shared consumer library/template, naming and tagging standards, queue ownership and on-call

### G. Choosing the right tool
- [ ] **SQS vs SNS vs EventBridge vs Kinesis vs Kafka (MSK) vs RabbitMQ:** write a decision matrix (ordering, replay, fanout, throughput, ops cost, team skills)
- [ ] **Queue vs log:** why Kafka-style logs (replay, consumer groups) change the design; DDIA Ch. 11
- [ ] **Step Functions vs sagas in code:** when orchestration as a service wins

### Advanced deliverables
- [ ] A saga-based order flow with compensations and a failure test
- [ ] An ADR: SQS vs Kafka/EventBridge for your organization
- [ ] A design doc: "Multi-region failover for our order flow" (trade-offs, RPO/RTO)
- [ ] A one-page "async flow SLO" definition with alerts for one production flow

### Suggested sources (few, deep)
- DDIA Ch. 7, 9, 11 (transactions, consensus, stream processing)
- AWS Builders' Library: *Timeouts, retries and backoff with jitter*; *Avoiding insurmountable queue backlogs*; *Making retries safe with idempotent APIs*
- microservices.io: Saga, Transactional Outbox, Idempotent Consumer
- *Release It!* (Nygard) for stability patterns

