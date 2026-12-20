# finos-calm-skills

Standalone Agent Skills (`SKILL.md`) for high-signal, maintainer-friendly contributions to [`finos/architecture-as-code`](https://github.com/finos/architecture-as-code) (FINOS CALM).

## Included Skills

| Skill | Purpose |
|---|---|
| [`skills/issue-triage`](skills/issue-triage/SKILL.md) | Private issue triage applying real-user-impact checks, issue-first rules, overlap detection, and ASD-STE100 summaries without posting to GitHub. |
| [`skills/issue-filing`](skills/issue-filing/SKILL.md) | Draft clear, human-readable issues with zero AI slop, duplicate checks, and crisp alignment questions. |
| [`skills/pr-description`](skills/pr-description/SKILL.md) | Write template-compliant PR titles (`semantic-release` scopes) and concise descriptions with fail-before/pass-after test evidence. |
| [`skills/pr-review`](skills/pr-review/SKILL.md) | Local PR review enforcing `@finos/calm-shared` reuse, zero test-induced production code, CALM Hub parity, and constructive phrasing. |
| [`skills/local-pr-cross-model-review`](skills/local-pr-cross-model-review/SKILL.md) | Draft PRs locally first (respecting daily cadence) and run an independent review from a **different model** before opening on GitHub. |
| [`skills/references/maintainer-lessons.md`](skills/references/maintainer-lessons.md) | Distilled codebase invariants, canonical helpers, storage parity rules, Windows path safety, and anti-slop diff checklist. |

## Usage

### With Google Antigravity / Agent Skills loaders

Copy any folder under `skills/` into your agent's skills directory (for example `~/.gemini/config/skills/` or a project's `.agents/skills/`), or point the Antigravity Python SDK `skills_paths` directly at `./skills`:

```python
from google.antigravity import LocalAgentConfig

config = LocalAgentConfig(
    skills_paths=["/path/to/finos-calm-skills/skills"],
)
```

### Pairing with the Target Repository

Always use these skills alongside `finos/architecture-as-code`'s own root `AGENTS.md`, package-level `AGENTS.md`, and `.github/pull_request_template.md`.

## License

Apache-2.0
