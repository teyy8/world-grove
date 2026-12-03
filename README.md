# world-grove

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/teyy8/world-grove/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/teyy8/world-grove/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

Word Grove — grow a garden with words. Click touching letters on a grid to spell a word; every valid word plants a flower in your garden, the harvested letters regrow as fresh ones, and combos bloom. An original word game, not Wordle, Hangman or Scrabble: no 5-letter guesses, no gallows, no tile rack — the twist is the garden itself.

## How to play

1. Pick a mode and difficulty, press **Start growing**.
2. Click letters that touch — sideways, up, down or diagonally — each letter once per word. Click the last letter again to undo it.
3. Press **Plant word** (or Enter) to submit. Words need 3+ letters and must be real words from the built-in 1,919-word dictionary.
4. A valid word plants a flower, scores points, and regrows fresh letters where you harvested. Gold-star **bloom plots pay double**. A word you already planted does not count twice.
5. Goal (Timed / Daily): plant **12 flowers or reach 500 points in 3 minutes**. Endless mode has no clock.

**Controls:** mouse click to select letters, Enter to plant, Esc to clear. Sound toggle (WebAudio beeps, no audio files).

## Replayability

- **Daily Seed:** the same garden for everyone on the same date, a new garden every day.
- **Endless mode:** no timer — grow the biggest garden you can.
- **Difficulty:** Easy 5×5, Normal 6×6, Hard 7×7.
- **Streaks / combos:** consecutive valid words raise the multiplier up to ×2; best score is saved on the device.
- **Unlockable themes:** Spring (start), Summer at 200 pts, Autumn at 400 pts, Winter at 600 pts. Seasons also change every 5 words.
- **Fresh grids:** every game seeds 3 hidden dictionary words into the grid so a valid word is always findable.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 — or just open `game/index.html` directly in desktop Chrome. One offline file, no downloads, no account, no network needed to play.

## Screenshots

Staged with the game's own `?shot=` scenes (`shots.json`): `1-start.jpg` how-to-play, `2-play.jpg` a word half-spelled, `3-bloom.jpg` a planted word on a bloom plot (double points), `4-end.jpg` the finished garden.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards</sub>
