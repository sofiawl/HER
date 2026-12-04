# Audience review

Run as someone who did not do the research and sees the deck once. Input: the deck HTML (text per slide, chart titles, legends) and the roteiro. Output: findings per slide, worst first, each as `slide N · check · problem · fix`. End with the main point as you understood it in one sentence and what you think the audience should do or know after it. If those two differ from the author's, that is the top finding.

## 1. Is the point clear

- After the last slide, can you say the main point in one sentence and the decision asked?
- Does every content title state a finding that serves that point? A title that is a topic, or two findings in one, is a finding.
- Does each slide carry one idea and one hero number? Two competing numbers of the same size, or a number with no unit or no "of what", is a finding.
- Does the closing slide fit the deck type (`SKILL.md` type table), repeat the main point and say what to do or know next?

## 2. Will the audience get it

- Mark every term the audience may not know (kappa, AUC, piso, p-value, PDI, internal model names, variant letters). Each needs a plain replacement or a definition on the same slide.
- Mark words that can be read two ways ("referência" of what? "acerto" against what?).
- Is the method shown as a picture (who sees what, compared with what) rather than paragraphs?
- Is it said once that the reference is one person's labels, when it is?
- Read each chart alone: does the title say what is measured, is the legend next to the bars, is the baseline (chance, most common answer) shown and named in plain words?

## 3. Too much text

- Count words per slide excluding chart labels. Over 60 is a finding, over 90 is serious. Text that is speech belongs in the roteiro.
- More than 3 cards or 4 bullets on one slide is a finding.
- A footnote with method detail (who classified, how) moves to the roteiro.
- Repeated sentences across slides: keep the first.

## 4. Examples

- Is there one real case followed through the deck (its own slide after the method, then short "No exemplo" ties)?
- Which findings have no case, image or concrete number behind them? List them with a candidate example if the source has one.
- Does each image prove what its slide says (real run, not decorative)?

## 5. Roteiro

- Same order as the slides, topics not paragraphs, one line per thing to say.
- Total time close to the target (default 10 min).
- Nothing on the slides that the roteiro never explains, and no roteiro topic about something the slides dropped.

## 6. Mechanical

- No em dash, en dash or emoji: `grep -nP '[\x{2013}\x{2014}]|[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}]'`.
- Balanced `<div>` and `<section>` counts, script passes `node --check`.
- No keys, tokens or emails in the HTML.
