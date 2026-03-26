# Backend Review Reference

Load this reference when the diff touches APIs, services, workers, queues, scheduled jobs, database access, or server-side domain logic.

## What To Inspect

### 1. API And Boundary Design

- Validate input at the boundary.
- Response shapes, status codes, and error contracts should stay consistent.
- Contract changes must be backward compatible unless the change explicitly coordinates a breaking rollout.
- Pagination, filtering, and query behavior should remain bounded and predictable.

### 2. Data Integrity And Persistence

- Domain invariants should be enforced in the right layer.
- Transactions, locking, and uniqueness rules must protect against duplicate or partial writes.
- Database queries should avoid obvious N+1 or full-scan regressions.
- Schema and migration changes should preserve compatibility during rollout.

### 3. Distributed-System Safety

- Side-effecting operations must be safe under retries.
- Idempotency matters for writes, payments, provisioning, notifications, and event handling.
- Queue consumers and handlers should tolerate at-least-once delivery.
- External calls need timeouts, clear retry policies, and failure handling.
- Multi-step workflows need compensation, deduplication, or outbox/inbox patterns where appropriate.

### 4. Error Handling And Observability

- Do not swallow exceptions or convert failures into false success responses.
- Logs should be structured and should not leak secrets.
- Correlation IDs, trace propagation, and useful metrics should survive the change where the project supports them.
- Partial failures should be surfaced clearly and handled intentionally.

### 5. Security And Access Control

- Authentication and authorization must be enforced server-side.
- Sensitive actions should be audited or at least logged safely.
- Data access must respect tenant, user, and role boundaries.

### 6. Scalability And Test Coverage

- Look for hotspots in fan-out calls, sequential IO, large payloads, or synchronous orchestration.
- Check whether new code can back up queues, lock tables, or overload dependencies.
- New paths should have tests for negative cases, edge cases, and retry behavior when the repo has that discipline.

## Backend Red Flags

- External side effects occur before the database state is committed without compensation or outbox handling.
- A retried request can create duplicate records or duplicate downstream actions.
- The code catches broad exceptions and returns success anyway.
- Timeout, retry, or dead-letter behavior is missing from an async flow.
- A schema or response change breaks existing consumers.
- Authorization is checked only in an upstream layer and not revalidated at the boundary.

## Scoring Notes

- Deduct `4-6` points for missing idempotency, broken authorization, unsafe transaction ordering, or false-success error handling.
- Deduct `2-4` points for scalability issues, missing negative-path coverage, or contract drift.
- Deduct `1-3` points for inconsistent logging, weak observability, or minor query inefficiencies.
