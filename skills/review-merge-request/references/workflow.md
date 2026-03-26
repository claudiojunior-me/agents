# Review Workflow

Use this workflow for every MR/PR or commit review.

## 1. Resolve the Review Range

Prefer local git information first.

- Commit range:
  - `git log --oneline base..head`
  - `git diff --stat base..head`
  - `git diff --name-only base..head`
  - `git diff --unified=3 base..head`
- Single commit:
  - `git show --stat --summary <sha>`
  - `git show --unified=3 <sha>`
- Branch review:
  - find the merge-base between base and head
  - diff from the merge-base to the head branch
- MR/PR by URL or ID:
  - if repo tooling already supports it, use the local CLI to fetch the diff
  - if not, ask the user for the base/head pair or the patch

Do not guess the scope. If the range is unclear, stop and resolve it first.

## 2. Build the Review Map

Create a quick mental map of:

- changed files
- changed services or packages
- database or contract changes
- runtime or deployment changes
- security-sensitive areas

Inspect the diff first. Then inspect adjacent code only where needed to validate behavior, invariants, and project conventions.

## 3. Run Safe Validation Commands

Run checks that increase confidence without mutating the repo.

Always try to collect:

- diff stat
- commit list
- changed file list
- impacted tests or validation commands already defined by the repo

Examples of useful read-only checks:

- project test commands in read-only mode
- linters without `--fix`
- type checks
- schema or contract validation
- `terraform validate`
- `helm template`
- `docker compose config`

If a check is expensive, unavailable, requires network, or is likely to mutate state, skip it and record the gap instead of forcing it.

## 4. Score All Five Domains

All five domains must appear in the final scorecard.

- Frontend, Backend, and DevOps are driven by the changed files.
- Architect and Security are always cross-cutting lenses, even if their final score is `N/A`.

Use the domain references to decide:

- what to inspect
- what counts as a concern
- what counts as a blocking issue
- which concerns are design debt versus immediate risk

## 5. Write Findings

Order findings by severity:

1. Blocking
2. Major
3. Minor

Each finding must include:

- domain
- location with file and line when available
- what is wrong
- why it matters
- likely failure mode or risk
- concrete improvement suggestion

If a point is inferred rather than proven, label it as an inference.

## 6. Write the Final Review

Use [scoring.md](scoring.md) for the verdict and scorecard.

The review must include:

- a clear verdict
- the findings list
- checks that were run
- coverage gaps
- the final scorecard table

Do not include code patches. The deliverable is the review itself.
