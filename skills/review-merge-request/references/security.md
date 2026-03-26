# Security Review Reference

Use this reference on every review. If the stack is known and a framework-specific security skill is available, use it as supporting context after reading this file.

## What To Inspect

### 1. Trust Boundaries And Threat Surface

- Identify what input is trusted, who can trigger the change, and what systems are affected.
- Pay attention to new entry points, webhook handlers, admin paths, background workers, and external integrations.
- Confirm that trust boundaries are enforced in code, not only in documentation.

### 2. Authentication And Authorization

- Authentication should be explicit for protected operations.
- Authorization must be enforced server-side and as close to the boundary as practical.
- Tenant, user, and role checks should remain consistent on reads and writes.
- Sensitive admin or financial actions need stronger scrutiny.

### 3. Input Handling And Output Safety

- Validate and constrain input.
- Encode or sanitize untrusted output according to the rendering context.
- Watch for SQL injection, command injection, path traversal, SSRF, XSS, insecure deserialization, and unsafe redirects.
- Do not trust identifiers from the client without ownership checks.

### 4. Secrets And Sensitive Data

- Secrets must not be committed, logged, or exposed to clients.
- Sensitive fields should be redacted in logs and errors.
- Cryptographic usage should rely on proven libraries and established patterns.
- Data minimization matters: collect, return, and persist only what is needed.

### 5. Abuse Resistance And Distributed Safety

- State-changing operations should be resistant to replay and duplicate submission.
- Idempotency is part of security for payments, provisioning, invitations, notifications, and any externally retried action.
- Authentication endpoints, webhooks, and expensive operations may require rate limiting, replay protection, or signature verification.
- Background consumers should not amplify a malicious or malformed message into repeated harm.

### 6. Dependencies And Supply Chain

- New dependencies, actions, and container images should be justified and sourced safely.
- Privileged pipeline or runtime changes deserve extra review.
- Watch for wildcard permissions, over-broad IAM, or unsafe defaults.

### 7. Logging, Monitoring, And Auditability

- Security-relevant failures should be visible without leaking internals.
- Audit trails should exist for privileged or high-risk actions when the system needs them.
- Error messages should help operators without helping attackers.

## Security Red Flags

- Missing authorization on a sensitive path.
- Secrets, tokens, or credentials appear in code, config, logs, or the client bundle.
- Untrusted input reaches SQL, shell, HTML, URLs, or filesystem paths without adequate controls.
- Webhook or async processing lacks signature checks, replay protection, or deduplication.
- The change expands permissions or trust without a clear business reason.
- Stack traces or sensitive objects are exposed in client-facing or public responses.

## Scoring Notes

- Deduct `5-7` points for broken authorization, secret exposure, or obvious injection and trust-boundary flaws.
- Deduct `3-5` points for replay and abuse risks, unsafe privilege expansion, or missing verification on external inputs.
- Deduct `1-3` points for weak logging hygiene, missing hardening, or avoidable data exposure.
