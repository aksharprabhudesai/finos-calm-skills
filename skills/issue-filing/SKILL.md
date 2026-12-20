---
name: finos-calm-issue-filing
description: >-
  Draft clear, human-written GitHub issues for finos/architecture-as-code with
  zero AI slop. Enforces CALM's issue-first rule, ASD-STE100 brevity, and
  concrete repro steps.
---

# FINOS CALM Issue Filing Skill

Draft issues **for humans**, not AI reviewers. Keep them short, simple, and grounded in a real user flow.

## Rules

1. **Check Overlap & Assignment First**
   - Search open issues and open PRs before drafting. Skip if already assigned or covered by an open PR.
2. **Issue-First Rule & Notification Hygiene**
   - **Features / cross-package changes:** File an issue first and wait for maintainer scope alignment before opening an implementation PR.
   - **Small, obvious bug fixes:** Do **not** file a redundant issue 2 minutes before opening the PR—it doubles notification noise. Open the PR directly with clear repro steps, or wait at least 24 hours after filing if behavior is ambiguous.
3. **Human-Readable Structure (Zero AI Slop)**
   - Use ASD-STE100: short sentences, plain words, no filler.
   - Do NOT paste full implementations or giant code blocks.
   - Example good framing: *"GET .../architectures?limit=1&offset=1 returns the full list; the page param is unused (unlike Mongo/Nitrite)."*
   - Prefer compact Markdown tables when comparing options (1–2 concise sentences per cell max).
   - End design proposals with 2–4 crisp yes/no or A/B alignment questions for maintainers.
