---
name: pr-review
description: >
  PR review orchestrator on repos with CI + ai-review: worktree, stack depth,
  bot baseline, QA, then three layers in parallel (/her:rodrigo nitpicks,
  /her:architect design and placement, /her:metrics metrics on singles and
  stack-top), a posting gate, one merged review; fallback checklist when
  automation missing; inline only (empty body). GitHub only, not Kineloop.
  Triggers: "/her:pr-review", "review this PR", "PR review", "gh pr review",
  "leave review comments on".
argument-hint: "[PR number or URL]"
---

Mode: adhd

Follow `references/pr-review.md` end to end. Comment voice: `COMMENT-VOICE.md`. Before posting to GitHub, run `../humanizer/PASS.md` on each inline (`pr-review-inline`); review `body` stays `""`.

**Audiences:** GitHub inline threads only (`event` for verdict). Chat = Sofia (recap, stack routing, producer pass, QA, screenshot command list, her follow-ups).

**Next action first:** worktree → parse stack depth → CI + bot baseline → QA → layers in parallel (rodrigo, architect, metrics on stack-top or single) or §7 fallback → posting gate → merge and dedupe inlines → `# Evidence` via `gh` if approving → post review → sync GitHub state labels (cosmos/research/pdi only; §8) → force-remove worktree → chat report → **ML-186** sub-issue update.

The layers return findings; only pr-review posts. Layers: `../rodrigo/SKILL.md` (is everything where the PR says it is), `../architect/SKILL.md` (is the design and placement right), `../metrics/SKILL.md` (did the numbers regress).

After the chat report, update the matching sub-issue under [ML-186](https://loop.zslippy.com/issue/ML-186): find the row by PR URL or stack root, add a short comment in Brazilian Portuguese (verdict, review link, label changes, open blockers). If Kineloop tools are unavailable, say so in chat and paste the comment text for Sofia to post; do not skip silently.

Do not commit or push unless Sofia asks outside this skill.

**Not for Sofia's own PRs.** If the PR author is Sofia (or the branch is hers from a HER implementer run), do not use this skill as a substitute for a teammate review. Tell her to assign a reviewer; never `gh pr review --approve` or merge on her stack (HER rule 10). To check her own stack, point her to `/her:rodrigo`, `/her:architect` and `/her:metrics` directly; they report to chat and post nothing.

## Subagents

Model tiers: HER rule 6. Cursor slugs per chore: `../MODELS-CURSOR.md`.

| Chore | Model | How |
|---|---|---|
| Fetch PR metadata, stack links, diff stats | `haiku` | Before the layers |
| Parse proposal merge-order table, stack-top # | `haiku` | When reviewing a sub |
| Run PR QA in the worktree | `sonnet` | Before the layers |
| rodrigo layer | per `../rodrigo/SKILL.md` | In parallel with architect and metrics |
| architect layer | per `../architect/SKILL.md` | In parallel with rodrigo and metrics |
| metrics layer (stack-top / single only) | per `../metrics/SKILL.md` | In parallel with rodrigo and architect |
| Posting gate, merge, dedupe, draft inlines + stack PR routing | `opus` | Layer findings + QA + bot context |
| Post `gh api` review + `gh pr comment` evidence | main | Sofia's account |
