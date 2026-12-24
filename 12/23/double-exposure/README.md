# Double Exposure

Bonus Daily Dream · 23 December 2026

[Play online](https://joshledgard.github.io/ElectricSheep/12/23/double-exposure/), or open **index.html** directly in a current browser with JavaScript enabled. It runs from `file://` with no server, build step, downloads or account. The game and all its artwork are in that one file. Refreshing starts a fresh session.

## Format choice

The lane is **`game_or_puzzle`**. The mechanic is continuous rotation of one rigid 3D sculpture against two simultaneous, fixed orthographic targets.

**Is it possible to turn cross-view visual consistency into intuitive play?** The inspiration is curiosity about how two viewpoints constrain one object. A disc can almost disappear edge-on in one print while filling the other. Dragging lets a player discover that relationship before learning any angles. Each move has two visible consequences, and the images themselves determine whether the exposure works. A useful playtest would check whether someone can use the second sheet to resolve an ambiguity in the first before asking for angles.

The ivory worktable, strong blue slips, pale shapes and offset ink edges evoke photograms. A finished pair preserves the player's particular solution. There is no timing pressure.

## How to play

1. Drag on the sculpture. Left decreases **Turn** and right increases it. The first commission uses Turn alone. From plate 02, up increases **Tilt** and down decreases it. A diagonal drag changes both. The surrounding page remains available for scrolling.
2. Watch the white shapes on A (front) and B (side). The dashed orange outlines stay fixed. Pale blue inside a target shows missing coverage. White outside it also counts against the match. The small mark on each bar is the 92% threshold.
3. Use the round arrow buttons or focus the sculpture with Tab and use the arrow keys. Each tap or keypress goes to the next 5° stop in that direction. After a drag ends at +42°, for example, left goes to +40° and right goes to +45°. Shift plus an arrow key moves 1°. Turn ranges from −90° to +90° and Tilt from −60° to +60°. A drag across one full stage canvas width corresponds to 154°. Dragging is continuous, with rounding to the nearest degree on release.
4. **Hint** shows signed directions. **Angles** gives the target readings. **Hide hint** clears them. These controls leave the sculpture in place.
5. Select **Expose** when both sheets reach at least 92%. A miss tells you how many percentage points the lower sheet needs. Success removes the guides and fixes the current pair in the print strip. Select a pair to inspect it. Choose **Next plate** to continue, then **View series** after the last exposure. **Play again** clears the series.
6. **Reset plate** restores the current starting pose and clears its hints and any exposure for that plate. Earlier pairs stay in the strip. Escape or the close button dismisses either dialog.

## Public UI verification

Start each row from a fresh plate or use Reset plate. Each count is a separate tap of the visible arrow button or press of the corresponding arrow key without Shift. For keyboard-only play, Tab to the sculpture, use the sequence, then Tab to Expose and press Enter. The next action receives focus after a successful exposure. The exact poses below give 100% on each sheet. Some nearby poses also pass.

| Commission | Start Turn / Tilt | Start A / B | Exact Turn / Tilt | Touch or keyboard sequence |
| --- | --- | --- | --- | --- |
| 01 Cantilever | +50° / 0° locked | 69% / 62% | +10° / 0° | Left × 8 |
| 02 High Tide | −30° / −20° | 67% / 59% | +5° / +15° | Right × 7, Up × 7 |
| 03 Semaphore | −35° / +30° | 65% / 54% | −65° / −15° | Left × 6, Down × 9 |

Stable selectors for exercising the UI without editing state

| Purpose | Selectors |
| --- | --- |
| Current plate, focus target and draggable SVG path | `#work[data-plate="01"]`, `#stage`, `#handle` |
| Angle controls | `[data-step="left"]`, `[data-step="right"]`, `[data-step="down"]`, `[data-step="up"]`, `#yaw`, `#pitch` |
| Sheets, readings and feedback | `#paper-a`, `#paper-b`, `#score-a`, `#score-b`, `#message` |
| Main actions | `#help`, `#reset`, `#hint`, `#expose`, `#next` |
| Prints and replay | `#strip [data-print="01"]`, `#viewer`, `#collection`, `#gallery`, `#replay` |

## How the images work

Each original sculpture is an assembly of extruded polygons with fixed local coordinates. Rings and the pierced sail have real inner walls. Every frame rotates those vertices about the vertical axis, then about the fixed horizontal axis. The oblique stage view uses a software depth buffer, face shading and a small depth-based shading effect. A traced stage silhouette defines the pointer hit area. Pointer capture keeps the drag active when the finger moves off that area.

For a transformed point `(x, y, z)`, the two parallel projections use `(x, y)` and `(−z, y)`. The paper origins and scale stay fixed. A scanline rasterizer unions the projected face spans into two 300 × 400 binary masks. The authored target pose goes through the same process once at the start of a plate. Contour tracing and simplification are for drawing. They preserve visible holes, and ink color, grain and registration strokes have no influence on the score.

Each displayed percentage is the floor of `100 × intersection area / union area`. Both percentages must meet 92 independently. No angle-distance test enters the decision. One sheet can improve while the other worsens, particularly when moving one axis at a time. The hints point toward one known solution. The game has no light transport, chemical model, perspective in the prints or physical exposure duration. The sheets represent only orthographic silhouettes.

## Hermes research and evidence limits

These dated observations come from the supplied Hermes research brief. Hermes inspected the research links. The build CLI did not browse them independently.

- **21 December 2026** — [Anthropic’s Opus 5.6 and Sonnet 5.6 release](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) claims improvements in spatial and visual simulation. This is the vendor's claim.
- **Inspected 23 December 2026** — [Tom Reilly’s creator repository](https://github.com/thom-reilly/opus-demos) credits Opus 5.6 and exposes engine and physics code. His [running V8 example](https://tomreilly.dev/v8/) exposes sectioning and part manipulation. Inspectable code and interaction support examining how the geometry behaves. Model attribution comes from the creator.
- **23 December 2026** — [RezAIT00’s World Slices XL team example](https://rezait00.github.io/agent-demos/#world-slices-xl-blender) links original Blender sources, stills and a film. It is an authored, offline-rendered work presented through playback. It provides no evidence of live gameplay. Model credit is creator-reported.

These examples motivate an inspectable browser experiment in model-assisted geometry across viewpoints. They establish no comparative model performance. Here the test is whether a single 3D change produces two consistent images that a player can reason about. Intuitiveness still needs a human playtest.

Art direction references supplied 23 December 2026 include [The Met, *Fotogramm* (1922)](https://www.metmuseum.org/art/collection/search/265275) and [V&A, *Cameraless photography*](https://www.vam.ac.uk/articles/cameraless-photography). They informed the graphic contrast and printmaking premise. No source artwork, demo code, meshes or media were used.

## Authoring and privacy

Model-assisted authoring used Codex CLI **`gpt-6.3-astra`** with high reasoning effort, as specified in the invocation. There is no AI in the browser. All meshes, masks and textures are generated by the page. No dependencies, network calls, audio, analytics, storage or personal data. The current session lives in memory only. There are no timers, inertial movements or automatic animations, including under reduced-motion preferences.


## Checks and remaining limits

- Parsed the saved inline JavaScript in Node. Checked for duplicate element IDs, missing referenced IDs and external resource or persistence hooks.
- Ran the actual mask and contour functions over all 1,887 combinations of the 5° stops. Every view produced a nonempty mask and contour. Respectively 2, 1 and 3 poses passed on the three plates. All starts failed, and all authored solutions matched exactly. Both percentages increased at each of ten equal sampled moves straight from each start toward its goal. This does not guarantee monotonic scores on arbitrary paths.
- Exercised the page handlers with in-memory DOM and canvas stand-ins. Simulated keyboard, button and pointer sequences each completed all three commissions and replayed. Also checked a failed exposure, both hint levels, the first plate's tilt lock, a fine key step, an off-stop nudge, a passing exposure at +12° on plate 01, reset after exposure and opening collected pairs. Inspected raster previews of the three sculptures and projections.
- The builder’s harness was not a browser. It skipped browser painting, layout, native focus and hit testing.

### Independent browser QA

Hermes and the reviewer verified the game offline in Chromium on desktop (1440 px, mouse drag and keyboard) and with emulated touch (390 px, actual touch events). In both configurations, they solved all three plates through the public UI with 100% on both sheets. Both projections moved during drags. Failed exposure, hints, print preview, the six-print gallery and replay all passed. There were no JavaScript errors or external requests.

There was no horizontal overflow at 320, 360, 390 or 430 px. On short phones, players may need to scroll to reach **Expose**. QA did not include a real device, a screen reader or a first-time player.
