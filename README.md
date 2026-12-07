<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="TradeTell IMC Prosperity workbench banner" src="assets/banner-dark.svg" width="100%">
  </picture>
</p>

[![CI](https://github.com/Builder106/imc-prosperity/actions/workflows/ci.yml/badge.svg)](https://github.com/Builder106/imc-prosperity/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.11.5%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](#license)
[![Live demo](https://img.shields.io/badge/demo-live-success.svg)](https://tradetell.streamlit.app)
[![Built with Streamlit](https://img.shields.io/badge/built%20with-Streamlit-FF4B4B.svg)](https://streamlit.io)

TradeTell is a study tool for the IMC Prosperity 4 market. It lets you read four recorded days tick by tick, replay a built-in Trader through any day, and ask the competition wiki with the source passages beside each answer.

## What TradeTell does

The market view draws the recorded Prosperity 4 data for Intara as one continuous section. Both goods opened at 10,000 XIRECs. Ash-Coated Osmium stayed there, while Intarian Pepper Root rose by about 1,000 per day to 14,000.

Use the probe to inspect the order book at any tick. The Trader view replays a built-in Round 1 or Round 2 Trader through a full day and puts fills and P&L on the same timeline. Field notes search the competition wiki, market data, and code examples, then show the passages used for each answer.

The ground and Trader layers work without an API key. The assistant needs a Groq API key and builds its search index when you first ask a question.

Live app: [tradetell.streamlit.app](https://tradetell.streamlit.app)

## How the app is built

The market section is a Streamlit v2 component made from HTML, CSS, and JavaScript mounted in the page DOM. It draws four full days, or 40,000 ticks per good, on a canvas. The browser fetches the gzipped day files from Streamlit's static folder and decompresses them locally. Python replays the Traders from those same files.

Field notes search three local corpora:

- the rules wiki
- historical trading data
- code examples

The answer includes the retrieved material and the recorded replay results. The tool can also draft Trader classes for review and testing.

## Main views

- `Ground` shows the four recorded days as one price section. Zooming into a day gives each good its own scale and exposes three book levels, the spread, and public trades at any tick.
- `Your Trader` replays a built-in Trader through a full day. Choose one of three public-trade matching rules, then inspect fills, position, P&L, drawdown, and rejected orders on the same ticks.
- `Field notes` keeps chat history, retrieved passages, and example questions together.
- `Compare Traders` replays both built-in Traders on the same record and reports held-out P&L, drawdown, and rank.
- `Index` lists every day and layer, with each day's open, close, and range.
- The default language model for questions is `llama-3.3-70b-versatile`.
- A separate command summarizes competition trading logs.

## How it works

Everything except the call to Groq runs inside the Streamlit process.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/rag-flow-dark.png">
  <img src="assets/diagrams/rag-flow.png" alt="Inside the Streamlit process, the app asks GroqRagChain, which queries a combined retriever that searches local vector stores for the wiki, trading data, and code. The chain sends one prompt to the Groq API outside the process and returns the answer to the app." width="720">
</picture>

Streamlit passes the question to GroqRagChain. Its combined retriever searches the local wiki, trading, and code stores, fuses the rankings, trims the result to fit Groq's token limit, and sends one prompt. Streamlit then shows the answer with its source documents. [Editable HTML source](assets/diagrams/rag-flow.html).

The vector stores are built in memory when the first question is asked. Streamlit
caches the assembled retriever, but the first question still processes and embeds
the corpus.

## Project structure

| Path | Purpose |
| --- | --- |
| `app.py` | Streamlit entry point. Reads the layer and probe from the URL and mounts the section. |
| `src/ui/` | Section component (`ground/`), its Python wrapper, and data and URL helpers. |
| `static/intara/` | Four gzipped recorded days used by the browser and replay code. |
| `src/rag/` | Document processing, vector stores, retrieval, and the Groq-backed chain. |
| `src/algorithms/` | Round-by-round trading algorithms. |
| `src/utils/` | Notion scraper and trading-log tools. |
| `data/` | `prosperity_wiki/` Markdown and `trading_data/`. |
| `tests/` | Offline pytest suite with network calls mocked. |

## Getting started

### Prerequisites

- Python 3.11.5+
- Installed dependencies (`uv sync --group dev`)
- A Groq API key for Ask TradeTell ([console.groq.com/keys](https://console.groq.com/keys))

### Installation

```bash
git clone https://github.com/Builder106/imc-prosperity.git
cd imc-prosperity
uv sync --group dev
```

To use Ask TradeTell, create a `.env` in the project root with your Groq API key:

```bash
GROQ_API_KEY=your_groq_api_key_here
```

Optional overrides (defaults shown):

```bash
LLM_MODEL=llama-3.3-70b-versatile
LLM_TEMPERATURE=0.2
GROQ_TIMEOUT_SECONDS=180
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
```

When deploying on Streamlit Community Cloud, add the same keys under
**Manage app → Settings → Secrets** instead of a `.env` file.

### Running

```bash
streamlit run app.py
```

## Usage

1. On `Ground`, drag the probe or use the arrow keys. Shift moves ten ticks, and Page Up or Page Down moves one hundred. Pick a day under the section to zoom in. The URL keeps the day and tick, so a link opens the same place.
2. In `Your Trader`, choose a Trader, a day, and a matching rule. The replay runs again after each change. Read the fill rules under the results before interpreting its P&L.
3. In `Field notes`, ask about rules or strategies. Each answer keeps its retrieved passages beside the replay evidence from the four tracked days.
4. In `Compare Traders`, choose a public-trade matching rule and compare both built-in Traders on the same record.

### Working with trading logs

```bash
python src/utils/summarize_trading_logs.py
```

Follow the prompts to input a log file path and receive a detailed summary.

### Evaluating strategies

Replay a built-in strategy on a local historical archive:

```bash
uv run python -m src.evaluation.strategy_replay --round 1 --match-trades worse
```

Use `--round 2` or pass `--day -1` to select one day. The report includes
daily P&L, drawdown, fills, inventory, and rejected orders. Queue priority,
conversions, and Round 2 market-access bidding are not modeled. See the
[evaluation plan](docs/specs/rag-eval-and-decoupling-plan.md) for the fill rules.
Rows with no quotes carry forward the last valid mid price for inventory
valuation. The Streamlit app replays the full days in `static/intara/`; the CLI
reads the local competition archive when it is available.

Compare candidate strategies on held-out days and rounds:

```bash
uv run python -m src.evaluation.strategy_comparison --format table
```

By default, this compares the built-in Round 1 and Round 2 traders across
rounds 1 and 2, evaluating performance on training vs. held-out days (days 0
and 1) and held-out rounds (round 2). You can specify custom candidate files
with `--strategies round_1 path/to/trader.py`, set custom `--rounds 1 2`,
or configure `--held-out-days` and `--held-out-rounds`. Use `--format json`
for programmatic analysis.

Measure retrieval against the app's local corpus and embedding model:

```bash
uv run python -m src.rag.retrieval_evaluation --k 5
```

This reports source recall at k and mean reciprocal rank without calling the
Groq API. The first run may download the configured Hugging Face model.
Add `--compare-corpora` to score the wiki, trading, and code stores separately
from the combined retriever.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, test commands, and project
guardrails. Run the suite with:

```bash
pytest
```

The deterministic unit coverage gate is:

```bash
uv run pytest --cov-report=term-missing
```

## Acknowledgments

- IMC Prosperity for the trading competition
- LangChain for the RAG framework
- Groq for fast LLM inference
- Streamlit for the web interface

## License

Released under the [MIT License](LICENSE).
