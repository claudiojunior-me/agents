---
name: review-merge-request
description: Comprehensive merge request / pull request / commit-range review across Frontend, Backend, DevOps, Architect, and Security. Use when the user asks to review a merge request, pull request, or a set of commits, or says "review this MR", "review this PR", "revisar MR", "revisar PR", "revisar commits", or "code review". Produces a scorecard, findings, and improvement suggestions without changing code. Do NOT use for implementing fixes or for single-domain-only reviews.
metadata:
  author: claudiojunior
  version: '1.0.0'
---

# Review Merge Request

Perform a read-only review of a merge request, pull request, or commit range. This skill inspects the diff, affected code paths, configuration, and validation signals, then scores the change in five domains:

- Frontend
- Backend
- DevOps
- Architect
- Security

## Non-Negotiables

- Never edit source code, tests, docs, IaC, pipelines, or configuration during the review.
- Never run fixers or generators in write mode.
- Review the actual diff first, then inspect the impacted context around it.
- Score every domain on every review. Use `N/A` only when the domain is genuinely not applicable.
- Write the entire report in the user's language. If the user writes in Portuguese, reply in Portuguese. If the user writes in another language, keep the full review in that language.
- Every concern must say:
  - where it appears
  - why it is a problem
  - the risk or failure mode
  - the suggested improvement
- Separate confirmed findings from inferences or missing evidence.
- If you cannot fetch the MR/PR diff directly, ask for the base/head pair or patch instead of guessing.

## Workflow

Start with [workflow.md](references/workflow.md), then use [scoring.md](references/scoring.md) for the final output.

Supported review inputs:

- Merge request / pull request URL or ID
- Base and head commits or branches
- One or more commits to review
- A local branch to compare against its base branch

Execution order:

1. Resolve the review range and summarize it back to yourself.
2. Collect the diff, file list, and commit list.
3. Map changed files to the five review domains.
4. Run safe validation commands that improve confidence.
5. Review each domain with the relevant reference files.
6. Produce findings and the scorecard.

## Domain References

Load all five domains for scoring. Read the domain reference in depth when the diff touches that area.

| Domain | When to inspect | Reference |
| --- | --- | --- |
| Frontend | UI, client-side state, web/mobile client, templates, CSS, UX flows | [frontend.md](references/frontend.md) |
| Backend | APIs, services, workers, jobs, database access, domain rules | [backend.md](references/backend.md) |
| DevOps | CI/CD, Docker, Kubernetes, Helm, Terraform, deploy scripts, runtime config | [devops.md](references/devops.md) |
| Architect | Module boundaries, service contracts, data ownership, distributed workflows, cross-cutting patterns | [architect.md](references/architect.md) |
| Security | Authentication, authorization, secrets, trust boundaries, data handling, abuse paths | [security.md](references/security.md) |

## Companion Skills

When available, use these as supporting references after identifying the stack:

- `best-practices` for general web quality and browser-facing safeguards
- `react-best-practices` for React and Next.js performance or rendering concerns
- `security-best-practices` for framework-specific security guidance

Do not depend on them to complete the review. This skill must remain usable on its own.

## Review Behavior

- Prefer concrete evidence over generic advice.
- Do not inflate findings. If something is acceptable but imperfect, score it accordingly and explain the tradeoff.
- Treat distributed-system safety as mandatory for side-effecting changes:
  - idempotency
  - retry safety
  - timeout behavior
  - backward compatibility
  - error propagation
  - observability
- If the repo lacks tests, CI, telemetry, or documentation needed to confirm a concern, report that as a confidence gap.
- Focus on review. Do not propose or apply code patches unless the user explicitly starts a separate fix request.

## Output

Follow [scoring.md](references/scoring.md) exactly.

Respect the user's language in every section of the report. Keep code, paths, commands, and identifiers in their original form.

Required output sections:

1. `Verdict`
2. `Findings`
3. `Checks Run`
4. `Coverage Gaps`
5. `Scorecard`

The `Scorecard` must end with a table containing one row for each domain and the columns:

`Topic | Score | Status | Where | Why | Suggested improvement`
