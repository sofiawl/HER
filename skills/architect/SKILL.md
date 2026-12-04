---
name: architect
description: >
  Architecture layer: is the design and placement right. Layer and seam fit
  against the repo layer maps, design fit, which stack PR owns each change,
  reuse, dead weight and duplication, size gate, deep pass on singles and
  stack-top. Runs alone on a plan, a branch or a PR, or as a layer called by
  /her:pr-review. Returns findings and a verdict, never posts. Triggers:
  "/her:architect", "architect", "is this in the right place", "check the
  placement", "does this design fit", "layer map", "should this be split".
argument-hint: "[PR number or URL | branch | plan path]"
---

Mode: adhd

Read-only. Never comments on GitHub, never pushes, never edits code.

**Bar:** code health improving, producer tone, not a second lint pass. Not `/her:rodrigo` (is everything where the PR says it is) and not `/her:metrics` (did the numbers regress).

## 1. Target

- **PR or stack** (alone or from pr-review): use the worktree pr-review made, else make one per pr-review §1 (`../pr-review/references/pr-review.md`) and clean it up the same way. Stack map and `depth` from pr-review §2: take them from the caller when given.
- **Branch:** `git diff --stat <base>...HEAD` and the diff, base from the argument else `main`. No worktree needed when it is the current checkout.
- **Plan:** `.scratch/<feature>/stack.md` and `subs/*.md`. Check the planned placement and split from the files and modules each sub names; skip the deep pass.

Detect the repo from `gh pr view --json headRepository` or `git remote get-url origin`.

## 2. Layer maps

| Repo | Architecture / what-goes-where |
|---|---|
| **kinebot-standard** | `frontend-layer-map.md`, `backend-layer-map.md`, `frontend-extras.md` under `docs/ai-pr-review/` |
| **kinebot-cosmos** | `CLAUDE.md`, layering docs, `scripts/guidelines_review/` expectations if documented |
| **kinebot-lambda** | `CLAUDE.md` |
| **kinebot-research** | Same map files as cosmos via API when missing locally |

Other repos: `CLAUDE.md`, `AGENTS.md`, `docs/` architecture notes. No map: say so and read placement from the surrounding code.

## 3. Architecture and placement

- **Layer / seam:** Wrong folder or call direction vs layer map → **SUGGESTION** by default; **ISSUE** only when the map is explicit and the path is clearly production / `app/` with a real defect risk.
- **Design fit:** Belongs in this repo, module, and **this PR in the stack**? Deep module vs shallow pass-through?
- **Stack routing:** If the fix belongs in another stack PR, say so in the inline: `SUGGESTION: … (belongs in PR #<n>, stack order <k>).` Do not ask the author to fix stack-top integration in a lower sub when the body already assigns that work to a later PR.
- **Reuse:** Grep before suggesting new helpers; duplicate of existing util → **SUGGESTION** with path.

## 4. Dead weight and duplication

- **ISSUE:** new **public** unused surface (exports, API) that will mislead the next change, **unless** a named later stack PR will wire it and the default path is noop-safe.
- **TODO:** safe delete in this PR (imports, dead branch introduced here).
- **SUGGESTION** / **THOUGHT:** wider cleanup out of scope.

Stack rules: no **SUGGESTION** to wire before merge when noop-safe and a later PR owns it; scaffold params for the next corrector are not **TODO** unless CI blocks.

## 5. Deep pass (singles and stack-top only)

Not `/her:metrics`. At most **1-2** extra commands beyond the PR QA, chosen from what the PR already documents or CI runs. Stop early; cite output in the findings (pr-review puts it in `# Evidence`), not a metric table.

Use deep to answer: happy path + one failure path proved? revert safe? wrong integration point? split needed (cosmos 750 +100 lines)?

**Light pass** (lower stack): sections 3 and 4 only, **no** extra deep commands.

## 6. Gates

**Size gate** (additions + deletions): cosmos 750 (+100); other team repos 1500 → verdict **split** (pr-review posts **REQUEST_CHANGES**). >30 files → one **SUGGESTION** smell.

**Template gate** stays in pr-review.

## 7. Verdict and output

Verdict, one of:

- **fits**: placement and design are right; only SUGGESTION, TODO, THOUGHT findings.
- **rethink**: the approach or integration point is wrong; the code will change shape.
- **rework**: right approach, wrong placement in a way that moves most of the diff.
- **split**: size gate failed, or the PR mixes scopes that belong in separate PRs.

Return, ranked, ISSUE first:

```
Verdict: <fits | rethink | rework | split>
Why: <one line>
Findings:
- <LABEL>: <file:line> <what is wrong>. <fix>. (PR #<n> when it belongs elsewhere)
Deep pass: <command> -> <exit code, one line>
```

Labels and inline shape: `../pr-review/COMMENT-VOICE.md`. Called by pr-review: return this block, pr-review decides what posts. Alone: report it in chat to Sofia; on her own work suggest `/her:lazy` for the fixes.

## Subagents

Model tiers: HER rule 6. Cursor slugs per chore: `../MODELS-CURSOR.md`.

| Chore | Model | How |
|---|---|---|
| Read layer maps, list changed files per area | `haiku` | First |
| Placement and reuse pass (layer map, grep dup/dead code) | `sonnet` | Per area in parallel |
| Deep pass 1-2 commands (stack-top / single only) | `sonnet` | In the worktree |
| Verdict (fits, rethink, rework, split) and ranking | `opus` | Gets the diff, maps and findings |
