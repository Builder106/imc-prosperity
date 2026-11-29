# IMC Prosperity roadmap

TradeTell helps competitors study the rules, inspect historical data, and build
trading strategies. The next release adds a repeatable way to measure both
retrieval quality and strategy outcomes.

## v1.1: Strategy evaluation loop

- [x] Replay the built-in Round 1 and Round 2 strategies against the bundled
  historical order books and public trades.
- [x] Report P&L, drawdown, fills, traded volume, and order-limit rejections for
  each day.
- [x] Measure source recall at k and mean reciprocal rank using the same local
  retriever and corpus as the app.
- [x] Keep the replay assumptions visible. The historical data does not include
  queue priority, conversions, or Round 2 market-access bidding. The retrieval
  benchmark does not call the LLM.

## v1.2: Strategy comparison

- [x] Compare candidate strategies on held-out days and rounds.
- [x] Show the retrieved sources and replay results beside each strategy answer.
- [x] Add a Streamlit comparison view using the same evaluator as the command-line report.

## Out of Scope

- Real-money exchange execution
- Unseeded or non-repeatable simulation results

---
For the implementation plan, see [`docs/specs/`](docs/specs/).
