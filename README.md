# ♞ Knight-Wiz

*Learn from every game.*

A free, animated chess game analyser that runs in your phone or desktop browser. Enter a Chess.com username, pick a game and see where it was won or lost.

## Features

- Home page with rating cards, game history, win/loss markers and accuracy
- Opening names, book moves and a short plan for common openings
- Recent standard games from any public Chess.com username
- Paste any PGN, or try the built-in demo game
- One-screen review with a talking coach, move strip and evaluation bar
- Game summary with accuracy, move counts, improvement tips and opening details
- Move labels: Book, Best, Excellent, Good, Inaccuracy, Mistake and Blunder, each with its own road-sign symbol
- Better move shown as a blue arrow, with a short plain-English tip
- Autoplay, board flip, Best move and "Go through my mistakes"
- Estimated accuracy for both players
- Clock times, time taken per move and a count of moves played within any number of seconds
- Opening trainer built from your own games, with Stockfish checking your moves
- Retry your mistakes as puzzles that return after a few days
- Finished analyses saved in your browser (latest 100 games)
- Optional sync across devices through your own private GitHub repository. Create a fine-grained token with Contents read and write for that repository only, and never commit it

## Tech stack

| Part | Used for |
|---|---|
| HTML, CSS, vanilla JavaScript | The whole app, in one `index.html` |
| [chess.js](https://github.com/jhlywa/chess.js) 0.10.3 | PGN reading and move rules |
| [Stockfish.js](https://github.com/nmrugg/stockfish.js) 19 lite (10.0.2 as fallback) | Position analysis in a Web Worker |
| [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings) | Opening names and book moves |
| Chess.com Published Data API | Public game archives, no login |
| Browser `localStorage` | Saved username and analyses |
| GitHub Pages | Free static hosting |

There is no backend, build step or API key. chess.js loads from cdnjs. For Stockfish 19, place `stockfish-19-lite-single.js` and `stockfish-19-lite-single.wasm` from the [v19.0.2 release](https://github.com/nmrugg/stockfish.js/releases/tag/v19.0.2) beside `index.html`.

## How it works

1. **Fetch:** the app reads your monthly archive list, then loads the newest months until it has up to 30 standard games. Variants such as Chess960 are skipped.
2. **Parse:** chess.js turns the PGN into a list of moves and a position (FEN) for each step.
3. **Analyse:** Stockfish evaluates every position in a background worker, so the screen stays responsive.
4. **Score:** each evaluation (centipawns, from White's side) becomes a winning chance:

   `win% = 100 / (1 + e^(-0.00368208 × centipawns))`

   A forced mate counts as 100% or 0%.
5. **Classify:** the label depends on how much winning chance the mover lost.

   | Loss (percentage points) | Label |
   |---|---|
   | In the opening list and under 10 | Book |
   | Engine's choice or checkmate | Best |
   | Under 2 | Excellent |
   | 2 to under 5 | Good |
   | 5 to under 10 | Inaccuracy |
   | 10 to under 20 | Mistake |
   | 20 or more | Blunder |

6. **Accuracy:** follows [Lichess's published method](https://lichess.org/page/accuracy). Each move scores `103.1668 × e^(-0.04354 × loss) - 3.1669`. The game score averages a volatility-weighted mean and a harmonic mean of those. It is not Chess.com's private CAPS2 score.
7. **Explain:** simple rules check for allowed or missed mates, pieces that can be taken and the engine's preferred move.
8. **Save:** evaluations are stored under a key made from the moves. A saved result is reused if its depth is at least the selected one. The oldest results are removed when storage is full.

## Analysis levels

| Level | Depth | Time limit per position |
|---|---|---|
| Fast | 10 | 1.5 s |
| Normal | 13 | 1.95 s |
| Deep | 16 | 2.4 s |

The search stops at whichever limit it reaches first.

## Run your own

1. Put `index.html` in a public GitHub repository.
2. Open **Settings → Pages → Deploy from a branch → main / (root)**.
3. Visit `https://<username>.github.io/<repository>/`.

An internet connection is needed to load the app, libraries and games.

## Limitations

- Labels and accuracy are estimates and differ from Chess.com's own analysis.
- Tips are rule-based and can miss deeper ideas.
- Saved results stay on one browser and are lost if site data is cleared.

## Credits and notes

Stockfish is licensed under GPL-3.0 and chess.js under BSD-2-Clause. Chess piece images are by Colin Burnett (CC BY-SA 3.0). This project is not affiliated with or endorsed by Chess.com.
