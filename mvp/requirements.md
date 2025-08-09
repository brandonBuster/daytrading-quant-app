# Day Trading App - Numbered Specifications and Data Flow

## 1. Goal & Scope
1.1 Goal: Real-time monitor a watchlist, compute underlying quant metrics (e.g., Bollinger Band components), send features to an LLM, and get actionable intraday recommendations.

1.2 Application should be stopped and started from console and run locally on desktop

1.3 Tickers with buy/sell recomendations, along with confidence indicators and aggressiveness indicators (showing how aggressively to buy/sell)

1.4 Each recommendation and its metadata should be logged

1.5 Also log how profitable each trade recomendation would've have been according to real-life movements

1.6 Out of scope (v1): Live order execution, options data, alt-data sources, multi-account optimization.

## 2. Core User Stories 
2.1 Preconfigured tickers are set at system-level
2.2 (Phase 1) Live metrics are updated every 1–2 seconds.  
2.3 (Phase 1) LLM returns Buy/Sell/Hold recommendations with confidence, time horizon, and aggressiveness score.  
2.4 (Phase 1) If holding a stock, receive early sell alerts for expected 5–10 minute drawdowns.  
2.5 (Phase 1) Ability to backtest, score, and compare recommendation quality.  
2.6 View complete explainability logs for each recommendation.

## 3. Data & Indicators
3.1 (Phase 1) Data Feeds: Price/volume (1s bars or tick), optional order book, symbol metadata.  
3.2 (Phase 1) Derived Features:  
 3.2.1 Bollinger components (SMA, rolling σ, %B, Bandwidth).  
 3.2.2 Moving averages (SMA/EMA, crossovers, slope).  
 3.2.3 Volatility metrics (ATR, realized σ, Parkinson).  
 3.2.4 Momentum/oscillators (RSI, Stoch, MACD, ROC).  
 3.2.5 Volume-based indicators (VWAP, OBV, relative volume).  
 3.2.6 Microstructure (bid/ask spread, imbalance).  
3.3 Update cadence: Compute features every ≤1s; end-to-end latency ≤2.5s P95.

## 4. LLM Integration
4.1 (Phase 1) Prompt Contract: Strict JSON schema with defined fields (symbol, action, aggressiveness, position size, confidence, time horizon, sell risk, rationale, key features, stop loss, take profit).  
4.2 (Phase 1) Inputs: Latest OHLCV, indicator snapshot, position state, risk constraints, timestamp.  
4.3 (Phase 1) Output Guardrails: JSON schema validation, reprompt if invalid, temperature ≤0.3.  
4.4 (Phase 1) Recommendation Logic:  
 4.4.1 Aggressiveness mapped to allowable position size.  
 4.4.2 Prefer confluence of multiple bullish/bearish signals.  
 4.4.3 Conflict handling — default to HOLD unless confidence threshold met.

## 5. Decision & Alerting
5.1 (Phase 1) Entry alerts when BUY confidence ≥ threshold and liquidity OK.  
5.2 (Phase 1) Exit alerts if SELL or high short-term drop risk detected.  
5.3 (Phase 1) Re-evaluation every 1s with 60s cooldown per ticker after alert.  
5.4 Option to snooze alerts per ticker or globally.

## 6. Position Awareness
6.1 (Phase 1) Paper trading simulator with slippage model and FIFO lot tracking.  
6.2 Live broker integration (read-only in v1.2, execution later).

## 7. Performance Tracking & Experimentation
7.1 (Phase 1) Logging: Store input hash, prompt, model ID, JSON output, decision, fill prices, PnL path, latency.  
7.2 (Phase 1) Metrics: Hit rate, PnL per trade, Sharpe, Sortino, max drawdown, win/loss ratio, hold time, slippage, latency.  
7.3 (Phase 1) Calibration: Compare model confidence to realized outcomes.  
7.4 (Phase 1) A/B testing for model/prompt variants.

## 8. Risk & Compliance
8.1 Hard trading limits (max concurrent positions, max per-symbol size, daily loss cap).  
8.2 Avoid trading during halts or in illiquid symbols.  
8.3 Disclaimers and acknowledgment gating before use.  
8.4 Compliance with real-time data licensing.

## 9. Architecture (High Level)
9.1 (Phase 1) Ingestion: WebSocket → message bus → real-time store.  
9.2 (Phase 1) Feature Calculation: Streaming jobs → rolling windows → online feature store.  
9.3 (Phase 1) Decision Service: Fetch features, call LLM, validate JSON, persist result.  
9.4 (Phase 1) Risk Engine: Apply thresholds and cooldowns → trigger alerts.  
9.5 (Phase 1) Execution Adaptor: Paper fills (v1), live broker read-only (v1.2).  
9.6 (Phase 1) Observability: Metrics, tracing, replay capability.

## 10. UI/UX
10.1 Watchlist grid with price, % change, key indicators, LLM recommendation, confidence, aggressiveness.  
10.2 Symbol detail page with chart overlays, rationale bullets, stop/target suggestions.  
10.3 Positions panel with open PnL, lot details, suggested exits.  
10.4 Alerts tray with timestamps and confirm buttons.  
10.5 Performance tab with scorecards and PnL curves.

## 11. Configurability
11.1 (Phase 1) Per-symbol: Indicator windows, thresholds, liquidity filters.  
11.2 (Phase 1) Global: Risk budget, max aggressiveness, alert cadence, trading hours.  
11.3 (Phase 1) Model: Switch LLM, prompt version, temperature, timeout.

## 12. Acceptance Criteria
12.1 (Phase 1) Live monitoring updates indicators every ≤2s P95.  
12.2 (Phase 1) All required metrics (SMA, σ, %B, RSI, MACD, VWAP, ATR) computed and exposed.  
12.3 (Phase 1) LLM returns valid JSON with required fields within ≤1.5s P95.  
12.4 (Phase 1) If holding and high short-term drop risk is flagged, sell alert generated within 2s.  
12.5 (Phase 1) All recommendations logged and scored against PnL outcomes.  
12.6 Aggressiveness values respect user risk caps.

## 13. APIs
13.1 (Phase 1) GET /features returns latest feature vector for a symbol.  
13.2 (Phase 1) POST /decide triggers LLM decision for one or more symbols.  
13.3 POST /alert/ack logs user acknowledgment of an alert.  
13.4 (Phase 1) GET /performance returns aggregated performance metrics.  
13.5 (Phase 1) GET /positions and POST /paper/order for position tracking.

## 14. Testing & Validation
14.1 (Phase 1) Unit test indicator math against reference library (e.g., TA-Lib).  
14.2 (Phase 1) Load test with up to 100 symbols at 1s cadence meeting latency targets.  
14.3 Shadow mode for 5 sessions before alerts go live.  
14.4 Minimum 2 weeks paper trading with pass criteria (positive PnL, Sharpe > 1, drawdown < threshold).

## 15. Security & Ops
15.1 (Phase 1) Store all API keys in secrets vault.  
15.2 Restrict network egress to LLM endpoints only.  
15.3 No PII in logs.  
15.4 Blue/green deployments with automatic rollback on error spikes.  
15.5 Retain logs for 30 days (configurable).

## 16. End‑to‑End Data Flow
16.1 (Phase 1) Market Tick → Ingestion  
 16.1.1 Exchange tick arrives via WebSocket.  
 16.1.2 Normalize tick data.  
 16.1.3 Publish to message bus.

16.2 (Phase 1) Streaming Features  
 16.2.1 Consume tick data.  
 16.2.2 Update rolling indicators.  
 16.2.3 Emit feature vector to store.  
 16.2.4 Latency ≤500ms.

16.3 (Phase 1) Position State Join  
16.4 (Phase 1) Risk Context  
16.5 (Phase 1) Prompt Construction  
16.6 (Phase 1) LLM Decision  
16.7 Strategy/Risk Gate  
16.8 Alerting & UX  
16.9 (Phase 1) Paper Execution & Fills  
16.10 (Phase 1) Performance Logging

## 17. Timing & SLOs
17.1 Tick → Features: ≤0.5s P95  
17.2 Features → LLM Output: ≤1.0s P95  
17.3 LLM Output → UI Alert: ≤0.5s P95  
17.4 End‑to‑end: ≤2.5s P95  
17.5 Alert → Paper Fill Ack: ≤0.5s P95  
17.6 Error budget: <1% DLQ

## 18. Event/Topic Contract
18.1 ticks.{symbol}  
18.2 features.{symbol}  
18.3 positions.updates  
18.4 decisions.{symbol}  
18.5 alerts.{symbol}  
18.6 orders.paper  
18.7 execs.paper  
18.8 audit.traces

## 19. Failure Paths & Safeties
19.1 Invalid JSON → Reprompt → DLQ  
19.2 Latency breach → HOLD  
19.3 Feed gaps → block entries  
19.4 Flip-flop throttle  
19.5 Circuit breaker  
19.6 Schema drift rejection

## 20. Minimal ASCII Diagram
```text
[Exchanges]
     │ ticks
     ▼
[Ingestion WS]──▶[Bus: ticks.*]──▶[Stream Features]──▶[Bus: features.*]──┐
                                                                        ├─▶[Decision Svc]─▶[LLM]─▶[Validate]─▶[Bus: decisions.*]
[Positions Svc]──────────────────────────────────────────────────────────┘            │
                                                                                      └─DLQ
[Risk/Compliance]────────────────────────────────────────────────────────────────────────▲
                                                                                          │ gates
[UI/API]◀──[Alerts Svc]◀──[Strategy/Risk Engine]◀──[Bus: decisions.*]
   │ confirm                                                                           
   └──▶[Orders (paper)]──▶[Exec Sim]──▶[Positions Svc]──▶[Perf/Analytics/Dashboards]
```

## 21. Data Model Snapshots
21.1 Feature Vector  
21.2 LLM Output

## 22. Test Hooks
22.1 Deterministic replay  
22.2 Golden indicators  
22.3 Latency probes  
22.4 A/B switch

## 23. Deployment Notes
23.1 Blue/green deployments  
23.2 Secrets vault  
23.3 30-day log retention
