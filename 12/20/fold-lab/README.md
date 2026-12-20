# Fold Lab

A small offline paper-folding puzzle. Fold a four-by-four virtual sheet, punch holes through its layers, unfold, and match five authored target silhouettes. Every target was generated from a real sequence of folds and punches in the same model used by the game.

## Inspiration
A general interest in tactile interfaces and little experiments that reveal a rule through play. All patterns and text are invented, with no personal material.

## How to open
Open `index.html` directly in a modern browser on phone or desktop. No network, account, package, installation, or server needed.

## Controls
Press **Fold left over right** or **Fold top over bottom** to toggle each center fold. Tap or keyboard-focus a cell of the folded sheet and activate it to toggle a punch. **Undo punch** reverses the last punch; **Unfold & compare** shows the resulting four-by-four sheet and gives exact missing/extra-hole counts. **Fresh sheet** retries the current pattern; **Next pattern** advances after a match. Changing either fold starts with fresh unpunched paper. A punch reflects across each selected fold; there is no paper rotation or diagonal fold. Your progress lives only in the current tab.

## Why it was built
To make spatial symmetry a tangible 2–3 minute puzzle rather than another settings panel or checklist. The paper is small enough to understand immediately but the later patterns reward anticipating what a hole through multiple layers will do.

## Format choice
- **Lane:** `game_or_puzzle`
- **Mechanic:** fold a paper grid, toggle punched cells, unfold and compare against a solvable target.

## Explicit bans avoided
Not a field guide, atlas, zine, codex, branching story, choose-your-own adventure, signal/router/cartographer/constellation puzzle, launch or readiness simulator, scorecard, rubric meter, or abstract agent preflight. No family, travel, baseball, or local content.
