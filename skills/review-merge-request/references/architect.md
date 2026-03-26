# Architect Review Reference

Use this reference as a cross-cutting lens on every review. Read it in depth when the diff changes module boundaries, service contracts, shared abstractions, or distributed workflows.

## What To Inspect

### 1. Cohesion And Boundaries

- The change should reinforce, not blur, module and service ownership.
- Dependency direction should stay consistent with the architecture.
- Shared abstractions should remove duplication without creating a central bottleneck.
- Domain rules should not leak into transport, framework, or infrastructure layers unnecessarily.

### 2. Contract Design And Evolution

- APIs, events, and schemas should evolve without breaking current consumers.
- Versioning, defaults, and compatibility windows should match the deployment model.
- The change should not create hidden coupling through shared data shapes or implicit side effects.

### 3. Data Ownership And Consistency

- There should be a clear owner for writes.
- Cross-service writes, shared mutable tables, or bypassed boundaries are strong warning signs.
- Eventual consistency should be explicit where strict consistency is not feasible.
- Read models, caches, and replicas should not become silent sources of truth.

### 4. Distributed Workflow Safety

- Multi-step workflows need clear failure semantics.
- Commands and events that may be replayed should be idempotent.
- Timeouts, retries, and compensations should be compatible with the business process.
- Synchronous chains should not grow until they become fragile or latency-heavy.

### 5. Scalability And Failure Isolation

- The change should avoid obvious hotspots, central coordinators, or fan-out explosions.
- Failures should stay isolated where possible.
- New dependencies should not turn a local failure into a platform-wide outage.
- Data models and APIs should remain viable as load and team count grow.

### 6. Error Model And Observability

- Error handling should stay consistent across layers and services.
- Failures should be traceable across boundaries.
- The architecture should make the system easier to reason about, not harder.

## Architect Red Flags

- Cyclic dependencies appear across modules or services.
- A service writes directly into another service's data store.
- A contract changes without versioning or compatibility planning.
- An orchestrator gains too much business logic and becomes a fragile hub.
- The change assumes exactly-once delivery without enforcing deduplication.
- Error behavior changes silently between layers or services.

## Scoring Notes

- Deduct `4-6` points for broken boundaries, unsafe contract evolution, or high-blast-radius coupling.
- Deduct `2-4` points for weak failure isolation, unclear ownership, or non-scalable orchestration.
- Deduct `1-3` points for minor pattern drift or design inconsistency with the existing architecture.
