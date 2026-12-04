# Default format

The look comes from `template.html` (based on the Kinebot product decks): a fixed 1600x900 stage scaled to the window, Lato and JetBrains Mono, blue palette (`--p500` #002FBB, `--p800` #00144F), orange for risk (`--or700`), green for right answers (`--ok`), a light gradient background. Copy it, replace the example slides and delete the blocks the deck type does not use (see the type table in `SKILL.md`). Do not mix in another deck's CSS.

## Slide anatomy

- `.sh` header: `.kicker` numbered by section ("02 · Método") and `h2` with the finding, plus an optional `small` grey subtitle for the qualifier.
- Content starts at top 160 px and ends above the 52 px footer (about 640 px tall, 1472 px wide). Size image grids by height: three rows of 16:9 frames fit at about 300 px wide, wider frames run under the footer.
- `.foot`: logo, deck name, key hints, mode and counter. Nothing else.
- Reveal order: every block has `class="an" data-i="N"`; same N appears together. Diagrams and charts animate per group.

## Blocks

| Block | Use | Markup |
|---|---|---|
| Cover | Only the question as title (key word in `span` blue) and a small drawing of the topic on the right. Logo and the kicker with name and date above the title. No sub line, no chips | `.title-slide`, `.title-wrap`, `svg.hero` |
| Side cards + chart | A finding with one hero number | `.side` (470 px), always in this order and colors: white `.card` with `.kv` and `.kl`, then an orange `.warn` card for the caveat, then a yellow `.ex` card "No exemplo" with a specific title. `.chartbox` on the right with `.legend` right above the `svg` |
| Diagram | Method, pipeline, who sees what | `svg.dg` filled by `renderDiagram(id, {boxes, edges})`; box kinds `web`, `api`, `db`, `ai`, `ok`, `err`, `note`, `box` (group). Boxes are only steps of the flow; a baseline or remark goes in a `.sidenote` under the diagram, never in a box |
| Example | The running example | Top row: the player on the left (about 540 px) and, on the right, a description card and a yellow `.ex` card. Bottom: `table.extable` in a full-width card (Referência vs each source, `td.ok` and `td.no`) |
| Example tie | One line on a later slide | `.card.ex` with `h3` tag "No exemplo" |
| Image grid | Real frames side by side | `.card` with `.fgrid`, captions `figcaption.ok` / `.bad`; every image gets the full-screen arrows |
| Video | The running example, so people see it themselves | `.vplayer`: click the video to play or pause (a round play icon shows while paused), controls drawn over the video on a transparent gradient that appear only on hover (full-screen arrows on the top right, scrubber, time and 0,5x at the bottom, and `.vmarks` buttons) that jump to the key seconds (`data-t`) |
| Closing: proposal | Research and decision decks | `.side` "O que sabemos" with two `.kv.sm` cards, `.prop` dark card with numbered `.it` rows |
| Closing: takeaways | Explainer, training, product | `.cards3` with three ideas, a `.gc` card with where to see more |
| Closing: next steps | Status | `.steps` rows with `.sc.done`, `.now`, `.next`, `.block`, owner and date |

## Media

Every deck HER builds, in any format, shows videos in the player and gives every image the full-screen arrows. `template.html` already has both. Another format (recap's, or an old deck) takes them from `media.html`: its style goes into the deck CSS, the `#lb` div right after `<body>`, the `.vplayer` block where the video goes, and its script before the navigation code. Then wire the navigation: the slide change calls `pauseAll()` and `closeLb()`, the click handler ignores `a, .vplayer, .zwrap, #lb`, and the keydown handler closes the full-screen image on Escape and ignores keys while focus is inside a player.


- Videos live in `video/<id>.mp4` next to the deck, images in `img/`. Production videos come from the stage console (`https://console.stage.kinebot.com.br/videos?q=<file_id>`, she signs in). Opening a preview tab there and running `fetch('/api/videos/<file_id>/download?kind=original')` into a blob with an `<a download>` click saves it to `~/Downloads`; move it into `video/`. Every download is logged in the console audit. Use the face-blurred version when the deck leaves the team.
- Mark buttons name the moment and the second ("Squat 1,6 s"), and pause on that frame.
- Any `img.zoomable` or `.fgrid img` gets the same full-screen arrows as the video, on its top right, shown on hover. Only the arrows open it, in real full screen (the image fills the screen, caption at the bottom); the shrink arrows or Esc close it. Clicks on the player or an image never change slide, and the slide change pauses every video.
- If the video file is missing, the player says where to put it instead of breaking the slide.

## Charts

- `groupedCols(id, {labels, series, max, ref, refN, refLabel})` draws grouped columns at 960x560. A reference line (`ref`) spans the first `refN` groups only when it applies only to them.
- Values on top of the bars, axis labels in plain words, legend in HTML above the svg.
- Gray for the baseline (chance, most common answer, the current system), blue for the thing being proposed, orange only for risk.

## Text

- Title up to about 12 words. Card text up to about 25 words. Words per slide under 60 outside charts.
- One hero number per slide in `.kv`; unit or "of what" right below it.
- Units after a space, decimal comma, `→` for before and after, `x` for versus in numbers.
