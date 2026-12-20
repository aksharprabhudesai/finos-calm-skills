---
name: finos-calm-local-pr-cross-model-review
description: >-
  Draft CALM PRs locally first (respecting cadence limits) and run an
  independent review from a DIFFERENT model before pushing or opening on
  GitHub.
---

# FINOS CALM Local-First PR & Cross-Model Review Skill

Never burst-open PRs or push an unreviewed diff to `finos/architecture-as-code`.

## Workflow

1. **Pre-Flight Cadence & Local Draft**
   - Check your open PR queue first. Avoid opening more than **2 unsolicited bug-fix PRs per day**.
   - Create the change on a local feature branch and write the drafted PR title + body locally under `reports/finos-calm/draft-pr-<topic>.md`.
2. **Verify Repo Checks Locally**
   - Run targeted package tests (confirm new bug-fix regression test fails on `main` without the fix).
   - If `shared/` changed, run root `npm test` and `node shared/scripts/check-browser-entry.mjs`.
3. **Independent Different-Model Review**
   - Run a review using a **different model** from the one that wrote the code.
   - Feed the reviewer: `git diff upstream/main`, the drafted PR description, `skills/pr-review/SKILL.md`, and `skills/references/maintainer-lessons.md`.
   - Ask specifically for:
     - Store parity bugs (`Mongo*` vs `Nitrite*` vs `GitHub*`)
     - Windows path handling & OWASP sanitization issues
     - Migration step number collisions
     - Mock leakage / dead branches in `src/`
     - Missing doc updates or loose test assertions
4. **Fix & Human Gate**
   - Address high-confidence findings, re-run affected tests, update the local draft PR file, and wait for human sign-off before pushing or opening a PR on GitHub.
