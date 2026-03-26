# Scoring And Output

Use a `0-10` score per topic.

## Score Rubric

| Score | Meaning | Expected Status |
| --- | --- | --- |
| `8-10` | Strong implementation. No material concerns. At most minor polish items. | `PASS` |
| `5-7` | Acceptable only with concerns. There are issues or evidence gaps to address soon. | `CONCERNS` |
| `0-4` | Blocking risk in correctness, security, architecture, or operability. | `BLOCKING` |
| `N/A` | Not touched by the change, or evidence is insufficient to review that domain fairly. | `N/A` |

## Verdict Rules

- `APPROVE`:
  - no blocking findings
  - all applicable domains score `8+`
- `APPROVE WITH CONCERNS`:
  - no blocking findings
  - at least one applicable domain scores `5-7`
  - or important coverage gaps remain
- `REQUEST CHANGES`:
  - any blocking finding exists
  - or any applicable domain scores `0-4`

## Output Template

```markdown
## Verdict
APPROVE | APPROVE WITH CONCERNS | REQUEST CHANGES

## Findings
### Blocking
- [Domain] [path:line] What is wrong. Why it matters. Suggested improvement.

### Major
- ...

### Minor
- ...

## Checks Run
- `git diff --stat ...`
- `git diff --name-only ...`
- `...`

## Coverage Gaps
- Integration tests were not run because ...
- Runtime environment was not available to validate ...

## Scorecard
| Topic | Score | Status | Where | Why | Suggested improvement |
| --- | --- | --- | --- | --- | --- |
| Frontend | 7/10 | CONCERNS | `src/app/page.tsx:42` | No error state for failed submission; user can get stuck. | Add explicit error UI and recovery action. |
| Backend | 5/10 | CONCERNS | `api/orders.ts:88` | Side effect is not idempotent and can duplicate orders on retry. | Add idempotency key handling or deduplication. |
| DevOps | N/A | N/A | Not touched | No deploy or runtime config changes in scope. | None. |
| Architect | 6/10 | CONCERNS | `services/...` | New coupling increases blast radius across services. | Move the integration behind a stable contract. |
| Security | 4/10 | BLOCKING | `controllers/...` | Authorization is missing on a sensitive operation. | Enforce server-side authorization at the boundary. |
```

## Table Rules

- The table must always contain the five topics.
- Use the `Where` column for the highest-risk location, or `Not touched` for `N/A`.
- If a topic has multiple findings, list the highest-risk location in the table and cover the rest in the findings section.
- Keep the table concise. Put detailed reasoning in `Findings`.
- Do not hide uncertainty. If the score is reduced because evidence is missing, say so in `Why` or `Coverage Gaps`.
