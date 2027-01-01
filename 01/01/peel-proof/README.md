# Peel Proof

Peel a line off a finished poster, correct it, and see exactly which pixels changed. Save the result as an editable SVG.

Daily Surprise · 2027-01-01

**Format choice** · Lane `writing_or_decision_aid` · Mechanic — Lift one text layer, revise the wording and compare the original and edited posters pixel by pixel.

Open `index.html` directly in a browser. It runs silently from `file://` with no installation, server, network, account, telemetry or saved browser state. The HTML contains all the artwork, styles and code.

## Why peel a poster?

What if correcting one detail left every other detail intact? Peel Proof lets you lift one named line from a finished poster, see the drawing underneath, rewrite the line and check exactly which pixels moved. You can keep the result as a live-text SVG.

Nano Banana 3 was creative inspiration only. Its description of aligned, named layers and pixel-locked masks suggested a way to protect the rest of a poster during a correction.

Codex CLI authored both original SVG sources programmatically, each with a complete clean plate and a separate text group. The build ran no image-generation or layer-separation model. There is no runtime AI. The proof compares two renders in this browser. It does no raster tracing or model performance testing.

## Controls

1. Read the brief beside or below the poster. **Previous poster** and **Next poster** switch between *Kinetic Type* and *Night Shift*. They keep each draft in memory until you reset it or reload. Returning to a draft clears its proof.
2. **Peel type** lifts the venue or airtime. **Clean plate** shows the untouched stripes or waveform. The dashed rectangle identifies the mask. The enlarged strip in the tool rail shows its contents even when the full poster is above the viewport.
3. Type into **Venue line** or **Airtime line**, or choose **Use “West Hall”** or **Use “10 PM – 12 AM”**. **Edited** shows the live composite. The field starts with the original line so you can check an unchanged version. Checking always uses the field, even while viewing the clean plate.
4. **Check proof** or Enter in the field compares the draft with the original. Switch between **Original**, **Edited** and **Difference**. Lime marks every changed pixel. Grays provide unchanged context. The two counts refer to the entire poster. They say nothing about whether the wording is correct.
5. **Download SVG** saves the checked composite, whichever view is showing. **Edit again** clears the proof and reopens the draft. **Reset** restores just the current poster. Reload to start both over.

Use Tab and Shift+Tab to move, and Space or Enter on buttons. Keyboard focus stays on the arrow when you switch posters and returns to **Peel type** after **Reset**. On narrow screens, tapping an arrow or **Reset** brings the artwork back into view. Status updates use a live region. Reduced motion skips the short lift. No dragging is needed.

The field accepts 1–22 characters on one line. Printable ASCII, U+00C0 through U+00FF, curly quotes, en and em dashes, an ellipsis, £, € and ° are supported. Leading or trailing spaces, empty lines and unsupported characters need correction. A multiline paste leaves the draft alone. Overlength copy stays in the field for revision. A valid quick correction also recovers from errors. Longer lines shrink automatically and can look small.

## Under the plate

Both SVGs use 1,000 × 1,400 native units. The fixed artwork lives in `Clean-plate`, with named subgroups such as `Oscillating-discs`, `Museum-imprint`, `Phase-pattern` and `Waveform`. Only the separate foreground group receives user text. XML metacharacters are escaped. An integer, user-space `Hard-mask` clip path constrains the group independently of font sizing.

| Poster | Editable group | Text node | Mask x, y, width, height |
| --- | --- | --- | --- |
| Kinetic Type | `Editable-Venue` | `Venue-line` | 34, 1206, 550, 155 |
| Night Shift | `Editable-Airtime` | `Airtime-line` | 357, 22, 610, 155 |

The same generator builds the clean plate, isolated lift, preview and proof SVGs. The browser decodes each complete SVG from a local Blob into a native-size image and draws it 1:1 onto a canvas. The screen scales that raster for display. The proof compares all four RGBA bytes at all 1,400,000 positions. A differing pixel counts once, inside the half-open rectangle `[x, x + width) × [y, y + height)` or outside it. Zero differences report no change. Any outside difference blocks export.

The download uses the exact edited SVG string checked in that proof. It contains editable text and the clip path, with no raster preview, guides, counts or controls. The mask protects edits made here. An external vector editor can of course change the groups or remove the clip.

## Design context

The decision here is what the corrected poster should say. *Cue Cut* focuses on timing, *One Sheet Stage* on a folding plan and static export, *Hidden Grain* on material discovery, *Hold the Line* on arranging text within constraints and *Between the Frames* on choosing an exposure. Here the reveal makes space for a correction. The outputs are evidence of where the change landed and reusable artwork with the words still editable.

## Research notes · 2027-01-01

These notes credit the public references supplied with the brief. The page itself never requests them.

- **8 Dec 2026** — Guillaume Vernade's [Google AI Studio developer guide](https://aistudio.google.com/learn/nano-banana-3-developer-guide) describes registered layers, editable SVG and hard masks with runnable examples. It prompted the pairing of a named text layer with a separate spatial constraint.
- **1 Dec 2026** — Baidu's [Unlimited-SVG repository](https://github.com/baidu/Unlimited-SVG) illustrates structured SVG conversion. The independent [creator-hosted interface](https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU) was available in the supplied research. Inference was not run.
- **Dec 2026** — [Live2D Studio](https://langcore-live2d-studio.togetherconsider.workers.dev), linked through the [showcase index](https://github.com/codesstar/awesome-model-showcase), offered a related example of working with separated parts. The reported interface loaded but its model failed to load. Attribution and performance remain unverified.
- **11 Dec 2026** — [OpenAI release announcement](https://openai.com/index/introducing-gpt-6-3-astra/). Built and revised with Codex CLI (`gpt-6.3-astra`, high reasoning effort).
- **1959** — The [V&A catalogue entry for Josef Müller-Brockmann’s Musica Viva](https://collections.vam.ac.uk/item/O110243/musica-viva-poster-muller-brockmann-josef) informed the brief’s emphasis on scale and hard geometry. The disc stack, quarter-circle pattern, lettering arrangements and fictional assignments were drawn for this piece.

## Checks and limitations

- Tested from `file://` in Chromium through Playwright on desktop and with offline touch emulation at 390 × 844 and 320 × 568. Checked both loops, reset, view switching, repeated edits, reduced motion, horizontal fit and minimum 44-pixel control dimensions. Also checked keyboard focus and Enter submission, scrolling, and changing between 390 × 844 and 844 × 390 with a draft.
- Unchanged copy gave 0 inside and 0 outside on both posters. The suggested edits changed 14,660 and 16,192 pixels respectively inside, with 0 outside in the tested browser. A 22-character run of W and markup-like input also stayed inside. Empty, overlong, control-character, emoji and surrounding-space cases blocked proofing.
- Captured the download Blobs in memory, parsed the XML, checked group and text content, then independently rasterized the SVGs and compared them with the edited previews. They matched pixel for pixel. The operating system's save dialog and third-party editors were not tested.
- Default canvas rendering sometimes produced small differences in untouched lettering on *Night Shift*. Requesting a readback-oriented context with `willReadFrequently` stabilized those draws in testing. The comparison still uses exact bytes with no tolerance.
- Independent Hermes QA confirmed fully offline operation in Chromium on desktop and with touch emulation. WebKit touch emulation also passed from a `file://` URL with HTTP blocked.
- After the focus revision, Chromium checks covered Tab, Shift+Tab, Enter, Space and mouse clicks. Chromium and WebKit checks covered touch emulation and simulated clicks without a pointer. At 320 × 568, 568 × 320, 375 × 667, 667 × 375 and 844 × 390, keyboard navigation kept the focused controls in view, pointer navigation returned to the artwork and the page fit horizontally.
- Native font substitution and antialiasing can vary across systems. Absolute counts are local to the renderer. Physical phones and screen-reader speech were not tested.
