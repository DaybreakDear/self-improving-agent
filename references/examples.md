# Entry Examples

Illustrative only — not evidence about your environment. See `SKILL.md` for the rules.

## Universal learning

`~/.agents/AGENTS.md` → `### 通用 Learning`

```markdown
- [LRN-20260701-001] Check `packageManager` and the lockfile before installing dependencies; use the declared manager. 依据: repo had `pnpm-lock.yaml`, `npm install` failed · 验证: 2026-07-01 `pnpm install` OK
```

## Project learning

`<project-root>/.agent/AGENTS.md` → `## 项目 Learning`

```markdown
- [LRN-20260702-002] Run `pnpm tsc --noEmit` before pushing; CI fails on type errors. 依据: CI log run #42 · 验证: 2026-07-02 local check caught 1 error
```

## Engineering lesson

`## 项目工程教训` (project) or `### 通用工程教训` (universal)

```markdown
- [ERR-20260703-003] Sandbox blocked the credential helper during `git push` → authorize access before retrying. 依据: failed push · 验证: 2026-07-03 retry succeeded
 复现: `cd repo && git push -u origin main` inside the sandbox
```

## Recurrence

Update the existing line instead of adding a duplicate:

```markdown
- [ERR-20260703-003] ... 依据: 2 failed pushes · 验证: 2026-07-03 authorized retry succeeded（复现 ×3，最后 2026-07-05）
```

## Feature request

```markdown
- [FEAT-20260704-004] The harness has no bundled `rg`; ship a binary or document the fallback. 依据: `command -v rg` empty · 验证: pending
```

## Review note

When re-checking an entry, append a dated note instead of rewriting history:

```markdown
- [LRN-20260701-001] ... 验证: 2026-08-02 re-checked `pnpm -v` 9.1 → still valid
```

## Promotion (project → universal)

A project rule that proved true in a second project moves to the universal file, with the same ID and a note:

```markdown
- [LRN-20260702-002] Run the project's own typecheck before pushing; never trust a global `tsc`. 依据: 2 projects, both locked to local tsconfig · 验证: 2026-08-10 both repos green
```
