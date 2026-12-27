# Between the Frames

Two stills, three possible motions, one shot left. Pick the instant that will tell you what happened. Then replay the six seconds to see what the camera missed.

**2026-12-27** · A six-second motion study in one offline HTML file.

## Open and control

Open `index.html` directly in a modern browser with JavaScript enabled. A local `file://` URL works. No installation or server is needed.

1. Frames **00** and **06** are already exposed. Use either endpoint or the smaller still to swap the large view.
2. Pick **01–05** to see A, B and C at the same instant. Enlarge any prediction or switch times freely. Selecting a letter only changes the magnification. The shutter records the fixed underlying motion.
3. **Take exposure** spends the one shot and locks the strip. Read the surviving letters and the explanation. A unique match identifies one of the three authored histories. More than one match leaves the observation ambiguous.
4. **Reveal motion** shows which history ran. Use **Pause**, **Play**, **Replay**, **Step back**, **Step forward** or a numbered second. Stepping and seeking pause playback. With reduced motion enabled, the reveal starts paused. Switching that preference on during playback or hiding the page pauses it.
5. **Retry** restores both endpoint photographs and the unspent shutter on the same reel, with the same history. **Next reel** resets and cycles through all three, including during playback. Reloading starts on reel 01.

Tab and Shift+Tab move between native controls. Enter or Space activates them. The red selection is also identified by the large caption, button state and text. Frame descriptions give a position or the visible extent at a cover edge. A live region announces comparisons, results and paused positions. There is no continuous playback narration.

## Format choice

- **Lane** — `data_visualization` (Data visualization), observability and experimental design.
- **Mechanic** — Choose a missing instant at which to make one measurement. Compare the fixed camera's competing predictions before spending it.
- **Hypothesis** — If a person can inspect predictions at will, they can choose a time when the visible outcomes separate the alternatives. A single indistinguishable pair is enough to make that instant less useful for at least one outcome. The readout tests a particular observation against the histories. No user study or model evaluation was conducted.
- **Why this format** — Hermes considered an autonomous generative intertitle show. A contact sheet puts the choice of measurement in the viewer's hands and lets them retry an uninformative shot. The numbered strip, asymmetric type and ruled columns keep the evidence together.
- **Explicit bans avoided** — No field guide, zine, atlas, branching narrative, route planning, grid movement, pressure plates or doors, scorecard, points, badges, readiness flow or generic agent tool. No personal material. No borrowed scenes, music, external assets, imports, runtime AI, sound, network requests, backend, storage or publishing.

## What the camera measures

Each reel has three arrays of seven horizontal center positions in a 1,000 × 500 view. Time runs from 0 to 6 seconds. A piecewise cubic Hermite curve passes through each whole-second position, with harmonic-mean speeds at internal knots and zero speed at the ends. Height follows the same track function for all three candidates. The railcar and tug run level. The gondola follows the cable.

`observe(reel, candidateIndex, seconds)` supplies the stills, animated transforms, visible intervals and descriptions. Each vehicle has an opaque band across its full width. Its cover is taller than the vehicle at every possible overlap and is drawn in front. The camera subtracts the cover's horizontal interval from that band. At shutter times the resulting endpoints are integers. The ordered list of visible intervals is the comparison key. A fully covered object produces an empty list, with no position or shadow given away. Equal nonempty intervals in these scenes imply the same translation and therefore identical visible geometry.

For example, at second 02 of Alpine express the gallery spans [350,650). A occupies [400,600) and disappears. B leaves [245,350) visible and C leaves [155,350). At second 03 the centers are 546, 500 and 454. All three vehicle widths now fit inside the gallery. These are geometric consequences of the same drawings and positions used at playback.

## Verification data · spoilers

Start from a fresh load. Each reel opens at **00**, with **06** in the second still. A, B and C agree at both endpoints. The five open choices are `#f1` through `#f5`. The table gives the expected surviving letters after **Take exposure**. Bold cells separate all three predictions. Use **Retry** between samples.

| Reel | 01 | 02 | 03 | 04 | 05 | Revealed |
| --- | --- | --- | --- | --- | --- | --- |
| 01 Alpine express | BC | **B** | ABC | BC | AB | B |
| 02 High wire | AC | AB | ABC | **A** | AB | A |
| 03 Harbor tug | ABC | ABC | BC | AC | **C** | C |

- **Alpine express** starts at x = 128 and ends at 872. At 01, B and C share x = 185. At 03 the gallery hides everyone. At 02 only B leaves 105 units visible to the left.
- **High wire** runs from x = 110 to 890. At 02, A and B share x = 440. At 03 all are behind the tower. At 04 only A leaves 62 units visible on the right. B is entirely in view and C is hidden.
- **Harbor tug** runs from x = 120 to 880. At 01 all three share x = 186 with the bow partly behind the wall. At 02 the wall hides all three. At 04 A and C coincide. At 05 all are clear of the wall and only C is centered at 772.

### Reproduce the browser checks

Use a fresh local load, normal zoom and reduced motion off initially. For each row, click a time, then `#pick0`, `#pick1`, `#pick2`. Compare each enlarged image in `#stage` with its still. Click `#take` and compare `#result`, `#why` and the letters in `.match:not(.miss) b` with the table. The shutter and unexposed times should no longer be usable. Try `#retry`, repeat the shot and click `#show`. Pause via `#toggle`, wait two seconds and compare `#clock` and the transform of `#stage .vehicle`. Both should hold. Step via `#back` and `#forward`, then seek to the shot's second. The lead picture should agree with the captured still. Use `#again` for retry after reveal and `#next` to change reels. Repeat with reduced motion enabled before loading. Reveal should show **Play** at zero and stepping should work without playing.

### Executed checks and limits

- Node v24.7.0 parsed the inline script. The command below passed all survivor sets, both endpoints per reel, an independent column subtraction at every shutter position and 54,009 trajectory samples at 1 ms spacing including both ends.
- A nonpersistent macOS WKWebView loaded this file directly. Programmatic button clicks exercised all 15 choices, all three enlargements, shutter locking, retry before and after reveal, step, seek, replay, end, cancellation on reel change and wraparound. The enlarged SVG content matched the selected still and the revealed shot-time SVG matched the capture.
- The offscreen web view suspends native animation frames. The playback checks substituted a controllable clock and animation-frame queue in the test view only. Pausing at 0.632 s left zero queued callbacks. Advancing 2.1 s kept the display at 00:00.6 and the same transform. Play resumed movement. A simulated reduced-motion match held the reveal at zero through 8 s of clock advance, then allowed stepping and explicit play.
- At widths 320, 348, 349, 375, 390, 430, 760, 768, 960, 1024, 1280 and 1440 CSS pixels, with height 844, the opening, frame 02 preview, result and reveal on all reels had no document-width overflow. Visible buttons and the summary measured at least 44 × 44. Selected WebKit snapshots were visually inspected. Short viewports can require ordinary vertical scrolling.
- The builder’s checks did not cover a physical phone, screen reader, hardware keyboard, live foreground frame pacing, OS preference change or any browser engine other than WebKit. The geometric model uses fixed silhouettes, ideal timing and an opaque cover. It omits acceleration constraints, wheel rotation, wake, blur, sensor noise and human acuity thresholds. The three authored alternatives are deliberately finite. The answer is accessible in the source.

**Independent follow-up on the final artifact** — Offline Chromium checks covered mouse and keyboard input at 1440px and emulated touch and reduced motion at 390px. There was no horizontal overflow at 320, 390, 430 or 1440px. A separate reviewer tested all 15 choices in Chromium with emulated touch at 320px, confirmed that prediction-to-capture pixel matches agreed with every survivor label, and exercised play, pause, step, replay and retry with real-time playback. The reviewer also compared the contact-sheet composition and monochrome grain with recent Dreams to check how the design differed.

### Repeat the analytical test

Run in the directory containing the two files with Node installed. The command reads the local script's model portion without launching a browser.

```sh
node <<'NODE'
const assert = require('node:assert/strict');
const html = require('node:fs').readFileSync('index.html', 'utf8');
const src = html.split('<script>')[1].split('let reel=')[0];
const {reels, observe, evaluate} = Function(src + 'return {reels,observe,evaluate}')();
const expected = ['BC B ABC BC AB', 'AC AB ABC A AB', 'ABC ABC BC AC C'];
let count = 0;
reels.forEach((r,n) => {
  const rows = [];
  for (let t=0; t<=6; t++) {
    const {views,fits} = evaluate(r,t);
    const ids = fits.map(i=>'ABC'[i]).join('');
    if (t===0 || t===6) assert.equal(ids,'ABC');
    else rows.push(ids);
    for (let j=0; j<3; j++) {
      const x = r.stops[j][t], [a,b] = r.edges;
      const columns = Array.from({length:2*r.half},(_,k)=>x-r.half+k)
        .filter(c=>c<a || c>=b);
      const rendered = views[j].visible.flatMap(([l,h])=>
        Array.from({length:h-l},(_,k)=>l+k));
      assert.deepEqual(rendered,columns);
    }
  }
  assert.equal(rows.join(' '),expected[n]);
  console.log(r.name,rows.join(' '));
  r.stops.forEach((xs,i)=>{
    let prev = -1;
    for(let ms=0;ms<=6000;ms++){
      const {x,y,visible} = observe(r,i,ms/1000);
      assert(x>=prev && x>=r.half && x<=1000-r.half && y===r.y(x));
      assert.equal(!visible.length,x-r.half>=r.edges[0] && x+r.half<=r.edges[1]);
      if(ms%1000===0) assert.equal(x,xs[ms/1000]);
      prev=x; count++;
    }
  });
});
console.log(count,'trajectory samples passed');
NODE
```

## Dated references and credit

These attributions follow the supplied external review notes. The links were not fetched during this offline build.

- [OpenAI, GPT-6.3 Astra, 11 Dec 2026](https://developers.openai.com/codex/whats-new/gpt-63-astra) reports native video and motion across frames and higher-frame-rate replay. The design question here is what a viewer can learn by choosing just one more instant.
- [Anthropic model overview, 21 Dec 2026](https://docs.anthropic.com/docs/en/models/opus-5-6/overview) and [Anthropic announcement, 21 Dec 2026](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) claim improvements in vision and spatial simulation. This prototype uses authored moving mechanisms and a stationary camera to make each prediction inspectable.
- [ukslim, Eigengrau creator repository, 23 Dec 2026](https://github.com/ukslim/eigengrau) describes a linked procedural audiovisual work computed in the browser. Attribution is creator-reported. Here the visitor interrogates time on demand.
- [Rattle and Codex demos, 21 Dec 2026](https://news.sulat.com/2026/12/21/rattle-codex-demos/) is a first-hand account with recorded 3D, audio and game demonstrations built with Astra in constrained Rattle. This build's constraint is a single file with one geometry and timing model.
- [Same-brief 3D globe comparison, 16 Dec 2026](https://pristren.github.io/ai-3d-website-benchmark/) presents contrasting implementations and documents incomplete pause and reduced-motion behavior. That motivated checking the actual clock, callback queue and transforms.
- [Poster House, The Swiss Grid, 2020 exhibition](https://posterhouse.org/exhibition/the-swiss-grid/) informed the flat composition, typographic scale, alignment and use of rules. The illustrations are original inline vector drawings.

The examples motivate the experiment. They establish neither a model benchmark nor proof of perception.

**Concept comparison** by Hermes. The implementation, illustrations and documentation were built with Codex CLI 0.180.0, invoked as `gpt-6.3-astra` at high reasoning effort. The build’s JSON log did not disclose the effective per-request model. No AI runs in the browser.
