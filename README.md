# linkedinGames

LinkedIn-style daily puzzles plus an arcade game in a single offline-capable web app (PWA), deployed to GitHub Pages. Light and dark themes.

## Games

| Game | Goal | Boards |
|------|------|--------|
| **Queens** | One crown in every row, column and colour region; crowns never touch. | 6×6 – 10×10 |
| **Zip** | Draw one path through every cell, visiting the numbers in order. | 5×5 – 8×8 |
| **Sudoku** | Every digit once per row, column and box. | 6×6 Mini, 9×9 Classic |
| **Rush** | Slide the cars and trucks along their lanes and drive the red car out of the exit. | 6×6 |
| **Drop** (arcade) | Drop numbered balls into a jar; two equal numbers merge into the next one up. Chase 2048 before the jar overflows. | — |

Every game has a **Daily** puzzle (the same for everyone that day, with streaks) and unlimited **Practice** in Easy, Medium, Hard and Expert. Any practice board can be shared as a challenge link so a friend gets the identical puzzle.

## Drop

- Real circle physics (fixed-step Verlet with position constraints): pieces stack, roll and settle without jitter.
- Only the five smallest pieces (2–32) are ever dropped; each merge scores the new number. Pieces resting above the dashed line for 1.6 s end the run.
- **Daily run**: the same piece order for everyone, one run per day, so daily scores are comparable. **Endless**: unlimited runs; Challenge shares your exact piece order.
- Controls: move/drag to aim, release or tap to drop (a tap during the short cooldown is queued, not lost). Keyboard: `←` `→` aim (Shift = bigger steps), `Space` drop, `P` pause.

## Rush

- **Par** is the exact minimum number of moves, computed with a breadth-first search over every reachable position.
- A move is one slide of one vehicle; sliding the same vehicle again straight away still counts as one move, the classic metric that par uses.
- **Hint** always shows an optimal next move, so following hints from the start solves the puzzle in exactly par.
- Easy and Medium boards are generated on the fly from the seed. Hard (14–22 moves) and Expert (23–46 moves) come from a bank of 412 boards found offline by hill-climbing, because puzzles that deep are too rare to find by random sampling on a phone. The seed picks the board and its colours, so daily puzzles and challenge links stay deterministic.
- Controls: drag a vehicle; or tap it, then tap an empty square in its lane; or Tab/click to select and use the arrow keys. `Z` undo, `R` reset, `H` hint.

## Navigation

- **Home** shows today's five dailies, your solve times / scores, streaks and progress, with Daily / Practice buttons for each game.
- Tabs switch games (a bottom tab bar on phones and tablets up to 1000 px, top tabs on wider screens). Each game keeps its progress while you switch, and only the visible game's clock runs.
- Every screen has its own URL (`#home`, `#queens`, `#zip`, `#sudoku`, `#rush`, `#drop`), so the browser and phone Back buttons work and screens can be bookmarked.
- After a daily, the win screen offers the next unsolved daily.

## Themes

Settings → **Theme**: Auto (follows the device), Light or Dark. The choice is applied before the page paints, so there's no white flash.

## Development

Everything lives in `Index.html` (copied to `index.html` by the Pages workflow), plus `manifest.json`, `sw.js` and `icons/`. Settings → **Run Engine Self-Test** checks every puzzle engine in the browser.
