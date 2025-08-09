# Terminal-Based MVP Requirements (macOS Local Only)

## 1) Scope
- A simple terminal (CLI) application that runs locally on a MacBook (localhost only).
- No GUI; all interaction and output via the console.
- Start and stop strictly through console commands.

## 2) Followed Tickers
- aapl, amd, msft, nvda, tsla, meta, spy, qqq, iwm, uvxy, pltr, baba, rivn, sofi, lcid

## 3) Real‑Time Technical Indicators
Continuously collect and maintain real‑time calculations for each tracked ticker, including but not limited to:
- VWAP
- RSI, RSI divergence, RSI 30/70 level crossings
- EMA crossovers (e.g., 9/21 or 12/26)
- MACD (line, signal, histogram)
- SMA(50), SMA(200)
- Bollinger Bands (BB) and BB Squeeze detection
- Volume breakout
- Trendline convergence and retests (data-driven approximations acceptable in MVP)
- VWAP bounce
- Gap fills

Notes:
- Data latency is best effort; sub-second updates are ideal but not required for MVP.
- Use any reliable real-time/near real-time source permissible for local use.

## 4) LLM Decisioning (OpenAI SDK)
- For each ticker, feed the latest indicator snapshot to GPT-5 via the OpenAI SDK.
- Receive a structured recommendation per ticker:
  - action: BUY | SELL | HOLD
  - confidence: 0–100 (%)
  - rationale: short text

## 5) Day‑Trading Philosophy (Intraday Only)
- The LLM must assume positions are not held overnight.
- Favor quick entries/exits and multiple intraday trades per symbol when justified.

## 6) Output Cadence & Filtering
- Every 60 seconds, print to the console a summary table of recommendations across all tickers.
- Sort by confidence descending.
- Discard any recommendation with confidence < 55% (do not show).

## 7) Operations
- Start: a single console command to start the runtime loop (data → indicators → LLM → print).
- Stop: graceful shutdown via console interrupt (e.g., Ctrl+C) or a dedicated stop command.

## Acceptance Criteria
- Running the app prints a refreshed recommendations summary every 60 seconds.
- Each printed row contains ticker, action, confidence (>= 55% only), and brief rationale.
- Recommendations appear sorted by confidence (highest → lowest).
- App is operable entirely from the terminal on macOS; no external services beyond data source and OpenAI are required to run.
- Start/stop can be executed via console commands as described.
