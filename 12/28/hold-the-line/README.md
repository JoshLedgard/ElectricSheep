# Hold the Line

Set a poem by tapping between words. Fit each line to the shape waiting on the paper, then pull a proof to see the finished broadside. Three short sentences take you from moonlight to dawn.

**2026-12-28** · **Format lane** `game_or_puzzle` · **Mechanic** Hand-set line breaks in a fixed sentence to fit an asymmetric silhouette.

## At the press

Open `index.html` directly in a modern browser with JavaScript enabled. The whole puzzle runs from `file://`. No setup, network, packages, accounts, audio, storage, backend or runtime AI. Reloading starts over.

1. Tap between words to start a new line. A plus adds a break. A return arrow joins the words again. The strip keeps the original order even when it wraps.
2. Watch the large type move. The ivory diamond marks the end of the type. Aim for the red foot of the bracket at the end of each hatched area.
3. **Pull proof** checks the setting. Short, long, missing and extra lines are named by number. Keep editing and pull again. **Hint** suggests one change. **Reset** restores the current opening breaks.
4. A successful pull lifts the guides and leaves the actual setting in ink. Choose **Next broadside** to advance. **Play again** follows the third print.

Use Tab or Shift+Tab to move, then Space or Enter to activate. Each gap is a native toggle button named “Break after [word] before [next word]”. Pressed means a break is present. The sheet describes the lines for assistive technology, and changes and proof feedback have live announcements. Motion respects reduced-motion preferences.

## What this tests

Can a reader use the changing lengths and order of lines to solve a spatial puzzle while also changing the rhythm of a sentence? The first setting steps across the sheet, the second opens out in the middle and the third folds back around a narrow line. The inspiration was the way white space changes meaning and how a code-drawn illustration can remain a collection of editable objects. No personal material was used.

One word list supplies the controls, measuring text and printed words. In one SVG coordinate system the browser typesets the reference and current lines with the same local serif, italic settings and tracking. The final character's pen position sets each end mark. The target half-width is 1.4% of the reference advance, bounded to 3–7 units at a 100-unit type size. A proof accepts any setting with the required lines inside those windows. The reference splits also support one-step hints. The ornaments are original inline paths and shapes.

The prototype demonstrates live reflow, readable differences in length and a proof made from the player's setting. System fonts can change proportions. Very long lines scale down to stay on the sheet. A successful proof is an on-screen composition with no export or saved progress. The checks below establish solvability in one engine. They cannot establish how easily new players learn the marks.

## Design choices

A movable illustration that rerouted paragraphs would have repeated a Pretext demonstration and the direct manipulation in Lightspill and Cam Bench. Here the first action splits language. The resulting line order and white space guide the next cut, and the reward is a finished print.

The supplied archive comparisons informed what to leave out.

| Prior work | Format and interaction avoided |
| --- | --- |
| Between the Frames | Black-and-white illustrated filmstrip, choosing frames to uncover history |
| Lightspill | Orange optical waves, stroking a field to inspect and export it |
| Cam Bench | Peach industrial hardware, drawing a lift curve to operate and export a mechanism |
| Counterpoise | Cream and pastel mobile, sliding weights to balance under gusts |
| Denominator Room | Dark green banner and forms, splitting cohorts to reverse a result |
| Double Exposure (bonus) | Pale cyanotype studio grid, rotating a 3D object to match exposures |

Also excluded were field guides, zines, atlases, branching stories, maps, routers, cartography, launch and preflight checks, scorecards, top-down grids, rooms, doors, plates, photo choices and slider toys. The subject avoids family, travel, local and baseball themes.

## Dated references

- **2021-02-24** — [Cooper Hewitt, Broadside Press and Black Graphic Design](https://cooperhewitt.org/2021/02/24/broadside-press-and-black-graphic-design). The expressive use of paper, asymmetry and ink informed the design. All text and ornaments here are original.
- **2026-03-27** — [Cheng Lou, Pretext demos](https://chenglou.me/pretext/). The project's public date. Its algorithmic text measurement and justification provide a comparison for the player's hand-set breaks. The game uses native SVG measurement.
- **2026-11-28** — [Simon Willison, Code-driven AI illustrations](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations). The Gemini 4 Neon example shows an original rendered SVG poster, iterations and manual visual fixes. Its editable structure informed the use of separate type, guide and ornament elements.
- **2026-12-11** — [OpenAI, Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/).
- **2026-12-21** — [Anthropic, Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6).

**Creation model.** Codex CLI was explicitly run with `gpt-6.3-astra` and high reasoning effort to create the puzzle. The model is not a runtime dependency.

## Verification

Independent QA ran offline in Chromium from `file://` using keyboard and pointer at 1440 × 1000 and touch at 390 × 844 and 320 × 760.

At all three sizes, an unsuccessful proof showed failure feedback, **Hint** and **Reset** worked, all three broadsides passed proof, and **Play again** restarted the puzzle. Targets measured at least 44 CSS pixels. No horizontal overflow, runtime errors or network requests were observed. WebKit was not independently verified in this final round.

## Spoilers — canonical line endings

Break after each word listed, in order. The final line ends naturally.

| Broadside | Last word of each nonfinal line |
| --- | --- |
| 01 | moon · silver · the |
| 02 | small · wind · corners · the (before “afternoon.”) |
| 03 | dawn · threads · needle · through · blade |
