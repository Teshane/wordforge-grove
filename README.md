# WordForge Grove

[![Competition](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![Rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Teshane/wordforge-grove/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![Reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Teshane/wordforge-grove/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

An entry to the make.fun competition [Build a Word Game People Want to Play](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01).

An original word-hunt game set in an enchanted grove-forge. Trace words across a
5×5 letter board, forge them into points against a 90-second clock, build combo
heat, and light the six Grove Gems.

Everything — name, theme, artwork, layout, and rules twists — is an original
creation for this project. The adjacency word-tracing mechanic is a generic
game idea; the grove/forge theme, combo-heat system, time-back bonuses, and gem
milestones are this game's own.

## How to play

1. **Trace a word** — drag (or tap tile-by-tile) across neighbouring tiles,
   diagonals included. Words must be at least 3 letters long and appear in the
   game's embedded dictionary of 3,859 common English words.
2. **Longer is richer** — points double with every extra letter
   (3 letters = 10, 4 = 20, 5 = 40, 6 = 80, 7 = 160, 8 = 320), and every forged
   word **adds seconds back to the clock** (+2s to +8s).
3. **Keep the heat up** — forging words in quick succession (within 6 seconds)
   raises a combo multiplier up to ×5. Score milestones at 150 / 400 / 800 /
   1400 / 2200 / 3200 light the six Grove Gems.

Release a drag to forge the word, or tap tiles and press **⚒ Forge Word**.
Already-harvested and non-dictionary words are rejected with friendly feedback.

### Controls

| Input | Action |
|---|---|
| Mouse / touch drag | Trace a word, release to forge |
| Click / tap tiles | Build a word step by step, then Forge Word |
| Enter | Forge the current word |
| Backspace | Remove the last letter |
| Esc | Clear the current selection |

When the clock runs out, a summary sheet shows your final score, words forged,
best word, top combo, gems lit, and accuracy — with a Play Again button.

## Design notes

- **Vowel-rich boards, guaranteed words.** Boards are drawn from a vowel-rich
  letter bag, then verified with a built-in solver (depth-first search with
  prefix pruning): a board is only dealt if at least 30 dictionary words —
  including at least 3 of length 5+ — can actually be traced on it.
- **Single file, fully offline.** `game/index.html` contains all CSS, JS, the
  full dictionary, and inline SVG art. No external scripts, fonts, images, or
  network calls of any kind — it runs from `file://` in desktop Chrome.
- **Sound** is tiny WebAudio oscillator chimes generated in code (no audio
  files), and failure never blocks play.
- **Deterministic demo states** for screenshots/QA: `index.html?demo=play`
  starts a seeded round with real forged words and a word mid-trace;
  `index.html?demo=end` shows a genuine end-of-round summary.

## Files

```
game/index.html   the complete game (single file, ~52 KB)
screenshots/      real browser renders: start screen, word being forged,
                  mid-game combo state, round summary
LICENSE           MIT
```

## License

MIT — see [LICENSE](LICENSE).
