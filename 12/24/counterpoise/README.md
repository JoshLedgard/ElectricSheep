# Counterpoise

Slide paper weights to balance a hanging sculpture, then test it in a gust. Work up from one arm to three linked arms.

## Format choice

**Lane** `game_or_puzzle`

**Mechanic** Slide loads along linked pivot arms, then test the balance in a gust of wind.

Created by Codex CLI gpt-6.3-astra (high). No AI runs during play.

## Open offline

Open `index.html` directly in a modern browser with JavaScript enabled. It works from a file URL. No server, account, build, install or connection is needed. Reloading starts over. The three studies are intentionally silent.

This is a single-page game and puzzle. Inline SVG keeps each cutout, wire and handle attached to a pivot as it moves. Canvas adds a seeded paper grain. Native HTML controls give the same mechanism a second input method. The drawing and the calculations share the same positions.

## Play

- Drag a movable cutout or its double-arrow handle along its own arm. You can also press the marked rail or use the numbered range below. Small rings mark pivots. The dots mark fixed loads.
- The number is distance from the pivot in centimetres. Moving farther out gives the same mass more leverage. On a left-side mount, increasing the distance moves the object left.
- The **−** and **+** buttons change distance by 1 cm. Tab to a range. Right or Up adds 1 cm, Left or Down subtracts 1 cm. Page Up and Page Down change it by 5 cm. Home and End select the limits. The underlying range has 0.1 cm resolution.
- Read the left and right moments beside each control. Trim the lower arms first. A trimmed lower joint can still lean with its parent. A directional hint points to a remaining imbalance.
- Release the control and press **Test gust**. After a miss the positions stay put. Adjust and try again. **Reset** restores the current study, even during a test. A pass unfolds a spray of paper leaves. Choose **Next study**, then **Restart** after the third pass.
- Keyboard focus, text feedback and a live status region carry the result independently of colour and motion. The system reduced-motion preference replaces swings and unfolding with static poses while retaining the test and verdict. Scroll normally away from draggable art.

## Reproduce a full run

For a failure, leave the first fin at 70.0 cm and press **Test gust**. The left moment is 150 and the right is 210 kg·cm. The arm falls right, the test fails and the control unlocks at 70.0. Try the first row below without resetting.

These are exact zero-residual settings. Each row starts from the study's original positions. Follow the rows within a study in the order shown. The arrow counts apply to a focused range, or use the corresponding number of minus or plus taps. Test once per completed study.

| Study | Control | Drag on the sculpture | Distance in cm | Range keys from reset |
| --- | --- | --- | --- | --- |
| 1 · Single arm | 1. Blue fin | left, toward pivot | 70 → 50 | Left × 20 |
| 2 · In tandem | 2. Blue disc | right, outward | 16 → 38 | Right × 22 |
| 2 | 1. Plum sail | right, outward | 32 → 40 | Right × 8 |
| 3 · Three arms | 2. Blue leaf | right, outward | 17 → 30 | Right × 13 |
| 3 | 3. Plum cup | left, outward | 12 → 20 | Right × 8 |
| 3 | 1. Hanger | right, toward pivot | 46 → 36 | Left × 10 |

A useful counterexample in the second study is a sail at 42 and a disc at 34. The top reads 168 on each side. The lower arm still has 76 on the left and 68 on the right, so the assembly fails.

## What the arms measure

Each object is a point load at its attachment. The wires and beams have negligible mass. Five drawing units equal one centimetre along a beam. A load's signed contribution is its mass times its distance, positive to the right. The display uses kg·cm, omitting the common gravitational factor. The pass condition is an absolute difference of **at most 4 kg·cm on every arm**.

A hanger carries the entire child's mass at its rail position. Its torsion spring also transmits the child's residual moment. Starting at the leaves, add the signed load moments on the current arm and the signed residuals of all its children. The readout groups the negative and positive terms as L and R. Each child contributes its net residual once. For example, the second study begins with 4 kg at 40 cm left and a lower residual of −44. That gives 204 left against 128 right. Moving only the disc to 38 reduces the parent's left moment to 160.

The signed residuals below use each slider's positive distance in cm.

| Study | Residuals in kg·cm |
| --- | --- |
| Single arm | Arm = 3 × fin − 2 × 64 − 22 |
| In tandem | Lower = 2 × disc − 76. Top = 4 × sail − 160 + Lower. |
| Three arms | Left = 2 × leaf − 60. Right = 40 − 2 × cup. Top = 144 − 4 × hanger + Left + Right. |

**Motion.** The simulation tracks absolute angular position and speed per arm. A joint's spring reaction is proportional to its angle relative to its parent, with damping proportional to relative angular speed. The ceiling is fixed. Each reaction acts on the child and in the opposite direction on the parent. The driving terms are local load moments, child reactions and a bounded sinusoidal wind pulse with a squared-sine envelope. Wind acts for 1.65 seconds, with different exposure on each branch. Semi-implicit Euler steps of at most 1/160 second advance the system. At 3.25 seconds of simulated time it takes the analytical resting pose and checks the residuals. A slow frame, last-second click or crossing through horizontal cannot change the result.

**Limits.** This is a linearised two-dimensional torsion model. It uses level-arm lever distances and lumped inertias. The connectors are stylized vertical rods or wires whose lengths adapt to the available space. In the first study, a rod extends upward from the arm to the fixed plum wing. That upward offset leaves the horizontal lever distance unchanged. The model does not assume every connector is under tension. A smooth angle limit bounds the drawing. It omits collisions, material flex, aerodynamic shape calculations and motion out of the page. The paper sprays appear after judgment and apply no load.

## Inspiration

The open spaces, fine lines and uneven arrangement of bold shapes in [Alexander Calder’s *1 Red, 4 Black plus X White*](https://calder.org/works/hanging-mobile/1-red-4-black-plus-x-white-1947/) (1947) inspired the paper mobile. The cutouts and their arrangements are original. Each movable silhouette doubles as a control. Slide the blue disc in the second study and you can see both arms respond, even before the gust.

[One Long Night Games’ *Die on Your Mark*](https://one-long-night-games.itch.io/die-on-your-mark) (December 2026, accessed December 24, 2026) suggested a way to connect procedural art with play. The creator credits Opus 5.6 for the procedural art and implementation. Here, the same paper shapes you drag show how the load settles. The game reuses no characters, images, subject matter or sound from that work.

Hermes opened the linked source pages on December 24, 2026. These include the [Anthropic release note](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (December 21, 2026), the [OpenAI release note](https://openai.com/index/introducing-gpt-6-3-astra/) (December 11, 2026), [vib3coded’s diorama comparison](https://x.com/vib3coded/status/2129255652820181200) (December 5, 2026) and [pr0mptcat’s comparison clip](https://x.com/pr0mptcat/status/2129349900185858255) (December 2026, accessed December 24, 2026). Model routing in the creator posts and the underlying physics of third-party demos remain unverified.

Counterpoise tests the hypothesis that one coding model can build a rendered mechanism that players manipulate directly and that displays the simulation’s actual state. This test provides no comparative evidence about model performance.

## Explicit bans avoided

The design excludes field guides, zines, atlases, branching stories, signal routing, readiness simulators and pressure plates. There is no score, paired-target matching, grid, camera orbit, export flow or autoplay solution. The game uses no fetched assets, external libraries, audio, music, sound effects, telemetry, private material or saved history.

## Verification

Offline checks in desktop Chromium and a 390 px wide viewport with emulated touch covered dragging, failed gusts, passing all three studies and restarting. Controls measured at least 44 × 44 CSS pixels, and neither layout had horizontal overflow. Physical touch devices and screen readers were not tested.
