---
name: pipa-talk
description: >
  Build or review a presentation so the audience gets it: one clear point,
  little text, real examples followed through, plain words, and a roteiro in
  topics. Default visual format is the Kinebot pipaTalk deck (1600x900, Lato,
  numbered kickers, cards, animated reveals). Other skills reuse it and
  override the format and purpose (/her:recap). Triggers: "/her:pipa-talk", "pipaTalk", "pipa talk",
  "make a presentation", "build the deck", "apresentação", "slides for this
  report", "review this presentation", "will the audience get it", "is the
  point clear", "too much text", "revisar apresentação".
argument-hint: "[build|review] <report, research folder, notes or deck path>"
---

Mode: professor.

Reference files: `FORMAT.md` (default layout and blocks), `template.html` (one example of each block, logo, navigation), `REVIEW.md` (the audience review), `../metrics/VERIFY.md` (verification gate). Last good example: `~/ObsidianPipa/Efforts/On/dia 3/Apresentação Jev seleção de ciclos de levantamento/jev-selecao-ciclos-levantamento-formato-novo.html`.

## Modes

- **build** (default): from a report, a research folder or notes to a deck plus its roteiro.
- **review**: read an existing deck and its roteiro, return the findings of `REVIEW.md`. Never edits unless she says so.

A skill that reuses this one (for example `/her:recap`) keeps its own format and purpose and takes the rest from here: the plan rules, the audience review and the roteiro.

## Inputs

- Source: report PDF or LaTeX, research folder, notes. Extract text with `pdftotext -layout` into the scratchpad.
- Audience: who watches (default: product, dev and leads who did not run the research) and what they should do or know after it. Ask once if unclear.
- Deck type, which sets the closing slide and whether a running example is needed:

| Type | Ends with | Running example |
|---|---|---|
| research | "O que sabemos" + proposal (`template.html` slide 6) | yes |
| decision | options compared + recommendation (slide 6, proposal names the option) | yes, one per option when they differ |
| explainer, training, product | three ideas to take away + where to see more (slide 7) | yes, a walkthrough of one real case |
| status | done, in progress, next, blocked, with owner and date (slide 8) | only if a result is shown |

  Delete the closing slides that do not apply. Mixed decks pick the closing of their main purpose.
- Output folder: the one she names, else next to the source. Deck `<slug>.html`, roteiro `Roteiro <title>.md` in the same folder. Images in `img/`.

## Flow (build)

1. **Point.** Write the main point in one sentence and what the audience should do or know after it (a decision for research and decision decks). If you cannot, ask before planning.
2. **Pick the running example.** One real case from the data (a video, a run, a user) that shows the main finding. It gets its own slide after the method, with the video in the player when there is one, and a short "No exemplo" box on every later slide where it fits. Pull its numbers from the raw files, not from memory.
3. **Plan in chat.** Per slide: kicker, title (a claim, not a topic), the one number, the visual, the example tie-in, and the source of each number. At most 7 content slides plus cover. Send it with `send_to_user` and **stop for her OK**.
4. **Build.** Copy `template.html`, replace the example slides, follow `FORMAT.md`. Keep the logo as inline base64.
5. **Look at it.** Render at 1600x900 (headless Chrome, or `html_preview`; if neither works, ask her for screenshots). Fix overlaps, cut text, legends far from charts.
6. **Audience review.** One `sonnet` subagent that did not write the deck runs `REVIEW.md` as an outsider. Fix what it finds, or list what you did not fix and why.
7. **Number check.** One `sonnet` subagent re-reads every number on the slides and in the roteiro against the source (`../metrics/VERIFY.md`).
8. **Roteiro.** Topics per slide in slide order, the time in brackets, bold for emphasis, about 10 minutes total. One line per thing to say. No paragraphs.
9. **Hand back.** Paths, slide count, the main point line, what the reviews changed, open points. Iterate on her edits in place.

## Flow (review)

Read the deck HTML and roteiro, extract the text per slide, then run `REVIEW.md` with a `sonnet` subagent (the main session only reviews if she asks for a quick one). Report findings per slide, worst first, each with the fix.

## Hard rules

- Every number traces to a file or a command output. Say what it counts.
- Title of a content slide is the finding ("O Jev custa 7,2 vezes menos por vídeo"), not the topic ("Custo").
- No jargon left undefined: replace statistical terms with plain ones when possible (AUC becomes "entre uma boa e uma ruim, quantas vezes dá nota maior à boa; por sorte 50%"). Variants get names, never letters (a/b/c).
- Say once, early, when the reference is one person's labels.
- The closing slide follows the deck type. In research and decision decks: "O que sabemos" on the left (two numbers), the proposal in a single column on the right, no "O que não sabemos" and no "Para decidir hoje" unless she asks.
- No subtitle line in the footer, the source goes in the roteiro.
- Cover: only the title and the drawing (plus logo, name and date). No subtitle line and no chips.
- Text in Brazilian Portuguese, decimal comma. No em dash, en dash or emoji.
- Faces in real frames stay blurred.
- Every video plays in the player (controls over the video that appear on hover, moment buttons, full-screen arrows) and every image has the same full-screen arrows (`FORMAT.md` Media). This holds in skills that override the format.

## Subagents

Model tiers: HER rule 6. Cursor slugs per chore: `../MODELS-CURSOR.md`.

| Chore | Model | How |
|---|---|---|
| Extract text, copy images, render, character checks | `haiku` | Inline if about 3 calls |
| Pull the running example's numbers from raw files | `sonnet` | Read only |
| Plan, write slides and roteiro | main session | Needs her answers |
| Audience review (`REVIEW.md`) | `sonnet` | Not the agent that wrote the deck |
| Independent number check | `sonnet` | Not the agent that wrote the deck |
