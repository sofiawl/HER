---
name: rodrigo
description: >
  Nitpick layer: is everything where the PR says it is. Read-only audit of one
  PR or a whole PR stack in two parallel passes: (A) every claim in each PR
  body is true in that PR's diff, each related change lives in one PR, every
  sub head stands alone (lint, format, tests); (B) tests actually pin behavior
  and production code has no silent fails. Findings per PR, ranked, each with
  the fix and the PR it belongs to. Never pushes or comments. Triggers:
  "/her:rodrigo", "rodrigo", "nitpick", "check the descriptions", "does the
  code match the PR", "are these tests any good", "silent fails".
argument-hint: "[PR number or URL | stack root PR]"
---

Mode: adhd

Read-only. Never pushes, never comments, never edits a PR body. Not `/her:architect` (is the design and placement right) and not `/her:metrics` (did the numbers regress).

## Who gets the findings

- **Sofia's own PR or stack:** report to chat. Under `/her:her`, the controller may dispatch fixes from them.
- **Called by `/her:pr-review`** on someone else's PR: return the findings block to pr-review. pr-review dedupes and decides what posts.

## 1. Map the target

```
gh pr view <PR> --json number,url,title,body,baseRefName,headRefName,headRefOid,additions,deletions,changedFiles
```

Stack: follow the merge-order table and Related links the same way as pr-review §2 (`../pr-review/references/pr-review.md`). Audit every sub when given the stack root or the proposal; one PR otherwise. Per PR keep: number, base, head SHA, body, `gh pr diff <n>`, `git diff --stat <base>...<head>`. Reuse the caller's worktree and stack map when given.

## 2. Two passes, in parallel

Dispatch Pass A and Pass B at the same time, one subagent each (per PR when the stack is large). Each gets the PR list, bodies, diffs and the repo path, and returns findings in the section 3 shape.

### Pass A: description and cohesion

**Claims.** Every concrete claim in each body is true in that PR's own diff, not in the stack total:

- Files, functions, classes, field names, settings, defaults, enum values, error codes, log strings.
- Behaviors ("returns 404 when", "falls back to", "retries 3 times").
- Size lines (`N files · +X/-Y`): compare with `git diff --shortstat <base>...<head>`.
- QA commands: they exist and run; stated pass counts match a run now.
- "Unchanged", "no behavior change", "pure move", "refactor only": check the diff really has no behavior change.
- Stale claims after rebases or fixups: text describing code that moved to another sub or was dropped.
- Significant changes the body does not mention.
- Intermediate steps: a body, doc or comment names a state that exists neither at the base nor at the head of the stack (a name used for a while, an approach dropped later, a fix to code the same stack added). The reviewer needs base to final and why. The fix is to fold the step into the PR that introduced the code and drop it from the text (HER rule 9).

**Explained on purpose.** For each PR, flag what a reviewer would stop at and the body does not explain:

- Important decisions: a trade-off, a chosen default, a threshold, why not the obvious way, a divergence from another system or repo.
- Behavior that looks like a failure but is intended: a strange, noisy or misspelled-looking log line, a CI check failing or skipped on this PR (`gh pr checks <n>`), a skipped or xfail test, a swallowed error, an odd fallback, a temporary shim or a TODO.
- For each one, the fix is either one line in this PR's body saying it is on purpose and why, or moving it to the PR where it belongs (for example a check that fails here because a later sub fixes it).

**Cohesion.** A related change lives entirely in one PR:

- Renames, signature, field, enum, setting or log-string changes and all their usages: code, tests, docs, prompts, env examples, settings registries. Grep the old name at each head.
- Fix commits that belong in an earlier sub (`fixup`, "fix test from previous PR").
- Code that belongs to another PR's scope per the proposal table.
- Dead code added in one PR and only used or removed in a later one.

**Each head stands alone.** For every sub head, in a git worktree:

1. `git worktree add <tmp>/rodrigo-<n> <head SHA>`; install deps the way CI does.
2. Verify the import path resolves to the worktree (e.g. `python -c "import <pkg>; print(<pkg>.__file__)"`, `node -p "require.resolve('<pkg>')"`). Resolving to the main checkout makes the run worthless: fix the env or report it.
3. Run the lint, format check and tests CI runs (ruff check, ruff format --check, the test command). Record command, exit code, counts.
4. `git worktree remove --force <tmp>/rodrigo-<n>`; `git worktree prune`.

### Pass B: tests and silent fails

**Tests pin behavior.** Flag:

- No assert, or trivial asserts (`is not None`, `len(x) > 0`, `called`).
- Asserting the mock's own return value; mocking the unit under test.
- Tautologies: expected value computed with the code under test.
- Bare `pytest.raises(X)` with no `match=`.
- Substring or snapshot checks that still pass on wrong output.
- Missing error, boundary and default cases for new branches.
- No end to end test of the real chain when every unit is mocked.
- Behavior changed in a PR whose tests did not change in that same PR.
- `skip`, `xfail`, deselected or `-k` filtered tests: each explained, none hiding new code.
- Async tests that are never awaited (missing marker or plugin, coroutine never run).

**Silent fails in production code.** Flag:

- Broad `except` that logs and continues.
- Fallbacks to defaults that hide a failure.
- "Succeeded" results that are empty for a reason nobody sees.
- Error messages that leak model input or user data.

For each: is the path tested, and is it observable (log, metric, warning field, error payload)?

## 3. Findings

Verification gate: `../metrics/VERIFY.md`. Every "fails", "passes", count or "missing" comes from a command or grep run now. A subagent's report is a claim: spot-check its top findings yourself.

Per PR, ranked by impact (broken head or false claim first, nitpick last):

```
## PR #<n> <title>
Head: lint <exit> | format <exit> | tests <passed>/<failed>/<skipped> (<command>)
1. [A|B] <file:line or "body: <quoted claim>">
   Wrong: <what is wrong, with the evidence>
   Fix: <concrete fix> -> <"move hunk to #N" | "edit description line" | "add test in this PR" | ...>
```

Every fix names the PR it belongs to. A fix that touches two PRs says both.

End with one line per stack: `Stack: <clean | N findings, M blocking>`.

## Next

Sofia's stack: suggest `/her:lazy` for code fixes and `/her:to-pr update` for body fixes; under `/her:her` the controller dispatches them. After any restack or fixup, run rodrigo again.

## Subagents

Model tiers: HER rule 6. Cursor slugs per chore: `../MODELS-CURSOR.md`.

| Chore | Model | How |
|---|---|---|
| Fetch PR bodies, diffs, stats, stack map | `haiku` | First |
| Pass A: claims and cohesion | `sonnet` | In parallel with Pass B, one per PR on large stacks |
| Pass A: worktree per sub head, lint, format, tests | `sonnet` | One per head, in parallel |
| Pass B: tests and silent fails | `sonnet` | In parallel with Pass A |
| Rank, dedupe, assign each fix to a PR | `opus` | Gets both passes |
