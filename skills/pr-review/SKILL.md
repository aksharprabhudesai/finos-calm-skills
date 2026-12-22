---
name: finos-calm-pr-review
description: >-
  Local PR review skill for finos/architecture-as-code (CALM). Enforces
  @finos/calm-shared reuse, zero test-induced production code, domain
  invariants, and constructive phrasing.
---

# FINOS CALM Local PR Review Skill

Review non-draft PRs in `finos/architecture-as-code` **locally only**. Never post comments, reviews, or approvals on GitHub.

See [references/maintainer-lessons.md](../references/maintainer-lessons.md) for codebase invariants and recurring past catches.

## Review Gates

1. **Reuse `@finos/calm-shared` & Existing Helpers**
   - Flag duplicated URL, path, `$id`, CURIE, version, or store cleanup logic when `shared/src/` already has a helper (`isLocalPath`, `WorkspaceDocumentLoader`, `document-id-utils`, `isCurie`, `GITHUB_RESOURCE_DIRECTORIES`).
2. **Zero Test-Induced Production Code & Dead Branches**
   - Flag `?.` optional chaining, `undefined` fallbacks, or extra params added to `src/` only to satisfy incomplete mocks.
   - Flag unreachable branches or redundant guards already enforced upstream.
3. **High-Signal Regression Tests**
   - Bug fixes need concise tests that fail on `main` without the fix.
   - Flag loose `toContain(...)` assertions hiding typos or mocks that hide the exact contract under test.
4. **High-Value Domain Risks**
   - Check migration step number collisions on rebase (`fromVersion()`).
   - Check parity across `Mongo*Store`, `Nitrite*Store`, and `GitHub*Store` (e.g., `limit`/`offset`, read-only `501`, SHA versions, `NamespaceContentService.hasContent`).
   - Check `-SNAPSHOT` vs release ordering (`ResourceVersion.latestRelease`).
   - Check OWASP HTML sanitization side effects on slugs and comparisons.
   - Check Windows path safety (`path.resolve` + `path.isAbsolute(rel) || rel === '..' || rel.startsWith('..' + path.sep)`).
5. **Readability & Human-Friendly Output**
   - Flag opaque generated IDs, labels, or JSON values where a readable source-derived name works better (e.g., `svc-https-1`, `svc-https-2` skipping used IDs instead of timestamp-prefixed IDs).
   - Flag dense/clever inline logic that should be a small named helper, overly verbose comments, or stale PR descriptions after review commits.
6. **Cross-Package & Doc Hygiene**
   - Changes in `shared/` require root `npm test` and `node shared/scripts/check-browser-entry.mjs`.
   - Flag missing updates in `docs/docs/`, `<pkg>/README.md`, or `<pkg>/AGENTS.md`.
   - Verify Conventional Commit PR title (`<type>(<scope>): <subject>`, <=72 chars).

## Phrasing

- Phrase findings as concise, constructive questions citing exact file, symbol, and concrete input example.
- Output: **High-Level Summary**, **Risk Assessment**, **CALM Gate Checklist**, and **Review Comments** (`blocker`, `major`, `minor`, `question`).
