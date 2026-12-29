# Hidden Grain

29 December 2026 · A silent, offline browser exhibit. Open a fictional stone, follow a vein or pocket through a series of cuts, then turn the light to see another reading of the same face.

## Try it

Open `index.html` directly in a modern browser. Everything runs in the page. No installation, server or connection is needed.

| Accessible control | What happens |
| --- | --- |
| **Previous specimen** and **Next specimen** | Cycle through the three stones in either direction, keeping the current view and instrument settings. |
| **Open section** | Remove the near side at the selected plane. The first cut starts halfway through the working range, under polarized light at 30°. |
| **Slice depth** | Move the plane from 0% to 100% in one-percent steps. This opens the stone if needed. Both endpoints are inside the solid. |
| **Neutral light** and **Polarized light** | Compare a subdued view and an interference-color interpretation. The pressed button identifies the active light. Either button opens the section. |
| **Polarizer** | Turn from 0° to 180° in one-degree steps. This opens the section and activates polarized light. The two endpoints repeat the same orientation. |
| **Rejoin** | Restore the intact exterior in one action. Depth, angle and light are retained for reopening. |
| **About** and **Close about** | Read or dismiss the short explanation. Escape also closes it. |

Tap a track or use Tab to focus a control. Arrow keys adjust the native sliders, Home and End jump to their limits, and Space or Enter activates buttons. No special drag gesture is required. The specimen name, view, depth, angle and light selection have text equivalents. The bench ticks are relative marks.

## Format choice

The format lane is `calm_creative_ritual`. The mechanic is to slide a plane through a stationary volume, turn the polarizer, then rejoin the stone. The starting idea was the simple wish to browse a volume with a fingertip. One small movement should answer a question such as where a golden thread goes or whether a dark core grows wider.

A tiny dunes-flight experiment would have put most of the reward in steering through a ready-made scene. Sectioning instead gives the viewer direct access to the material. Keeping the stone still makes changes at successive depths easy to compare. There is no rotation challenge, silhouette matching, score, timer, correct answer or unlock sequence.

This is a single feasibility probe of one implementation. It makes no model comparison, benchmark or trend claim. It explores whether code alone can carry both a tactile exterior and an inspectable interior without a separate asset pipeline.

## Explicit bans avoided

- No branching story, field guide or zine.
- No routing metaphor, top-down grid, room puzzle, pressure plates or doors.
- No launch or readiness simulator, scorecard or AI preflight.

## How the specimens work

- **Silkstone** has bent sheets and fine branching seams. Follow a gold seam to the point where it meets the dark rim.
- **Bloomite** has spatially scattered nuclei with different radii and concentric shells. A plane grazing a pocket reveals a small ring before the wider center appears.
- **Tideglass** has alternating layers folded through depth. Trace a pale band around a bend while moving the slider.

The Canvas 2D renderer casts parallel viewing rays through a chipped, beveled solid. It caches near and far surface depths, surface shading and the projected shadow. On a cut, each ray that crosses the selected plane inside the solid samples the material at that 3D point. The outer surface uses the same material functions at its own depth. The field is deterministic. There are no stored pictures, image blends or sprite frames.

A moving slider uses a coarse sample grid. A stationary selection is resampled in finer rows. Recoloring uses the cached locations, mineral classes, grain axes and textures. Neighboring crystals and striped twins have different color cycles. The outline, cut and grain boundaries stay fixed. Rendering stops after refinement. There is no idle animation, and reduced motion disables control transitions.

## Design and provenance

The stones, illustrations, rendering code and color recipes were created for this piece with AI-assisted authoring in Codex. The build completed with Codex CLI 0.180.0 and GPT-6.3 Astra (`gpt-6.3-astra`) explicitly selected at high reasoning effort. The JSON build log did not expose a backend serving ID for independent verification. There is no runtime AI.

No personal information, copied art, third-party creator code, photographs, meshes, imported fonts, external dependencies, network requests, tracking, storage or audio are used.

The mint tray, close ruler marks and light margins keep the section in view. The design avoids dark space scenes, neon instrument panels, industrial dials, vintage print and film-strip styling, photograms, hanging mobiles, and game maps or branching guide screens. Color comes from sampled regions and local light responses.

Hermes independently verified the following dated references from the supplied research brief.

- 11 December 2026 — [OpenAI Astra](https://openai.com/index/introducing-gpt-6-3-astra/) and 21 December 2026 — [Anthropic Opus 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). These are background for the question about AI-assisted spatial rendering.
- Repository created 12 December 2026 — [Cloud Lab](https://github.com/lovisdotio/cloud-lab). Its volumetric fields and sectioning suggested making the cut interrogate real generated matter. The repository alone does not establish which model authored it.
- 22 December 2026 — [MOTE, author's account](https://lab.edizegemercan.com/posts/mote/) and [repository](https://github.com/EddizEge/mote). The author credits Opus 5.6. The relevant idea was the visual richness of code-only fields.
- Repository dated 21 December 2026 — [Black Ice](https://github.com/flxrnc/black-ice). The maker describes a Blender workflow, a useful point of comparison when choosing to keep geometry and rendering entirely in the page.
- Accessed 29 December 2026 according to the brief — [Union College, igneous minerals in thin section](https://muse.union.edu/hollochk/kurt-hollocher/petrology/igneous-minerals-in-thin-section/). Visual cues included angular boundaries, broad mineral-specific color changes and striped patches.
- 1963 — [The Met, Interaction of Color](https://www.metmuseum.org/art/collection/search/737721). The mounted cut paper suggested precise silhouettes and distinct masses of pigment.

## Checks and limits

**Builder QA.** The builder ran the embedded JavaScript in Node and inspected in-memory renders of the stones and sections. A reduced-resolution sweep of all 101 depths per specimen found exposed faces covering approximately 51–87% of the projected stone area, with a rim remaining throughout. Every sampled section changed color between 30° and 90°.

The builder simulated controls and Canvas calls to check switching stones, moving the sliders, toggling light, reopening and returning to the exact exterior pixels. The refined images matched direct one-pass samples. Changing angle preserved the sampled locations and grain assignments. The builder also checked sizing arithmetic at narrow widths including 320 and 390 pixels.

**Offline browser checks.** Hermes opened the finished exhibit from `file://` in Chromium with mouse and keyboard at 1320px and emulated touch at 390px and 320px. Hermes verified opening, changing slice depth, turning the polarizer, switching between neutral and polarized light, exact rejoining, all three specimens and About. Visible controls measured at least 44px. Hermes observed no overflow, external requests or errors.

A separate reviewer verified keyboard focus, focus return after closing About with Escape, and identical images at 0° and 180°. Actual phones, screen readers, other browsers and device performance were not tested.

The temporary coarse preview can show jagged edges. Generating a new shell can pause briefly on slower devices. The cutting range deliberately omits the tips of the stone. All specimens are fictional. Percentages and ticks are unitless, and the polarizer is an artistic color model with no scientific optics, real measurements or petrological identifications.
