# Shadow Census

How much of a sculpture can a shadow prove? Start with one silhouette, add two more, and turn the volume to see what the shadows leave undecided. Reveal the original to compare it with the largest shape the evidence allows.

January 2, 2027 · Daily Surprise · `data_visualization`

**Mechanic** — Add or withdraw measured silhouettes to carve a three-dimensional volume of candidate cubes. The measurements come from three original, hand-authored sculptures.

## Open offline

Open `index.html` directly in a modern browser. The file contains the data, styles, SVG prints and Canvas renderer. It runs silently without a server, network, external assets, libraries or runtime AI.

- Select **Front**, **Side** or **Top** to toggle a print. Front starts selected. With no prints, all 512 sites remain.
- Drag the sculpture or use **Turn left**, **Turn right**, **Tilt up** and **Tilt down**. With the viewer focused, the arrow keys orbit and Home resets the view. Buttons support Tab and Enter or Space. Reduced motion skips the carving transition.
- Choose **Reveal original** for solid vermilion cubes and wire outlines of surplus sites. **Back to volume** keeps the current evidence. Evidence can also change during reveal.
- In **Sealed cube**, choose **Cutaway** after revealing, then **Show solid** or **Show shell**. The comparison removes the same corner for inspection. The counts and prints describe the uncut shapes. Changing evidence closes the cutaway.
- **Reset view** restores the camera. **Reset specimen** keeps the specimen and restores Front alone, the starting camera and the candidate volume. The previous and next arrows start another specimen in that same state.

## What a print measures

Each square represents a parallel line through an 8 × 8 × 8 lattice. A light square excludes every site on that line. A dark square requires at least one occupied site somewhere along it. The intersection of all selected dark-ray volumes is a discrete visual hull.

Every real cube survives. All surviving sites together reproduce the selected prints, since the original still supplies a cube for every required line. This gives an upper bound on volume. Individual survivors need not be occupied, and an arbitrary subset can fail by emptying a required line.

The positive axes point right, up and toward the front. Front looks from +Z, Side from +X with the front edge at left, and Top from +Y with the front edge at the bottom. Orbiting changes only the camera. The cast shadow on the display floor helps show depth and supplies no evidence.

## Observations

| Specimen | Front | Front + Side | Front + Top | All three | Original | Surplus with all three |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Switchback | 192 | 51 | 72 | 36 | 36 | 0 |
| Split crown | 304 | 156 | 162 | 129 | 108 | 21 |
| Sealed cube | 288 | 216 | 216 | 216 | 152 | 64 |

- **Switchback** is uniquely determined. For each of its 36 survivors, at least one measured dark line has that cube as its only remaining site. Removing it would change a print.
- **Split crown** leaves 21 extra sites around the fork. The 108-cube original and the full 129-cube hull have identical prints. Keeping the original and adding any of those extras preserves all three views.
- **Sealed cube** has a one-cube-thick shell around a 4 × 4 × 4 void. Every exterior ray reaching the void has already crossed the opaque shell. Even infinitely many exterior binary silhouettes cannot distinguish this shell from the solid 6 × 6 × 6 block. The cutaway is an illustration of their interiors, never a fourth measurement.

In `index.html`, the inclusive coordinate boxes in `steps`, `fork` and `block` and the boundary filter in `shell` define the originals. `pixel` and `prints` generate the binary masks. `hull` tests each site against the selected masks. The experiment assumes perfect registration and three fixed orthographic views. There is no perspective, depth sensing, noisy input, photo reconstruction or statistical inference.

## Research and visual references

The motivating question was how to separate observed evidence from plausible output. These examples supplied an analogy for an interactive experiment with explicit, inspectable geometry.

- World Labs, [Atlas technical demo](https://www.worldlabs.ai/blog/atlas-paper), December 8, 2026. Its juxtaposition of sparse input views and generated views raises the question of what the inputs actually constrain.
- World Labs, [Martel research and demo](https://www.worldlabs.ai/blog/martel), December 21, 2026. Constructing explicit volume and geometry suggests a representation the viewer can inspect directly.
- Fan et al., [Agentic Video Motion Editing companion demo](https://agentic-video-motion-editing.github.io/) and [repository](https://github.com/cdfan0627/Agentic-Video-Motion-Editing), December 2026. The demo shows source footage, structured intermediate tracks and generated output separately. Here each input can be switched off to inspect its effect on the upper bound.

The two World Labs demonstrations are creator-produced research artifacts. They provide no independent benchmark here. Shadow Census uses deterministic geometry, incorporates none of these projects’ models or outputs and makes no model performance claims.

MoMA’s [*Sol LeWitt’s Colorful Cubes*](https://www.moma.org/explore/inside_out/2011/08/08/sol-lewitts-colorful-cubes) (August 8, 2011, discussing the 2003 work) informed the flat planes of color. The white modular structures of LeWitt’s *Incomplete Open Cubes* informed the use of open space. The voxel arrangements, prints, icons and rendering are original.

The original build and subsequent focus fix both used Codex CLI `gpt-6.3-astra` at high reasoning effort (CLI version 0.180.0).
