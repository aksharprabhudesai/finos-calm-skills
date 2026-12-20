---
name: finos-calm-issue-triage
description: >-
  Private issue triage workflow for finos/architecture-as-code (CALM). Applies
  real-user-impact checks, issue-first rules, overlap detection, and
  ASD-STE100 concise summaries without posting to GitHub.
---

# FINOS CALM Issue Triage Skill

Analyze issues in `finos/architecture-as-code` strictly for **private triage**. Do NOT comment, label, or create any visible artifact on GitHub.

## Criteria

1. **Prioritize Unassigned, Real-User Issues**
   - Ignore issues already assigned or with active open PRs when highlighting actionable contribution candidates.
   - Ask: *Can a real user hit this through a documented CLI flag, REST/MCP endpoint, VS Code plugin, or UI flow?*
   - Separate maintainer-signaled / user-reported issues (`help wanted`, `scope-agreed`, `calm-schema-compatibility`) from theoretical static-inspection edge cases.
2. **Apply the Issue-First Rule**
   - New features or cross-package changes (`calm-hub`, `shared`, `cli`, `calm-widgets`, `calm-plugins/vscode`) need maintainer scope alignment before implementation PRs.
   - Suggest breaking multi-layer work into small stacked PRs (`calm-hub` -> `shared` -> `cli` + `docs`) when appropriate.
3. **Check Active Overlap**
   - Search open issues and open PRs using read-only tools for related schema, governance, or feature branch work.
4. **ASD-STE100 Output Style**
   - Use short, plain, factual sentences.
   - Include: **Summary**, **Suggested Type & Priority**, **Impact Assessment**, **Overlap / Related Items**, and **Scope & Next Step** (with 2–4 crisp yes/no or A/B questions if maintainer alignment is needed).
