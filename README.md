# Chess Coach (Browser Chess Trainer)

## Overview

Chess Coach is a browser app for playing against an engine, importing games, and learning what happened on the board. Play and rule-based coaching run in the browser without an app account or API key. An optional Node.js server adds Gemini explanations based on the same Stockfish analysis.

## Problem Statement

An engine score can tell a player that a move was weak without showing what it missed. Chess Coach connects the score to the position, the threats, and a concrete alternative the player can replay.

**Key Features**

- **Play:** Choose the default Lichess-trained engine or Stockfish, play White or Black, pick one of six strength levels, or start from a custom FEN position.
- **Game library:** Replay built-in practice games, paste a PGN, or import up to 20 recent public standard games by Lichess or Chess.com username. If the Lichess bulk export is unavailable, the app tries its latest-game endpoint. Imported and saved games stay in this browser.
- **Browser-local coaching:** Get move-by-move Stockfish review, explanations of threats and alternatives, best-move arrows, and practice tips. Beginner mode explains notation in plain language; Advanced mode uses standard chess terms.
- **Move walkthroughs:** Use **Explain this move** to replay or step through checks, threats, and engine alternatives without changing the recorded game. Reduced-motion settings disable piece and caption animation without removing manual stepping.
- **Opening explorer:** See opening names, ECO codes, and win, draw, and loss rates when available. Play a suggested move or try it as a review variation. The explorer falls back to Lichess Masters when anonymous access to the community database is unavailable.
- **Optional generated explanations:** Add move explanations, game recaps, and answers to **Ask the coach** with built-in Gemini or a custom provider. The rule-based coach remains available without either.

## Tech Stack

- **Frontend:** React, TypeScript, Vite, chess.js, and react-chessboard.
- **Chess engines:** Stockfish.js 18 Lite and a Lichess-trained engine, both in Web Workers.
- **Optional backend:** Node.js 24 with the Gemini API.
- **Training and checks:** Python for offline training and Vitest for tests.

### Run Locally

With Node.js 24 and npm:

```sh
npm ci
npm run dev
```

Open the URL printed by Vite. In the **Game library**, open the **Opera Game**, select **Analyze game**, and jump to the final move. In a recorded local run, Stockfish found mate in one with `17. Rd8#`; the Beginner coach explained why the king had no escape and no piece could block or capture the rook. Gemini was unavailable during that run and was not needed for the explanation.

Run `npm test` for tests and `npm run build` to type-check and build `dist/`.

### Enable Optional Coaching

Set `GEMINI_API_KEY` in the Vite server's environment before running `npm run dev`. Built-in Gemini becomes the default when a server key is configured. Otherwise, or when a request fails, rule-based coaching still works. To switch it off, use **AI coach → Coach settings**.

In **Coach settings**, visitors can instead connect an OpenAI-compatible Chat Completions endpoint or Anthropic Messages with their own key and model. Use an API base URL such as `https://api.openai.com/v1`, not the full completions URL. Custom providers must accept cross-origin browser requests; Anthropic uses its direct-browser-access header. The key stays in tab memory and is cleared on disconnect or reload; only provider, URL, and model settings are saved locally.

## Deployment

**Static hosting:** The GitHub Pages workflow checks pull requests and deploys builds from `main`. In the repository, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. Pages serves the browser app with rule-based coaching and optional custom providers; it does not run the Node Gemini server.

**Built-in Gemini:** On a Node.js 24 host, configure `GEMINI_API_KEY` as a server secret, never as a `VITE_*` variable. Then run:

```sh
npm ci
npm run build
npm start
```

`npm start` serves `dist/` and the coach API on the same origin. There is no need for a separate frontend host.

| Server variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Enables the built-in coach without requiring a key from visitors |
| `GEMINI_MODEL` | Overrides the default model, `gemini-3.1-flash-lite` |
| `HOST`, `PORT` | Defaults to `0.0.0.0:5173` |
| `COACH_ORIGIN` | Set to the browser-facing origin behind an HTTPS reverse proxy, for example `https://coach.example` |
| `COACH_MAX_REQUESTS_PER_DAY` | Overrides the default 100 upstream attempts per UTC day, including retries |

The server requires the app's origin and limits requests to 32 KiB, prompt text to 16 KiB, replies to 450 model tokens, and traffic to 15 requests per minute per connection IP. Clients behind a reverse proxy share its IP limit. Gemini attempts time out after at most 15 seconds, with up to two retries within a single 30-second deadline. Limits are per process, reset on restart, and do not replace provider quotas. Requests may incur charges for the key owner.

Stockfish.js binaries are copied on install. The distributed engine is GPLv3; see the [matching browser-port source (v18.0.8)](https://github.com/nmrugg/stockfish.js/tree/v18.0.8) and the notice included in `dist/engine/COPYING.txt`.

## Architecture & Design Decisions

- **Keep play and review local.** [Play](src/Play.tsx) can use either engine worker; [review](src/Analysis.tsx) uses Stockfish at a nominal depth of 12. The rule-based coach compares evaluations before and after a move. Win chances and accuracy are estimates, not official Lichess measurements.
- **Separate storage from lookups.** Saved games stay in local storage; selected moves and reviews are kept per game while the app is open. Imports and opening lookups use the [Lichess API](https://lichess.org/api) and [Chess.com Published Data API](https://www.chess.com/news/view/published-data-api).
- **Use engine facts for optional model text.** The browser checks `GET /api/coach/status` for key availability, then sends `system` and `user` to `POST /api/coach`. The [Node handler](server/coach.mjs) checks the request and forwards it to Gemini. Built-in prompts include relevant positions, engine scores and variations, tactical findings, recap details, or the user's question—not the raw PGN or saved library. Model text can still be wrong; the board, engine analysis, and rule-based explanation remain available. Custom providers are called directly from the browser.
- **Train offline.** The Lichess-trained engine ships with a compact neural evaluation and an opening book from rated games. The [training pipeline](training/README.md) and [shipped metrics](public/lichess-engine/manifest.json) describe the data and validation; training is not needed to play or review games.

## Current Status

Playable browser app with optional server-generated explanations.

Completed:

- Engine play, game imports, an opening explorer, and interactive move review.
- Rule-based explanations and optional Gemini or custom provider integrations.
- GitHub Pages workflow for the static app and a Node.js server for same-origin coaching.

Next Steps:

- No release milestone is specified in the repository.

## Future Improvements

- Possible extensions include saving analysis results between sessions and expanding the evaluation of the Lichess-trained engine beyond the current validation metrics and sanity checks.

## Why This Project Exists

Chess players should be able to see why an alternative works, not just that an engine prefers it. Keeping the board, engine lines, and explanations together makes a review easier to turn into practice without requiring an account or paid AI service.

## Author

Originally built by [Hash-Noone](https://github.com/Hash-Noone), with contributions from Ikpe Moses Agiga.
