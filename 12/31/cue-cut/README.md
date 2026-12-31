# Cue Cut

A silent desk for rehearsing three stage directions. A paper bird drops a blue dot, a striped cup rolls underneath, and a flag opens. Move one instruction by a tenth of a second and see what changes. Keep the timing you like as a plain text cue sheet.

Built 2026-12-31. Open `index.html` directly in a modern browser, including from a `file://` URL. Everything runs on the page. No installation, connection, account, audio, or local storage is needed.

## Try one edit

1. Start with **Near miss**. Press **Play**. The dot passes the rim at 1.60 s. The cup arrives 0.09 s too late and the dot lands on the floor at 1.80 s.
2. Choose **Inspect rim crossing** to pause at 1.60 s. Press the minus button **Cup slides earlier** once, from 0.90 s to 0.80 s. The cup moves under the dot at that same instant.
3. Choose **Go to start**, then **Play**. The dot now lands in the travelling cup at 1.60 s. The unchanged flag cue at 2.10 s comes half a second after the catch. Press **Flag opens later** once to stretch the pause past half a second.
4. Choose **Export cue sheet**. The browser downloads `cue-cut.txt` with the three current directions in time order, the hit or miss at rim height, cup arrival, landing time and place, and the flag's timing relative to that landing. The sheet describes the whole script even when the playhead is at zero.

## Controls and labels

The desk starts paused for everyone, including readers who prefer reduced motion. Only pressing **Play** or **Replay** starts playback. Use Tab to move between controls, Space or Enter on buttons, and the arrow keys on the slider and preset menu.

| Control | What it changes |
| --- | --- |
| **Play**, **Pause**, **Replay** | One button changes its name with playback. Play continues from the current position. Replay starts again at the end of the five-second scene. |
| **Go to start** | Pauses and rewinds, keeping all edits. |
| **Scrub scene** | Drag or use the arrow keys in 0.01 s steps. Home and End take you to the limits. The short colored strokes show the fall, slide and flag opening, from top to bottom. Each dot marks the start of an action. |
| **Bird drops earlier**, **Bird drops later** | Move the release between 0.00 and 3.60 s. The moving beak sets the drop line. |
| **Cup slides earlier**, **Cup slides later** | Move the start of the slide between 0.00 and 3.80 s. |
| **Flag opens earlier**, **Flag opens later** | Move the start of the reveal between 0.00 and 4.50 s. |
| **Inspect rim crossing** | Pause when the dot's center reaches the rim. At widths up to 780 px, the stage scrolls into view without animation if needed. After changing the bird cue, press again to jump to the new crossing. |
| **Preset** | Load **Near miss**, **Clean catch**, **Early reveal** or **Long pause** at zero. Try the early flag before the bird lets go, or hold the flag back after a catch. **Custom** indicates an edited combination. |
| **Reset** | Restore Near miss and rewind. |

The minus and plus buttons change one cue by 0.10 s, pause playback and keep the playhead in place. **Cue note** updates immediately. All three cues remain editable in every preset. Edits last until you reload, reset or select another preset.

## Why a rehearsal desk

Telling someone to slide the cup “just in time” leaves a lot to interpretation. Freezing the crossing and moving the instruction makes the margin visible. It also reveals a second decision. A catch happens sooner than a floor landing, so the same flag cue can feel different without moving it.

The lane is `writing_or_decision_aid`. The thing being edited is a set of stage directions. The mechanic is to retime a specific instruction, rehearse the changed sequence, inspect the contact and overlap, then export the chosen directions. A long pause or a miss might be exactly the joke you want. There is no score or required ending.

I chose this over an adjustable gait diagnostic. Tuning geometry to reveal a hidden effect felt too close to Hidden Grain, Lightspill and One Sheet Stage, and watching for a missing moment risked repeating Between the Frames. Cue Cut also leaves out Hold the Line's word breaks and pass/fail proof, and Borrowed Seconds' grid, routes, timer pressure, doors, plates and past-self controls.

Other formats explicitly avoided include a field guide, zine, atlas, branching story, node map, router, launch or readiness checklist, scorecard, generic AI-agent preflight, filmstrip of sample frames and baked video. One illustrated stage, a timing rail and three paper strips keep the same reading order on phones and desktops.

## Authorship, runtime and limits

Hermes verified in `turn_context` that Codex CLI ran `gpt-6.3-astra` with `high` reasoning. The SVG cutouts, print textures, motion equations, scripts and note wording are part of `index.html`. The page runs without a model, external assets, API calls, telemetry or recorded footage.

A script check with simulated controls confirmed that every hint points to an enabled button across all 66,378 cue combinations. With Bird at 3.60 s, Cup at 0.80 s and Flag at its 4.50 s limit, the hint suggests moving the flag earlier. This check did not measure browser layout.

- One fixed stage and three editable start times. The artwork, paths, speeds and cue wording are fixed. The text download is a direction sheet. There is no import, project saving or video export.
- The bird carries the dot horizontally until release. A vertical quadratic fall takes 0.60 s to reach rim height. The cup slides left on a smooth ease over 1.20 s. At crossing, the dot's center must be within 73 drawing units of the cup center. The calculation ignores the dot's radius, horizontal momentum, the handle and side collisions.
- On a catch the dot settles inside the moving cup. On a miss it hits the floor 0.80 s after release, bounces twice and rolls to rest in front of the cup. The first floor contact counts as landing. The note measures when the leading rim reaches the drop line, rounded to 0.01 s. The contact test uses the unrounded positions.
- The flag takes 0.40 s to unfold. Its start before landing spoils the reveal, from landing through 0.50 s afterward punctuates it, and beyond that reads as late. Those descriptions are editorial conventions. The flag has no effect on the catch.
- Every pose comes from the current cue times and playhead. Scrubbing backward rebuilds the same pose. Presets supply only times. The illustration uses a repeatable pattern of ink flecks.

## Public references

These dates and links come from the supplied discovery notes. They are reading material only. The working hypothesis is that code-authored motion can expose its own assumptions well enough to let a writer rehearse an instruction. This is a single design experiment, with no trend, benchmark or model comparison implied.

- **2026-12-21** — Simon Willison's [motion write-up](https://simonwillison.net/2026/Dec/21/claude-5-6/) and the [interactive HTML example](https://static.simonwillison.net/static/2026/sfo-stands-up-opus-5.6/index.html) show linked motion with support and center-of-mass information exposed. Cue Cut makes the rim crossing inspectable.
- **2026-12-13** — Willison's [account of a custom renderer](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) describes turning still panels into moving scenes and exporting video. Here the timing decisions stay editable through rehearsal.
- **2026-12-14** — The [svgdiagram repository](https://github.com/tonyzedginidze/svgdiagram) was created on this date. It illustrates the separation between authored data and deterministic rendering.
- **2026-12-21** and **2026-12-11** — [Anthropic's announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) and [OpenAI's announcement](https://openai.com/index/introducing-gpt-6-3-astra/) give the visual and spatial capability context behind the hypothesis.
- **1949** — The National Film Board of Canada's [Begone Dull Care](https://www.nfb.ca/film/begone_dull_care/) was a reference for direct-painted texture, shape, asymmetry and fluid movement only. No imagery, frames, music or soundtrack were reused.
