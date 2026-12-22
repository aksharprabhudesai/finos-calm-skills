# Maintainer Lessons & Codebase Invariants (`finos/architecture-as-code`)

Reference distilled from past code review findings so future contributions avoid repeating known mistakes.

## 1. Reuse `@finos/calm-shared` First

Check `shared/src/index.ts` before adding local string, path, URL, or ID helpers:

| Need | Canonical Helper / Class |
|---|---|
| Local path vs URL or relative path (Windows-safe) | `isLocalPath(p)`, `isRelativePath(p)` (`file-system-document-loader.ts`) |
| Resolve bare workspace document IDs before CWD | `WorkspaceDocumentLoader.resolvePath(argPath)` via `findWorkspaceManifestPath` |
| Parse CALM Hub `$id` URLs | `isConformantDocumentId`, `namespaceFromDocumentId`, `resourceTypeFromDocumentId`, `isControlDocumentId`, `documentName` (`shared/src/hub/document-id-utils.ts`) |
| Distinguish CURIEs from URNs (`urn:...`) | `isCurie()` (must reject `urn:` prefixes) |
| Canonical GitHub-mode folder names | `GITHUB_RESOURCE_DIRECTORIES` (`shared/src/hub/github-layout.ts`) |

## 2. Domain Invariants

- **Version Ordering (`-SNAPSHOT` vs Release):** `SemanticVersionOrder` ranks `1.1.0-SNAPSHOT` above `1.0.0`. Published endpoints must use `ResourceVersion.latestRelease(orderVersions(versions))`.
- **CALM Hub Storage Parity:** Every store change touches **three** implementations: `Mongo*Store`, `Nitrite*Store`, and `GitHub*Store`.
  - GitHub mode is read-only (`GitHubWriteNotSupportedException` -> HTTP `501`, never `500`), returns commit SHAs on list endpoints (`VERSION_OR_SHA_REGEX`), honors query pagination (`limit`/`offset`), and classifies files via `CalmContentDetector.detect`.
  - Post-delete cleanup (`MappingCleanup`, `LayoutCleanup`) must log and swallow `RuntimeException` so cleanup issues never turn completed deletes into `500`.
  - New namespace-scoped stores must be checked in `NamespaceContentService.hasContent(namespace)` so namespaces never orphan data or stick at `409 Conflict`.
  - Database migrations (`calm-hub/.../migration/steps/`): verify `fromVersion()` has no collision against current `main` before opening or rebasing.
- **OWASP Sanitization:** Hub DTOs (`NewAdrRequest`, `Option`, `Decision`, `Link`) HTML-encode characters like `&`, `'`, `+`, `=`, `@`, `` ` ``. Account for this before deriving slugs or comparing local vs remote content.
- **Windows Path Safety:** Use `path.resolve(dir, segment)` instead of `'/' + segment`. For outer-directory checks on `const rel = path.relative(base, target)`, use:
  ```ts
  path.isAbsolute(rel) || rel === '..' || rel.startsWith('..' + path.sep)
  ```
- **Browser Entrypoint Safety:** Never import Node-only modules (`fs`, `path`) into code re-exported by `shared/src/browser.ts`. Run `node shared/scripts/check-browser-entry.mjs` when modifying `shared/`.

## 3. Anti-Slop Diff Checklist

- [ ] No `?.` optional chaining or `undefined` fallbacks in `src/` solely for incomplete mocks.
- [ ] No dead defensive branches already enforced upstream.
- [ ] Exact message assertions in tests (avoid loose `toContain(...)` hiding typos); run real helpers at least once in integration specs.
- [ ] Nearby JSDoc, `docs/docs/`, `<pkg>/README.md`, and `<pkg>/AGENTS.md` updated when behavior changes.
- [ ] Readable code and generated outputs: functions are short and easy to scan without clever one-liners, and generated IDs/labels/JSON values stay human-readable (e.g., `svc-https-1`, `svc-https-2` skipping used IDs instead of opaque timestamp strings).
- [ ] PR title matches `semantic-release` scope accurately (`cli`, `shared`, `calm-models`, `calm-ai`, `calm-widgets`).
