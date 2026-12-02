# Chess Coach

Chess Coach is a browser app for playing against a chess engine, saving and importing games, and learning why a move worked or what to play instead. The engines and rule-based coach run locally in the browser without an app account or API key. An optional Node server adds Gemini explanations grounded in the same Stockfish analysis.

## Run locally

Use Node.js 24 and npm:

```sh
npm ci
npm run dev
```

Open the URL printed by Vite. To try a review, open the **Opera Game** in the game library, click **Analyze game**, and select a move. Set `GEMINI_API_KEY` in the dev server's environment before starting Vite to enable built-in Gemini. Leave it unset to use the rule-based coach. See [Deploy](#deploy) for the production server and environment settings.

## What's inside

- **Play:** Choose the default Lichess-trained engine or Stockfish, White or Black, and one of six strength levels. Use **Load position (FEN)** to start from a custom position. The trained engine uses an opening book from rated games and a compact neural evaluation trained on Lichess data. Both engines run in browser workers. See [Training](training/README.md) for data, metrics, and reproduction steps.
- **Game library:** Load up to 20 recent public standard games by Lichess or Chess.com username, paste a PGN, or open a practice game. Imported games are saved in this browser's local storage. If Lichess doesn't provide the bulk export, the app tries its latest-game endpoint and labels the result.
- **AI coach:** Stockfish uses a nominal search depth of 12 plies (half-moves) for move-by-move review. Switch between Beginner (plain language and notation explanations) and Advanced (standard chess terms). The rule-based coach explains threats and alternatives, shows a best-move arrow, and offers practice tips. Reviews and selected moves are kept per game while the app is open. Win chances and accuracy are estimates, not official Lichess measurements.
- **Move explained:** Select a review move and choose **Explain this move** under the board. Play, pause, replay, or step through the move, checks, tactical targets, and hanging pieces with matching arrows and highlights. After analysis, the sequence also compares the engine verdict, strongest reply, and a better move when needed. Comparisons are labeled and never change the recorded game. Reduced-motion settings disable piece and caption animation; manual stepping remains available.
- **Opening explorer:** See the current position’s opening and ECO code when available, plus win, draw, and loss rates for up to eight moves. Click a move to play it on your turn or explore a variation in the coach without changing the recorded game. If the Lichess community database isn't available anonymously, the app uses the Lichess Masters database instead.

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        App["React and chess.js: play, game library, review"]
        Storage["Browser local storage: saved games and provider settings"]
        Stockfish["Stockfish worker: play and move-by-move review"]
        Learned["Lichess-trained engine worker: play"]
        Rules["Rule-based review and prompt builders"]
        App <-->|"save and load"| Storage
        App <-->|"positions, scores, and moves"| Stockfish
        App <-->|"positions, scores, and moves"| Learned
        App -->|"moves and Stockfish evaluations"| Rules
        Rules -->|"explanations, tips, and prompts"| App
    end
    Sites["Lichess and Chess.com APIs"] -->|"public games and Lichess opening data"| App
    subgraph Offline["Offline training"]
        Data["Lichess evaluated positions and rated game exports"]
        Train["Python training and opening book builder"]
        Data --> Train
    end
    Train --> Assets["Shipped weights, opening book, and metrics"]
    Assets --> Learned
    App -->|"same-origin POST /api/coach"| Server["Node coach handler: Vite dev middleware or production server"]
    Server <-->|"generateContent and model response"| Gemini["Google Gemini API"]
    Server -->|"generated coach text"| App
```

The [play view](src/Play.tsx) can use either worker. The [review view](src/Analysis.tsx) uses Stockfish and builds explanations from the evaluations before and after each move. The [Python pipeline](training/README.md) runs separately and is not required to play or review games. Custom providers are called directly from the browser, not through the Node handler.

## How the Gemini coach works

Built-in Gemini is the default when the app server has a Gemini key. Visitors don't need a key. If the server is not configured or a request fails, the existing rule-based review remains available. Visitors can also switch to the rule-based coach in **AI coach → Coach settings**.

1. At startup, the browser checks `GET /api/coach/status`. Its `available` flag reports whether a key is configured, not whether Gemini will answer.
2. The browser sends `POST /api/coach` with JSON fields `system` and `user`. The [Node handler](server/coach.mjs) checks the origin and prompt size before forwarding those strings as Gemini's `systemInstruction` and user `contents`.
3. The server calls `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-lite:generateContent` by default, with the server key in the `x-goog-api-key` header. It takes the first candidate's non-thinking text parts and returns `{"answer":"..."}` to the browser.

The [prompt builders](src/llm.ts) ask for plain text grounded in the supplied facts, not new moves, evaluations, or tactical claims. Beginner mode asks for plain-language notation and explanations; Advanced mode asks for concise chess terminology.

| When | What the browser sends |
| --- | --- |
| Select an analyzed move | The played and recommended moves in standard algebraic notation (SAN), before/after positions in FEN, Stockfish scores or mate distances and principal variations in SAN, the move grade and loss estimates, plus local tactical findings. Asks for 2–4 sentences comparing the moves. |
| Finish game analysis | Estimated accuracy for each side, move facts for up to three critical positions, and practice themes. Asks for a short recap and practical advice. |
| Submit **Ask the coach** | The question, current board FEN, and the current evaluation and selected move facts when available. Asks for a short answer limited to supported variations. |

The built-in app prompts do not send the raw PGN or saved game library. Model text can still be wrong; the board, Stockfish output, and rule-based explanation remain available. Requests may incur charges for the operator of the configured key.

### Custom providers

In **Coach settings**, visitors can alternatively connect an OpenAI-compatible Chat Completions endpoint or Anthropic Messages with their own model and API key. For an OpenAI-compatible provider, enter an API base URL such as `https://api.openai.com/v1`, not the full completions route. The provider must allow cross-origin browser requests; Anthropic uses its explicit direct-browser-access header. A visitor's key is kept only in tab memory and removed on disconnect or reload; the provider, URL, and model are remembered in local storage.

## Sample outputs from a local run

### Opera Game: 17. Rd8#

Stockfish 18 Lite searched the position before White's last move to depth 12. The bundled game starts in the **Game library**; to reproduce, analyze it and jump to the final move. The FEN before the move was:

```text
1n2kb1r/p4ppp/4q3/4p1B1/4P3/8/PPP2PPP/2KR4 w k - 0 17
```

**Stockfish result:** mate in 1, best move `d1d8` (`Rd8#` in SAN).

**Beginner rule-based coach** (generated by the app's explanation function):

> Rd8# = rook to d8, checkmate. The king on e8 cannot escape: its pieces block f7 (its own pawn), f8 (its own bishop); d7, d8, e7 are under attack. No piece can block the check or take the attacker.

**Live Gemini request:** The same move facts were sent to `POST /api/coach` using the default model. Gemini timed out on the first attempt and returned `503 UNAVAILABLE` on the retries. The local endpoint returned HTTP 502 and the following body, so this run did not produce a Gemini explanation:

```json
{"error":"Built-in coach unavailable."}
```

### Lichess-trained engine benchmark

Four-game sanity check from `node training/benchmark.mjs` (game-result lines):

```text
White vs random: win by mate at ply 65; trained engine material margin 41
Black vs random: win by mate at ply 42; trained engine material margin 20
White vs Stockfish skill 0: loss by mate at ply 16; trained engine material margin -1
Black vs Stockfish skill 0: loss by mate at ply 37; trained engine material margin -1
```

This is not an Elo estimate, and time-limited search can change the results. The [shipped training metrics](public/lichess-engine/manifest.json) report mean absolute error of **272.8 centipawns** versus **564.7** for material alone on **15,190 held-out positions**, measured against capped target residuals, not an independent test set. See [Training](training/README.md) for the Python setup, data sources, and evaluation details.

## Testing

Run `npm test`. In a local run with Node.js 24:

```text
 Test Files  14 passed (14)
      Tests  74 passed (74)
```

Run `npm run build` to type-check the app and build the browser assets in `dist/`.

## Deploy

For **built-in Gemini**, deploy to a Node.js 24 host. Configure `GEMINI_API_KEY` as a server secret; never put it in a `VITE_*` variable. Then run:

```sh
npm ci
npm run build
npm start
```

`npm start` serves `dist/` and the coach API on the same origin (default `0.0.0.0:5173`; override with `HOST` and `PORT`). Set `GEMINI_MODEL` to override `gemini-3.1-flash-lite`. The coach endpoint requires the app's origin; behind an HTTPS reverse proxy, set `COACH_ORIGIN` to the browser-facing origin (for example, `https://coach.example`).

Requests are capped at 32 KiB, prompt text at 16 KiB, and replies at 450 model tokens. The server allows 15 requests per minute per connection IP and 100 upstream attempts per UTC day across all clients, including retries; set `COACH_MAX_REQUESTS_PER_DAY` to override the daily cap. Limits are per process, reset when the process restarts, and do not replace provider-side quota controls. Clients behind a reverse proxy share its IP limit. Each Gemini attempt times out after at most 15 seconds; transient failures may be retried twice within a single 30-second deadline.

For **static hosting**, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The Pages workflow checks PRs and deploys builds from `main`. Relative asset URLs support the project site. GitHub Pages does not run the Node coach server; visitors still have rule-based coaching and custom providers there.

Stockfish.js binaries are copied from the npm package on install. Stockfish and its browser port are GPLv3; the [matching browser-port source (v18.0.8)](https://github.com/nmrugg/stockfish.js/tree/v18.0.8) and the GPL notice included in `dist/engine/COPYING.txt` apply to the distributed engine. Lichess games and opening data come from the [Lichess API](https://lichess.org/api); Chess.com games come from the [Chess.com Published Data API](https://www.chess.com/news/view/published-data-api).
