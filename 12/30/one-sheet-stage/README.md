# One Sheet Stage

Turn one sheet of A4 paper into a little theatre. Move a pair of cuts, watch the striped roof and arched front fold out together, then download the drawing for that exact stage.

2026-12-30 · Lane `practical_micro_tool`

**Mechanic.** Drag cut endpoints, fold the linked sheet, and export the actual-size pattern.

## Open and try it

Open `index.html` directly in a modern browser. Everything runs locally, silently and offline. No installation, server, account, storage, upload or network connection is needed.

The opening view shows three steps at 90°. Try **1 step** for a first build. Set **180° Flat** to find the striped panel above the spine and the arch below. Choose **90° Stage** to see the stripes become the roof. **0° Closed** shows the unprinted outside, with the steps tucked inward.

- **Edit a step.** Tap or click its number on the cream plan. Drag any blue endpoint dot. Horizontal movement changes the distance between cuts. Vertical movement changes how far they reach on both sides of the spine. The other three dots follow by symmetry. Use **Width** or **Depth** to adjust just one dimension.
- **Compare.** On desktop the preview and plan sit together. On a phone, use **Edit cuts** and **View stage** to jump between them, or scroll. Drag **Page angle** through any whole degree from 0 to 180. Nothing moves without input.
- **Keyboard.** Tab or Shift+Tab between controls. Activate buttons with Enter or Space and jump links with Enter. Use the arrow keys for 1 mm or 1° changes and Home or End for the limits. The numbered buttons and two dimension sliders provide the same edits as dragging. Open **How to fold** with the book button and close it with Escape.
- **Switch patterns.** Each of the three layouts keeps its edits in memory while the page is open. Switching retains the page angle. **Reset** restores all three layouts and returns to the opening view. Reloading also discards edits.

## Make the paper stage

1. Choose **Download SVG** (the **SVG** button on a phone). The file always contains the flat artwork and current construction marks. The pale plan, numbers and blue handles are editing aids. The preview angle has no effect on the template.
2. In an SVG-capable application, use landscape A4, **297 × 210 mm at actual size**. Turn off fit-to-page and any automatic enlargement. Measure the entire 50 mm ruler between its outer ticks before cutting. If it measures incorrectly, correct the scale first. The decorative ink reaches the edges, so printers with margins may crop some trim. The sheet itself stays A4.
3. Use paper that creases easily. Put it on a cutting mat with the artwork up and the sun at the top. For the unedited one-step layout, expect **two cuts 88 mm apart, each 96 mm long**, crossing the horizontal spine 105 mm from the top. With a ruler and suitable cutting tool, cut along the centre of each solid vertical construction line from endpoint to endpoint. Keep the horizontal connections intact. Leave all decorative outlines and the scale alone.
4. Use a blunt scoring tool and straightedge on the horizontal fold marks. As seen from the art side, a **valley** (dashes) sinks away from you and a **mountain** (dash-dot) rises toward you. Make valleys along the spine outside each pair of cuts and across the top and bottom cut ends. Reverse the short spine section between each pair into a mountain.
5. Bring the outer edges together with the art inside. Reach behind each cut strip and ease its middle ridge toward you while the end creases bend the other way. Close slowly, flatten the creases, then open to 90° with the star border nearest you. The roof should be level and the arch upright. If a step stays behind the wall, recheck the middle fold before applying pressure.

## How the sheet moves

Every layout has fixed step centres along the long axis. Width moves the cuts equally about a centre, leaving at least 10 mm of intact paper between steps and at the sheet edges. Width starts at 48 mm minimum and its maximum depends on the neighbours. Depth ranges from 26 to 52 mm. Each cut is twice that depth. These editing limits keep the controls usable and the folded ridge within the 105 mm half-sheet.

For a cross-section perpendicular to the spine, take unit vectors **F** along the floor and **B** along the back. In the section plane they are `(1, 0)` and `(cos θ, sin θ)`. A step of depth `d` runs from its back hinge at `dB` to the ridge at `d(B + F)`, then to the floor hinge at `dF`. The two moving edges are exactly `dF` and `−dB`. Their lengths stay constant.

At 180° the ridge is on the spine and the whole sheet lies in one plane. At 90° the step is as tall as it is deep. At 0° the two halves coincide and the ridge reaches `2d`, at most 104 mm from the spine.

Native JavaScript projects these rigid surfaces into SVG. The viewing angle changes with the opening so the outside becomes visible near closure. The renderer splits the sheet at the cut positions, draws the farther strips first and leaves the step sides open. The artwork is original SVG geometry clipped to the paper. Wide fronts can gain extra arches. The proof and download use the same positions and fold types. The exported viewBox gives one drawing unit per millimetre.

## Why this format

The flat plan and folding preview share the same cut positions. On a phone or desktop, you can see how each edit changes the stage before you print the pattern.

## Research notes

These references provided design inspiration for showing how a flat drawing becomes a moving object. This project does not compare models.

- **2026-12-21** — [Anthropic release](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). The release claims improvements in spatial simulation and 3D authoring.
- **2026-12-21** — [Simon Willison’s account](https://simonwillison.net/2026/Dec/21/claude-5-6/) and [linked demonstration](https://static.simonwillison.net/static/2026/sfo-stands-up-opus-5.6/index.html). Linked rigid shapes constrain the motion. The account explicitly distinguishes simulation from fiction.
- **2026-12-22** — [Pelican run](https://xpy.me/en/posts/tech/opus-5-6-pelican-baseline) and [stand-alone viewer](https://xpy.me/usr/uploads/widgets/pelican-opus56/v1/index.html). Code-authored shapes move together, with viewer orbit and no downloaded shapes.
- **Recorded access date 2026-12-30** — [Qwinty’s lace-glove-webgpu](https://github.com/Qwinty/lace-glove-webgpu). Detailed procedural geometry follows a real construction through schematic and sewing surfaces. Its desktop-scale assets are outside the scope of this small page.
- **2010** — [Smithsonian Libraries, Paper Engineering exhibition](https://library.si.edu/digital-library/exhibition/paper-engineering/fascinating-art-paper-engineering-pop-ups). Physical and visual reference for making movement with cuts and folds in paper.

## Checks and limits

Codex (`gpt-6.3-astra`, high reasoning effort) authored the page and documentation. The browser uses only HTML, CSS, JavaScript and inline SVG. There is no runtime AI, external library, font download or audio.

- Opened the local file in offline headless Chromium 145. Checked desktop layouts including 1280 × 720 and 1440 × 900, and emulated phone widths of 320 and 390 px. No page errors, console messages or network requests were observed.
- Exercised the pattern and angle buttons, keyboard ranges, step selection, instructions, reset and emulated touch dragging. A drag changed a 56 × 36 mm step to 68 × 46 mm on both phone widths.
- Checked 2,172 combinations covering three patterns, four dimension settings and all 181 integer angles. Numerical checks covered sheet area, panel lengths, shared hinge positions, finite projections, the right-angle geometry and both flat endpoints. The 52 mm depth limit keeps the ridge 104 mm or less from the spine when closed, within the 105 mm half-sheet.
- Triggered downloads after edits to each pattern, parsed the SVG data and matched the solid cut paths to the displayed plan. Verified the A4 dimensions and fold styles. Rendered an edited three-step SVG independently and checked the ruler's 50-unit span.

The model assumes zero thickness and ideal hinges. Shadows are illustrative. It does not predict stiffness, tearing, crease allowances or printer behaviour. No physical prototype, printing, real-device testing, screen-reader testing or cross-browser validation was performed.
