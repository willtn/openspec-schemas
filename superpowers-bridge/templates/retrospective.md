# Retrospective: <change-name>

> Written: <YYYY-MM-DD> (after verify passed)
> Commit range: `<base-sha>..<head-sha>`
> Worktree: <path or "merged to main">

---

## 0. Evidence

> Quantitative front-matter — later Wins / Misses bullets reference it directly, avoiding a repeated [evidence: ...] on every line.
> In a cold-write scenario (retro written some time after the cycle ends), this section should still be reconstructable from just `git log` + `tasks.md` + commit messages.

- **Commit range**: `<base-sha>..<head-sha>` (<n> commits)
- **Diff size**: <+X / -Y lines across N files>
- **Tasks done**: <x>/<y> (`grep -cE '^\s*- \[x\]' tasks.md` → x; the regex allows sub-task indentation)
- **Active hours**: <estimate>
- **Subagent dispatches**: <count or "n/a">
- **New external dependencies**: <list, with license + version, or "none">
- **Bugs encountered post-merge**: <count, one-line each, or "none">
- **OpenSpec validate state at archive**: <pass / fail / not-run>
- **Test coverage signal**: <e.g. jacoco %, pytest count, vitest count, or "n/a">

Commit chain (chronological):

```
<base-sha> <one-line summary>
...
<head-sha> <archive commit one-line>
```

---

## 1. Wins

- [evidence: <commit/file/test>] <description>

## 2. Misses

- 🔴 [blocking | evidence: ...] <description>
- 🟡 [painful  | evidence: ...] <description>
- 📌 [nit      | evidence: ...] <description>

## 3. Plan deviations

| Plan task | What changed | Why |
|-----------|--------------|-----|
| 1.2       | ...          | ... |

## 4. Skill / workflow compliance

| Skill                                            | Used |
|--------------------------------------------------|------|
| superpowers:brainstorming                        |      |
| superpowers:writing-plans                        |      |
| superpowers:using-git-worktrees                  |      |
| superpowers:subagent-driven-development          |      |
| (transitive) superpowers:test-driven-development |      |
| (transitive) superpowers:requesting-code-review  |      |
| superpowers:finishing-a-development-branch       |      |

> **Default expectation**: all ✓. Every skill is part of the schema's design;
> skipping one is an exceptional situation. Any ✗ MUST be justified in the
> `### Deliberately Skipped Skills` subsection below with a reason and a prevention plan.

### Deliberately Skipped Skills

> Skipping a skill is a designed escape hatch, not the normal path. Each ✗ MUST answer the three questions below;
> an empty section (all green) is the expected state.

- **`<skill name>`**
  - **What was skipped**: <the whole skill, or a specific sub-step>
  - **Why this cycle**: <the concrete cycle condition — do NOT write vague reasons like "not needed" / "too small" / "no time" / "blocked by external dep" / "skill output looked wrong"; state the actual trigger (a specific commit / log line / observed behavior)>
  - **How to prevent recurrence**: how will the next cycle avoid skipping under the same conditions? Pick one:
    - `schema graph fix` — state which part of schema.yaml to change
    - `skill description tightening` — state which skill's frontmatter / instruction to change
    - `CLAUDE.md trigger` — state which routing rule to add to the adopter CLAUDE.md.fragment
    - `scope-judgment rule` — state how this cycle's scope should have been judged
    - `one-off — schema boundary case, no prevention possible` — but state explicitly why it's a boundary (vague reservations not accepted)

> **Relationship to §6 Promote candidates**: multiple cycles skipping the same skill with the same `How to prevent`
> answer → that pattern should be promoted to §6, directly triggering a schema / skill PR; it must not accumulate into "the norm".

## 5. Surprises

- <assumption that turned out wrong>

## 6. Promote candidates → long-term learning

Each candidate uses a `- [ ]` checklist:

- Title: severity emoji (🔴/🟡/📌) + one-sentence learning
- `→ **Promote to** <destination>` (memory / CLAUDE.md / schema / skill / one-off)
- Two body lines (matching the superpowers feedback memory body schema):
  - `> **Why**: <reason; often a past incident or strong preference>`
  - `> **How to apply**: <when/where this guidance kicks in>`

An unchecked `- [ ]` means the candidate has not yet been promoted — it can carry into the next cycle's retro for re-evaluation,
or remain as a cross-cycle observation point.

> **Carry-forward mechanism**: when writing the next cycle's retro, run
> `grep -A 5 '^- \[ \]' openspec/changes/archive/*/retrospective.md` to pull previous unchecked candidates,
> then decide item by item whether to carry each forward into this cycle's §6, promote it now,
> or mark it stale and stop tracking.

Examples:

- [ ] 🔴 **<short rule>** → **Promote to memory** (type: feedback)
  > **Why**: <past incident or strong preference that motivated this rule>
  > **How to apply**: <which file / cycle phase / decision moment this kicks in>

- [ ] 🟡 **<another candidate>** → **Promote to project CLAUDE.md** (`<path/to/CLAUDE.md>` section)
  > **Why**: ...
  > **How to apply**: ...

- [ ] 📌 **<third candidate>** → **One-off** (just record it, don't promote)
  > **Why**: <why it doesn't generalize>
