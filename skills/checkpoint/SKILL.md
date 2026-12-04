---
name: checkpoint
description: >
  Weekly ML/IA checkpoint page. Collects the week from sessions, git, PRs and
  Kineloop, shows you the content to approve, then builds the HTML. Triggers:
  "/her:checkpoint", "checkpoint", "checkpoint da semana".
argument-hint: "[start date] [end date]"
---

Mode: professor.

Reference files: `template.html` (theme, fonts, logo, layout and one example of each block), `../recap/collect.py` (deterministic collector), `../metrics/VERIFY.md` (verification gate). Last good example: `~/Downloads/03-12_checkpoint_sofia.html`.

## Inputs

- Window: default the last 7 days ending today. Confirm it in one line, do not interview. If the previous checkpoint (`~/Downloads/*_checkpoint_sofia.html`) ends earlier, say the gap.
- Things she wants to raise (doubts, people to talk to): check her week note in `~/ObsidianPipa/Calendar/<yyyy>-<mm>-w<NN>.md` and propose them in "Dúvidas para discutir".

## What each section must answer

Every front of work is one section. Pick the block that fits its type and answer every line that applies; leave out a line only when there is truly nothing, never pad.

**Mais importante (every section)**
- Objetivo: que problema resolve e para quem
- Links dos cards e dos PRs
- Status atual, o que falta e a previsão de entrega
- O que está travando ou do que você depende

**Pesquisa ou benchmark**
- Qual era a pergunta ou a hipótese
- Os dados usados: dataset, ground truth, tamanho e como foi anotado
- Os modelos ou abordagens comparados e as métricas
- O resultado e a decisão tomada, ou o que falta para decidir
- Link do relatório, notebook ou planilha

**Implementação em produto (PDI, Cosmos, Standard)**
- O fluxo do começo ao fim e os repositórios, módulos e tabelas que você alterou
- As decisões técnicas e as alternativas que você considerou
- Como você testou e as evidências (prints, saída dos testes, stage)
- O que ficou pendente do code review

**Ferramenta interna ou refatoração**
- Quem vai usar e o que muda no dia a dia
- Como você garantiu que nada quebrou (em refatoração, como comparou as saídas antes e depois)

**Investigação de bug ou problema**
- O sintoma, a causa que você encontrou, a correção e como confirmou que resolveu

**Code review**
- Quais PRs você revisou e os principais problemas que encontrou

**Cards parados**
- Para cada card em Paused, Changes requested ou Waiting to merge há algum tempo, o que está segurando

Plus, when she has any: **Dúvidas para discutir**, grouped by person ("Com o Vinicius"), one bullet per question with the card link.

## Flow

1. **Collect**, read only, in parallel:
   - `python3 -I ~/HER/skills/recap/collect.py --since <start> --until <end> > <scratchpad>/raw.txt` (Claude sessions, commits, Cursor transcript list).
   - Cursor transcripts: `sonnet` subagent, same brief as recap step 1.
   - GitHub: her PRs updated in the window per repo with `mergedAt`, `isDraft`, `reviewDecision`, labels; PRs she reviewed (`gh search prs --reviewed-by @me`) and whether her review was submitted inside the window; local branches not pushed (`git branch --format` with upstream track).
   - Kineloop: her cards updated in the window (`kineloop_list_issues` with her user ID, `me` is ambiguous), then a `haiku` subagent transcribes the cited cards verbatim with comments and state changes in the window. Never change a card.
   - Files she produced in the window (contracts, docs, reports, decks): `find ~/Documents ~/Downloads ~/ObsidianPipa ~/.t3/scratch -newermt <start>`.
2. **Propose in chat.** Before writing any HTML, send the full proposal with `send_to_user` (or plainly when that tool is missing): for each section the type, the 3 KPI tiles, the Objetivo / Status / Bloqueio lines, the extra lines its type requires, the evidence image if any, and the source of every number. Then Cards parados, Dúvidas para discutir, and a numbered list of gaps (a number you could not verify, a card whose state disagrees with git, an item you are not sure she wants). **Stop and wait for her OK.** Her edits win.
3. **Build.** Copy `template.html` to `~/Downloads/<dd-mm>_checkpoint_sofia.html` (end date). Replace the `{{...}}` placeholders and the example sections. Sections use `style="order:N"` in reading order; the script balances the two columns. Evidence images go inline as base64 JPEG, cropped to what proves the claim (check with PIL; `img.ev` crops to 280 px from the top).
4. **Look at it.** `html_preview` at width 1560 (or headless Chrome). Fix cut images, empty blocks, wrong order.
5. **Number check.** One `sonnet` subagent that did not write the page re-reads every number, date, PR number and card state against the sources (`../metrics/VERIFY.md`) and lists mismatches. Fix them, then `grep -nP '[\x{2013}\x{2014}]|[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}]'` on the file returns nothing.
6. **Hand back.** File path, sections, what the check fixed, open points. Iterate on her edits in place. Do not commit or post anything.

## Hard rules

- No HTML before the proposal is approved.
- Every number traces to a PR, a card, a command output or a file. Say what it counts ("PRs da ML-686 mergeados", not "PRs meus") and whether it was approved or only merged.
- Dates in her local time (UTC-3), format `dd.mm`. GitHub and Kineloop return UTC.
- Never write "corrigido" or "funciona" unless a run in the window shows it; a fix done by someone else says so.
- Leave a section out when the window has nothing for it (for example no review submitted in the window means no Code review section). Ask instead of filling it with older work.
- Cards parados lists only cards that are really stuck. Leave out work she is doing right now, cards whose work is done but the card is not updated (point it out to her in chat instead), and PR-correction housekeeping cards. Ask when unsure.
- No "ainda falta rodar X" notes she did not ask for.
- No API keys, tokens, SSH keys, emails or personal data on the page. Flag a secret found in a transcript so she can rotate it.
- Page text in Brazilian Portuguese, short lines. No em dash, en dash or emoji.

## When something is off

- No Kineloop access: say so, continue with git and sessions, mark the sections that needed cards.
- Card and git disagree (card Backlog, work merged): show both in the proposal and ask which goes on the page.
- Almost no activity: say so and ask whether to widen the window.

## Subagents

Model tiers: HER rule 6. Cursor slugs per chore: `../MODELS-CURSOR.md`.

| Chore | Model | How |
|---|---|---|
| Run the collector, gh queries, find files, crop images | `haiku` | Inline if about 3 calls |
| Summarize Cursor transcripts | `sonnet` | One agent per 6 transcripts |
| Transcribe Kineloop cards | `haiku` | One agent, read only |
| Group, propose, write the page | main session | Needs her answers |
| Independent number check | `sonnet` | Not the agent that wrote the page |
