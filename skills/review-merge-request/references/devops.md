# DevOps Review Reference

Load this reference when the diff touches CI/CD, Dockerfiles, container orchestration, Terraform, Helm, Kubernetes manifests, deploy scripts, environment configuration, or runtime operations.

## What To Inspect

### 1. Delivery Safety

- Builds should be reproducible and deterministic enough for the repo's standards.
- Dependency and action versions should be pinned where practical.
- CI gates should still enforce the intended quality bar.
- Artifact creation and promotion should avoid mutable or ambiguous references.

### 2. Runtime Configuration And Secrets

- Secrets must not be committed, echoed, or exposed in logs.
- Environment-specific configuration should remain separated and explicit.
- Runtime permissions should follow least privilege.
- New config should fail safely when missing or invalid.

### 3. Deployment And Rollback Strategy

- The rollout method must match the risk of the change.
- Health checks, readiness, and liveness should align with how the service actually starts and fails.
- Rollback should remain possible.
- Feature flags or phased rollout controls should be used when a full cutover is risky.

### 4. Distributed Rollout Safety

- Database, API, and event changes should be backward compatible across staggered deploys.
- Consumers and producers should tolerate temporary version skew.
- Job schedules, workers, and queues should not multiply work accidentally after deploy.
- Migration order should be safe for multi-instance deployments.

### 5. Reliability, Capacity, And Scale

- Resource requests, limits, autoscaling, and concurrency settings should still make sense.
- Retry, backoff, and dead-letter behavior should exist for asynchronous infrastructure.
- The change should not create an obvious single point of failure.
- Startup, shutdown, and restart behavior should be operationally safe.

### 6. Observability And Operability

- Logging, metrics, traces, and alerts should still cover the changed path.
- Operational ownership should be clear for new services or jobs.
- Dashboards or runbooks are a plus when the change introduces a new runtime responsibility.

## DevOps Red Flags

- Mutable image tags such as `latest` are introduced into deploy paths.
- CI skips important validation without compensating controls.
- Secrets appear in committed files, pipeline variables, or command output.
- A rolling deploy includes a breaking migration with no compatibility window.
- Health probes do not reflect actual service readiness.
- Resource or concurrency settings make duplicate processing, overload, or starvation likely.

## Scoring Notes

- Deduct `4-6` points for secret exposure, unsafe rollout order, or missing rollback and health safety.
- Deduct `2-4` points for weak CI gates, bad defaults, or capacity risks.
- Deduct `1-3` points for pinning gaps, missing telemetry, or operational ambiguity.
