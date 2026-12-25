# Cam Bench

Cam Bench turns a repeating lift curve into a radial cam. Change the lift. Turn the cam. Watch the pointed follower move, then save the same outline as a dimensioned SVG you can edit.

Built 2026-12-25. Runtime startup diagnostics confirmed that both the build and this README edit used Codex CLI with `gpt-6.3-astra` and high reasoning effort. There is no runtime AI. The page works offline and silently, with no packages, external assets, accounts, telemetry or storage.

## Open and use

Open `index.html` directly in a current browser with JavaScript enabled. No server or installation is needed. The asymmetric sample starts paused at 60° and 10 mm. Changes live in the tab. Reloading restores the sample.

- **Draw** by tapping or pressing the trace area. The nearest 30° point moves to the chosen height. Drag vertically to refine it. The point stays selected for the whole gesture. The two ends share one value.
- **Fine-tune** with the chevrons to select a point and − or + to change its lift by 1 mm. Tab to the plot and use Left or Right to select, Up or Down to adjust, Home for 0 mm and End for 24 mm. Selecting or editing pauses the cam at that point.
- **Try a pattern** with Single rise, Twin lobe or Dwell. Each replaces the whole curve and returns to 60°. Reset restores the opening sample. Undo restores the profile, angle and selection from before the last completed change. One drag counts as one change.
- **Turn** with Play and Pause, or drag the angle slider to stop and scrub. On the slider, arrows move 1°, Shift with an arrow moves 30°, and Home and End go to 0° and 360°. Playback takes 12 seconds per revolution, or 24 with reduced motion enabled. Hiding the tab pauses playback.
- **Read** the orange line as the moving angle and the orange dot below the guide as the contact point. The ring on the trace marks the selected point. The controls below the plot describe that point. The bottom meters describe the current shaft position and follower lift.
- **Export SVG** downloads `cam-bench-study.svg` in its zero-angle orientation, regardless of the viewing angle. Open it in an SVG editor. The closed path `profile`, circle `reference-bore`, construction lines, dimensions and text are separate objects. The Ø12 mm bore is a reference. Print at actual size to retain scale.

## Geometry

Twelve knots prescribe lift in whole millimetres from 0 to 24 above a 30 mm base radius. A periodic cubic Hermite curve uses the harmonic mean of adjacent differences for each slope, with zero slope at a reversal or a flat interval. This keeps each segment between its endpoints. Two equal neighbours produce a dwell. The value and first derivative wrap through zero.

The index starts at twelve o'clock and turns clockwise. A full rotation brings it back to the same point. In SVG coordinates, with positive y down, the rest position of the edge that will touch the tip at angle θ is

```text
r = 30 mm + lift(θ)
x = −r sin(θ)
y = −r cos(θ)
```

Clockwise rotation by θ carries that vertex to (0, −r). The drawing and the moving plate share one closed path of 3,600 vertices spaced 0.1° apart, rounded to four decimal places in mm. Playback and scrubbing use these angles. The trace draws every fifth sample and the cursor uses the current sample. The display scales the drawing and rotates it about the bore. The file uses a 168 × 172 mm page with a matching `0 0 168 172` viewBox. Overall dimensions measure the vertex extents at zero rotation and round to 0.01 mm.

This is a geometry study only. It assumes an ideal in-line point held against the edge. It omits roller radius, inertia, friction, load, wear and contact loss. Steep curves remain editable. No pressure angle, forces, clearances, material or fabrication tolerances are evaluated. The SVG contains straight chords between samples and no scripts, CSS or external dependencies.

## What worked and how to check

The asymmetric sample makes a reversed rotation easy to spot. At 90° the lift is 20 mm. At 270° it is 6 mm. At 315° it is 3.5 mm. Both 0° and 360° give 1 mm. Try raising the right endpoint and scrubbing back to zero. Undo should restore both ends. With Dwell selected, turn from 120° through 210° and watch the follower stay at 22 mm as the index moves.

In headless Chromium, the builder checked playback, scrubbing, keyboard controls, touch editing during playback, Undo, presets and Reset, and validated the export Blob in memory. The builder inspected the instrument and drawing at widths including 320 and 390 CSS pixels and compared transformed edge and tip positions at 13 angles.

An independent reviewer downloaded and parsed saved SVGs in desktop Chromium and emulated mobile Chromium. The closed path matched the rendered path exactly. The reviewer also checked keyboard editing, touch gestures, Undo, playback, Reset and widths of 320 and 390 CSS pixels. A second reviewer independently verified path closure, tip contact and matching rendered and exported paths in Chromium and WebKit, with no overflow at either width. Physical devices and printed scale remain untested.

Seven generated drawings passed XML parsing, covering all three presets, constant minimum and maximum, alternating extremes and an irregular profile. Across 25,200 vertices the largest measured residual after rotating each exported vertex to the follower was below 0.000071 mm. At angles halfway between vertices the largest measured radial difference between a chord and the interpolated curve was below 0.000243 mm. These are numerical observations for those inputs, with no implication for machining accuracy.

Optional browser console checks are available offline.

- `camBench.read()` returns a snapshot with knots, selection, angle, lift and playback state.
- `camBench.test()` checks the current shape and presets. Expect zero node error and overshoot, true seam, samePath, scale and rendered flags, and contactErrorMM and poseErrorMM below 0.0001 mm. The latter compares the current SVG transforms of the tip and the edge.
- `camBench.svg()` returns the exact export text without downloading it.

## Design brief and evidence

The format choice lane is `practical_micro_tool`. The mechanic is to author a periodic lift trace → derive cam geometry → turn the same profile under a visible follower → export a dimensioned SVG. The privacy-safe inspiration was curiosity about programmable mechanical motion.

The hypothesis was that an AI-built spatial simulation could keep a person's editable prescription, moving geometry and editable drawing consistent. One shared outline made that relationship inspectable. The checks above support consistency in this implementation. There was no controlled model comparison, benchmark or speed test. The curator opened the cited creator repositories and notes, the working Riso Lab page and the official launch documentation. Creators’ model attributions remain self-reported.

- [Anthropic's 21 December 2026 release](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) claims improved spatial reasoning for simulation with Opus 5.6. That claim motivated the question.
- [Tiltyard](https://github.com/az9713/opus-5.6-one-shot-game) couples tilt and rolling through shared state, as described in the [December 21, 2026 development writeup](https://az9713.github.io/opus-5.6-one-shot-game/DEV-JOURNEY.html). [Hollowmere's December 21, 2026 creator notes](https://github.com/RezAIT00/agent-demos/blob/main/prompts/hollowmere/generations/opus-5.6-claude-code-team/NOTES.md) describe geometry-driven lighting with substantial WebGPU and download requirements. Cam Bench uses local SVG and canvas.
- [Riso Lab](https://miaai-lab.github.io/Claude-Opus-5.5-100-HTML-Files/049-riso-halftone-lab.html) in the September 2026 Opus 5.5 gallery links authoring controls to a material proof. The [1957 Braun SK4](https://www.die-neue-sammlung.de/en/objekt/radio-phono-combination-stereo-phonosuper-sk4-1) inspired the physical controls and visible mechanism under a clear guard. No reference code, art or interaction was copied.

The design avoids a field guide, branching story, spatial-routing metaphor, top-down room grid, scorecard, readiness check and agent preflight. A cross-view shadow machine would have repeated a recent projection game. Tilt, balance and paper mechanics were also set aside. Cam Bench has no targets, wins, scoring or arbitrary acceptance gate.
