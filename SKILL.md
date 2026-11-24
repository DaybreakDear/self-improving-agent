---
name: self-improving-agent
description: "Captures and maintains learnings, errors, and corrections. Use when a command fails, the user corrects an assumption, a capability is missing, knowledge is outdated, or a better approach is found. Review relevant saved guidance before major tasks, reuse, and promotion; revalidate it according to what could change and how quickly."
version: "4.2.1"
---

# Self-Improvement Skill

Capture each useful learning or engineering lesson once, in the right place, so future sessions — in any agent — start with the rule instead of repeating the mistake.

This edition writes **two memory files** and nothing else: a global and a project-level `AGENTS.md`. No automatic logging hook is installed.

## The two record files

| Scope | File | Contents |
|-------|------|----------|
| Universal | `~/.agents/AGENTS.md` | 通用 Learning + 通用工程教训 |
| Project | `<project-root>/.agent/AGENTS.md` | 项目 Learning + 项目教训 |

- **Read both before major tasks.** The universal file lives in the agents home (`~/.agents`). Pi can load it through a symlink at `~/.pi/agent/AGENTS.md`; other harnesses may need an equivalent global context file. The project file lives inside the repo and may need to be read explicitly.
- **Project root** = nearest ancestor directory containing `.git`; if there is none, the current working directory. Create `.agent/` on first use.
- **Make the project file readable by other agents.** `.agent/AGENTS.md` is not automatically loaded by every harness; when necessary, add a pointer in the repo-root `AGENTS.md` or equivalent context file: `Read .agent/AGENTS.md before coding in this repo.`
- These files are injected into prompts. One entry = 1–3 lines, rule first. Never paste transcripts, full logs, or secrets.

## Classify before you write

Scope:

- Universal → global file: language/tooling-independent methods, agent behaviour, cross-project engineering lessons.
- Project → project file: repo layout, stack, build/test commands, conventions, local toolchain quirks.
- Unsure → project first; move it up once it holds in ≥2 projects or is clearly general.

Bucket:

- **Learning** (`LRN-`): correction, insight, knowledge_gap, best_practice, feature_request.
- **Engineering lesson** (`ERR-`): failed command, error, tooling pitfall, workflow rule.

## First use

```bash
# universal file (append only, never overwrite)
mkdir -p "$HOME/.agents"
[ -f "$HOME/.agents/AGENTS.md" ] || cat > "$HOME/.agents/AGENTS.md" <<'EOF'
# 全局记忆（agents home）

## 通用经验

### 通用 Learning

### 通用工程教训
EOF

# project file
ROOT="$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
mkdir -p "$ROOT/.agent"
[ -f "$ROOT/.agent/AGENTS.md" ] || cat > "$ROOT/.agent/AGENTS.md" <<'EOF'
# 项目经验 · AGENTS

> 本项目所有 agent 读取；由 self-improving-agent 维护。跨项目通用内容写 ~/.agents/AGENTS.md。

## 项目 Learning

## 项目工程教训
EOF

# pointer in repo-root AGENTS.md (append once)
grep -q "\.agent/AGENTS\.md" "$ROOT/AGENTS.md" 2>/dev/null || \
  printf '\n- Read `.agent/AGENTS.md` before coding in this repo.\n' >> "$ROOT/AGENTS.md"
```

On non-Pi harnesses, configure the global context file as required by the harness; do not assume `~/.agents/AGENTS.md` is discovered automatically.

Add content **under the existing heading** — never replace other entries, never reorder them.

## Entry format

```markdown
- [LRN-20260701-001] Check `packageManager`/lockfile before installing; this repo uses pnpm. 依据: pnpm-lock.yaml, failed `npm install` · 验证: 2026-07-01 re-ran pnpm install OK
- [ERR-20260701-002] A sandbox blocks the credential helper during `git push` → request access before retrying. 依据: push failed with a credential-helper error · 验证: 2026-07-01 retry succeeded after authorization
```

- ID: `TYPE-YYYYMMDD-XXX`, `LRN` learning / `ERR` engineering lesson / `FEAT` feature request. `XXX` = 3 chars, sequential or random.
- Rule first, then evidence. `依据:` = smallest sufficient evidence (path, command, ≤80-char error excerpt). `验证:` = date + actual check, or `pending`.
- At most two continuation lines, indented two spaces: `复现:` and `关联:` (related IDs).
- Write entries in the conversation's language; keep the rule imperative ("do X", not "we did X").

## Deduplicate and recur

Search before appending:

```bash
grep -n "关键词" "$HOME/.agents/AGENTS.md" "$ROOT/.agent/AGENTS.md"
```

- Same rule already present → do not add a second entry: append `（复现 ×N，最后 YYYY-MM-DD）` to that line, and add the new evidence if it differs.
- Same rule seen in a **different project** → move/duplicate the rule to the universal file (keep the project-specific detail in the project file).
- Don't count reviews as recurrence.

## Maintain before reuse

Each entry has a claim. Its type decides how to re-check; its volatility decides when.

| Type | Check |
|------|-------|
| reality (path/source fact) | read the current source or environment |
| decision (convention/choice) | find the superseding decision, not the age |
| dependency (tool/version) | re-run the representative check on the current version |
| relevance | judge whether it applies to this task |

- `fast` = check at each relevant use; `medium` = at task/milestone; `slow` = at major changes; `durable` = only when authority/assumptions change.
- A review is not validation: unresolved/conflicting evidence stays `验证: pending`; record the blocker.
- Keep history: revise inline with a date (`2026-08-01 修正: …`), never delete by age.

## Before claiming done

- [ ] Re-read the entries that apply to this task.
- [ ] Every rule used is `验证:`-fresh enough for its type.
- [ ] Contradicted rules fixed or marked `已废弃: <reason>`.
- [ ] New learnings from this task captured (project first, universal if general).

## Review cadence

- Before a major task: scan both files for the relevant area.
- After finishing: capture what was learned; resolve entries the work fixed.
- Weekly/monthly during active work: promote project rules that repeatedly apply; retire contradicted ones with a dated note.

## Guardrails

- Never write secrets, tokens, passwords, private keys, or env values; redact excerpts.
- Log only things that will change future behaviour. Questions, speculation, and one-off incidents with no reusable rule stay out.
- A feature request requires evidence the capability is actually missing; "can you also…" alone is not evidence.
- Editing this skill's own assets requires explicit scoped approval.

For examples of compact records, see `references/examples.md`. No hook is required.
