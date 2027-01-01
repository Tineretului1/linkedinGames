# linkedinGames

LinkedIn-style daily puzzles plus chess and three arcade games in a single offline-capable web app (PWA), deployed to GitHub Pages. Light and dark themes.

## Games

| Game | Goal | Boards |
|------|------|--------|
| **Queens** | One crown in every row, column and colour region; crowns never touch. | 6×6 – 10×10 |
| **Nonogram** | Fill cells from the row and column number clues to reveal a hidden pixel-art picture. | 5×5 – 15×15 |
| **Zip** | Draw one path through every cell, visiting the numbers in order. | 5×5 – 8×8 |
| **Sudoku** | Every digit once per row, column and box. | 6×6 Mini, 9×9 Classic |
| **Rush** | Slide the cars and trucks along their lanes and drive the red car out of the exit. | 6×6 |
| **Patches** | Split the grid into rectangles, each containing exactly one clue. A clue gives the area and the shape (square, wide, tall or any). | 6×6 – 8×8 |
| **Chess** | Learn from zero, play the computer with a coach, solve puzzles. | 8×8 |
| **Drop** (arcade) | Drop numbered balls into a jar; two equal numbers merge into the next one up. Chase 2048 before the jar overflows. | — |
| **Stack** (arcade) | Tap to drop a sliding block onto the tower; whatever overhangs is sliced off. Land it perfectly to keep it whole. | — |
| **Rows** (arcade) | Turn and drop falling pieces to fill whole rows, which clear. It speeds up every 10 rows; the run ends when the pile reaches the top. | — |

Every puzzle and arcade game has a **Daily** puzzle (the same for everyone that day, with streaks) and unlimited **Practice** in Easy, Medium, Hard and Expert. Any practice board can be shared as a challenge link so a friend gets the identical puzzle.

## Chess

- **Learn**: 20 short lessons played on the board, from how the pieces move to forks, pins and finishing a won game. Progress is saved.
- **Play**: five levels, White or Black. The **coach** checks each move before the computer answers; a move that loses material or allows mate is stopped, explained, and can be taken back. Hint explains its suggestion, Undo is unlimited, and an unfinished game is kept.
- **Puzzles**: 957 positions from real games, one daily with a streak (harder towards the weekend) and Easy, Medium and Hard sets sorted by rating. You watch the opponent's mistake, punish it, and every move is explained; a wrong move gets his best reply on the board; after solving you can replay it move by move. Source: the [Lichess puzzle database](https://database.lichess.org/#puzzles) (CC0), checked with Stockfish. The explanations come from `ChessTeach`, which reads them off the board.
- The engine (`chessEngineFactory`) knows all the rules: castling, en passant, promotion, stalemate, repetition, the 50-move rule and bare kings. It runs in a Web Worker built from its own source, with a same-thread fallback. Lower levels search less and misjudge positions on purpose.
- Controls: tap a piece and a dot, or drag. Keyboard: arrows move the cursor, `Enter` picks up and drops, `Esc` cancels.

## Nonogram

- Each number is a block of filled cells in that row or column, in order, with at least one empty cell between blocks. Pick **Fill** or **Cross**, then tap or drag along a row or column (the drag locks to the first direction you move). Right-click crosses on desktop. A clue fades when its line is right; with auto-check on, wrong cells turn red.
- Easy is 5×5, Medium 10×10 with a hidden picture, Hard 10×10 mystery sprites, Expert 15×15. The daily goes from Easy on Monday to Expert at the weekend.
- Pictures are hand-drawn pixel art (29 of them, in colour); sprites are random mirrored shapes smoothed into blobs. Every board is kept only if line logic alone solves it, which also proves it has exactly one answer. Solving reveals the picture in colour.
- **Hint** first flags a wrong cell, then shows the line where the clue forces the most cells and which ones.

## Patches

- Shikaku-style rectangles, like LinkedIn's Patches. A clue's number is the patch's area; its outline is the shape: square, wide, tall, or a dashed circle for any rectangle. A clue with no number can be any size of its shape.
- Every puzzle has exactly one solution (checked by a full backtracking solver). Harder levels turn more clues into "any shape" and hide some sizes.
- The Daily climbs through the week: easy 6×6 on Monday up to expert 8×8 on Sunday.
- Hint first flags a patch that can't stay (and says why), otherwise shows the clue with the fewest possible rectangles.
- Controls: drag to draw (it replaces overlapped patches), tap a patch to remove it. Keyboard: arrows, `Enter` for each corner, `Delete`, `Z` undo, `H` hint.

## Drop

- Real circle physics (fixed-step Verlet with position constraints): pieces stack, roll and settle without jitter.
- Only the five smallest pieces (2–32) are ever dropped; each merge scores the new number. Pieces resting above the dashed line for 1.6 s end the run.
- **Daily run**: the same piece order for everyone, one run per day, so daily scores are comparable. **Endless**: unlimited runs; Challenge shares your exact piece order.
- Controls: move/drag to aim, release or tap to drop (a tap during the short cooldown is queued, not lost). Keyboard: `←` `→` aim (Shift = bigger steps), `Space` drop, `P` pause.

## Stack

- Isometric tower: a block sweeps back and forth above the top, alternating between the two axes. Tap (or `Space`) to drop it; the overhang is cut off and falls, so the next block is the size of the overlap. Missing the tower entirely ends the run.
- **Perfect**: landing within 3 units of the block below snaps it into place and scores 2 instead of 1. From the 3rd perfect in a row the block grows back a little each time.
- The blocks speed up as the tower grows. The seed fixes the colours and the side every block starts from, so the **Daily run** (one per day) and Challenge links give everyone the same tower.
- When a run ends the camera pulls back to show the whole tower.

## Rows

- A 10×18 well with seven four-block pieces. They come in shuffled sets of seven, so no piece stays away for long. The next three are shown, and **Hold** saves one piece for later (once per piece).
- **Score**: 100 / 300 / 500 / 800 for one to four rows at once, plus 50 per step of a combo, all times the level. Each cell of soft drop adds 1 point, and each cell of hard drop adds 2.
- A landed piece can still be nudged for half a second. Moving it restarts that delay at most 15 times.
- The seed fixes the piece order, so the **Daily run** (one per day) and Challenge links are the same for everyone. Leaving the game or the app pauses the run.
- Controls: tap anywhere to turn, pull down to drop, drag to move, tap the Hold box to hold, swipe up to pause; touch screens also get buttons. Keyboard: `←` `→` `↓` move, `↑`/`X` turn, `Z` turn back, `Space` drop, `C` hold, `P` pause.

## Rush

- **Par** is the exact minimum number of moves, computed with a breadth-first search over every reachable position.
- A move is one slide of one vehicle; sliding the same vehicle again straight away still counts as one move, the classic metric that par uses.
- **Hint** always shows an optimal next move, so following hints from the start solves the puzzle in exactly par.
- Easy and Medium boards are generated on the fly from the seed. Hard (14–22 moves) and Expert (23–46 moves) come from a bank of 412 boards found offline by hill-climbing, because puzzles that deep are too rare to find by random sampling on a phone. The seed picks the board and its colours, so daily puzzles and challenge links stay deterministic.
- Controls: drag a vehicle; or tap it, then tap an empty square in its lane; or Tab/click to select and use the arrow keys. `Z` undo, `R` reset, `H` hint.

## Navigation

- **Home** shows today's six puzzle dailies, your solve times / scores, streaks and progress, with Daily / Practice buttons for each game.
- Tabs switch games (a bottom tab bar on phones and tablets up to 1000 px, top tabs on wider screens): Home, the six puzzles, and **Arcade**, a hub for Drop, Stack and Rows (`#arcade`). Home lists only the puzzles, with links to Chess (`#chess`) and the Arcade. Each game keeps its progress while you switch, and only the visible game's clock runs.
- Every screen has its own URL (`#home`, `#queens`, `#zip`, `#sudoku`, `#rush`, `#patches`, `#drop`, `#stack`, `#rows`, `#chess`), so the browser and phone Back buttons work and screens can be bookmarked.
- After a daily, the win screen offers the next unsolved daily.

## Themes

Settings → **Theme**: Auto (follows the device), Light or Dark. The choice is applied before the page paints, so there's no white flash.

## Development

Everything lives in `Index.html` (copied to `index.html` by the Pages workflow), plus `manifest.json`, `sw.js` and `icons/`. Settings → **Run Engine Self-Test** checks every puzzle engine in the browser.
