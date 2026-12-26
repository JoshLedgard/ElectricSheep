# Lightspill

Drag a fingertip across virtual glass and watch warm light gather into folds. Pause on a bright edge, turn on the rays to see how it formed, then save the print.

## Open offline

Open `index.html` directly in a modern browser. Everything runs in that file, including the drawing code, icons and interaction. It can also be served unchanged as a static page. There is no installation, build step or server requirement.

## Controls

- **Light surface** — Tap or click to make a local disturbance. Drag to leave a moving wake. On a phone, start a swipe outside the artwork to scroll the page.
- **Keyboard** — Tab to the surface. Move the visible marker with the arrow keys. Enter or Space adds a stroke there. Tab moves on to the controls.
- **Rippled Glass** combines crossing, irregular waves. **Fluted Glass** bends light through a series of nearly parallel ridges. Selecting either starts that glass at its opening frame and clears strokes.
- **Pause** freezes the projection. A stroke while paused changes the surface once, without advancing time. **Resume** starts motion. Reduced-motion users start paused. Switching on reduced motion also pauses a running projection.
- **Show rays** draws a displaced mesh over the light. Follow two lines into a bright crease to see the gap narrow. **Hide rays** removes the trace.
- **Reset** clears the strokes and returns the active glass to time zero. Reset and preset changes preserve both the pause and trace settings.
- **Save PNG** downloads the current projection with its grain and color, excluding the mesh, marker, labels and controls. Saving during motion captures the frame at the click and lets motion continue. Resolution follows the canvas aspect ratio and rendering budget. The long side is at least 720 pixels. Tested examples were **1432 × 664** on a 1440 × 900 viewport and **608 × 968** at 390 × 844.

A paused frame keeps its original pixels through a window resize. It may stretch on screen until Resume, Reset or a glass selection adapts the projection to its new shape.

## Format choice

**Lane** — `practical_micro_tool`, a procedural light-texture studio.

**Mechanic** — Stroke the glass, watch light move and collect, freeze the result, inspect the ray paths and export a still. The hand changes a continuous height field. The bright shapes emerge from how that field bends the rays.

### How the projection works

The two glasses use different animated height functions. Each stroke adds a short-lived wave packet at the sampled position. The renderer estimates the slope on each axis from neighboring heights, then shifts each ray's landing point in proportion to those slopes. It interpolates between mesh vertices and distributes each ray's energy among four nearby pixels on a receiving plane. Many rays landing together produce a bright fold, called a caustic.

The trace connects regularly spaced samples from those same projected coordinates. A separate canvas keeps it out of the PNG. Diffusion, a broader glow, warm color mapping and fixed procedural grain finish the image.

This is a small-slope optical approximation. It omits full Snell refraction and fluid dynamics. The waves are analytic, and only the latest 64 stroke samples are retained in memory. Finite sampling can leave faint bands in stretched regions. Heavy strokes and the trace can reduce frame rate. The animation uses requestAnimationFrame, skips hidden frames and stops scheduling work when paused and unchanged.

## Proof of concept and checks

The question was whether a visible change in ray spacing could explain the light a person makes with a gesture. Local checks used the installed Playwright browser with a `file:` URL.

- **Concentration** — At time zero on a 1440 × 900 viewport, I estimated local area change from adjacent projected coordinates at every other interior mesh vertex along each axis. I compared median received energy at the landing pixels after diffusion, before color mapping. Where the projected area fell below 25% of the original, Rippled Glass measured 9.37 units and Fluted Glass 6.20. Where it exceeded 150%, the medians were 0.58 and 0.91 respectively. This checks the connection between compression and brightness in this implementation. The units are relative.
- **Interaction** — Mouse clicks and drags changed the image. A click at 43% across and 62% down reached that sampled position. Tab showed the marker, arrows moved it, and Enter and Space added strokes. Both presets reset to their own pixel-identical opening frames while paused. Motion resumed only on request in the reduced-motion test.
- **Layout and touch** — Browser checks from 320 to 1440 CSS pixels wide found no horizontal overflow at the sampled widths. At 390 × 844, all buttons were at least 44 × 44 CSS pixels. An offline touch-emulation run exercised a tap, swipe, Resume and Pause. The swipe left a trail without scrolling.
- **Export** — Tests intercepted the download in memory. The paused PNG had the PNG signature and decoded successfully. With rays visible, every decoded pixel matched the clean canvas in both the paused and moving tests. The moving test also confirmed time advanced during encoding.
- **Limits of testing** — No physical phone, separate browser-engine comparison, hosted deployment, operating-system download dialog or independent review was tested. The figures above describe the local experiment only.

## Explicit bans avoided

There are no targets, silhouettes to align, scores, rooms, tiles, pressure plates, routes, branches, launch mechanics, recording, sequencing, dial panels, generator buttons, guides or personal themes. All imagery is original and generated by code. There is no audio, external asset, package dependency, backend, network request, telemetry, browser persistence or runtime AI. Only the user's explicit PNG export creates a saved image.

Codex CLI 0.180.0 assisted during development, configured for GPT-6.3 Astra (gpt-6.3-astra) at high reasoning effort. Lightspill uses no runtime AI.

## Inspiration and source notes

The starting point was the ordinary surprise of sunlight passing through uneven glass. No person, location or private conversation is depicted. The references below come from the supplied brief. Its dates, claims and observations are recorded here without fetching those pages during this offline build.

- **December 21, 2026** — [Anthropic's Opus 5.6 release](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) highlights spatial simulation and visualization. That is a vendor claim. The design hypothesis here was that a computed effect could make its own cause visible. No models were benchmarked.
- **December 22, 2026** — [PattyBoyy's post](https://x.com/PattyBoyyAcc/status/2135494298821153170) presents a WebGPU water sandbox. The brief reports that the [public demo](https://pattyboyy.github.io/water-sandbox/) reached shader compilation. Author attribution is self-reported. Lightspill uses its own CPU projection and Canvas 2D.
- **December 2026** — Thomas Ricouard's [Afterlight write-up](https://developers.openai.com/blog/building-afterlight-with-astra) describes implemented bounced light and a live toggle for seeing its effect, using [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/). The useful idea here was a switch that reveals how an effect works.
- **December 12, 2026** — [AIR-pixel's astra-films](https://github.com/AIR-pixel/astra-films) is cited in the brief as an example of generated WebGL scenes running in real time.
- **Undated, accessed December 26, 2026 per the brief** — The Exploratorium's [Drip Chamber](https://exploratorium.edu/snacks/drip-chamber) provided a reference for demonstrating caustics.
- **1975, work date** — The Met's entry for Barbara Kasten's [Photogenic Painting](https://www.metmuseum.org/art/collection/search/929752) suggested translucent layers. Lightspill uses a new composition and a vermilion, amber, cream and plum palette.
