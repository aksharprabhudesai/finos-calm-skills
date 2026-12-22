---
name: finos-calm-pr-description
description: >-
  Write human-like, template-compliant PR titles and descriptions for
  finos/architecture-as-code following semantic-release scope rules and
  concrete verification evidence.
---

# FINOS CALM PR Description Skill

Always follow `finos/architecture-as-code`'s `.github/pull_request_template.md` and `AGENTS.md`.

## Checklist

1. **Conventional Commit PR Title (Drives `semantic-release`)**
   - Format: `<type>(<scope>): <subject>` (<=72 chars, imperative mood).
   - Scopes like `cli`, `shared`, `calm-models`, `calm-ai`, and `calm-widgets` (or unscoped `feat`/`fix`) trigger CLI releases—pick the exact scope of the primary change.
2. **Human-Like Description**
   - Fill out template checkboxes accurately.
   - Summarize intent, non-obvious design decisions, and technical gotchas concisely. Do not narrate every line of the diff.
   - Link the related issue accurately (or explain why no issue was needed for a small obvious fix).
   - Keep the PR description in sync whenever review feedback changes the implementation.
3. **Verification Evidence**
   - State the exact local commands run and confirm the new regression test **failed before the fix** and **passed after**.
   - If `shared/` changed, confirm root `npm test` and `node shared/scripts/check-browser-entry.mjs` were run.
4. **Review Replies**
   - Keep replies to maintainer comments brief and factual (e.g., `"Confirmed, fixed in <sha>."`).
