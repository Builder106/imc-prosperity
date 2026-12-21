# JOURNAL: IMC Prosperity Trading Assistant

> random notes on decisions, pivots, bugs, and whatever else is worth remembering later.
> newest stuff at the top.

## 2026-12-21: required Python 3.12 for dependency updates #decision

Dependabot could not update NumPy 2.5.5 or SciPy 1.18.1 because the manifest still promised Python 3.11.5 support. Both releases require Python 3.12. Raised the minimum to match `.python-version`, regenerated the lockfile, and updated the setup requirements so dependency updates can resolve across every supported Python version.

## 2026-11-29: showed Field Notes evidence before the first question #decision

Field Notes now lays out all four retrieval corpora (competition wiki, Discord notes, recorded market, and code examples) before you even ask anything, separating retrieved passages from replay results so nobody confuses an LLM answer with an actual market replay.

## 2026-11-28: put replay evidence next to strategy answers #decision

Field Notes puts retrieved passages right next to a compact replay comparison now, and Compare Traders runs both built-in Traders across the same four tracked days through the existing comparison evaluator instead of keeping a second scoring path. labels the held-out split and simulator limits clearly so it reads as evidence, not a competition forecast.

## 2026-11-07: built held-out strategy comparison #decision

added `src.evaluation.strategy_comparison` to test built-in or external strategy scripts across bundled rounds split into in-sample and held-out days/rounds. tracks P&L, max drawdown, return-to-drawdown, fills, volume, order-limit rejections, and the in-sample vs held-out P&L gap so overfitting shows up early (wired into `src.evaluation.strategy_replay --compare`).

## 2026-10-25: led the hero with what TradeTell actually does #decision

first-time visitors couldn't tell what the page was for because the hero opened on the market shape with only a tiny "market workbench" label :/ changed the headline to name the three tools ("Read the market. Replay a Trader. Ask the wiki.") with a quick lede and Prosperity-style action pills, moving the market fact onto the chart card title.

## 2026-10-25: matched Prosperity's design system and restyled the section #decision

restyle v1 borrowed Prosperity's colors and fonts but missed how the UI actually fits together, so i matched prosperity.imc.com properly: pure black ground with a seeded starfield SVG behind the hero (placed on Streamlit's block container since `.stApp` stayed fixed during scroll), 1184px column, transparent 15px-radius cards with black data underlays, gradient-ring glass controls, and the glow/halo line graph for Trader P&L.

reversed the 10-24 call against borrowing the game's look (while keeping TradeTell's own name and mark). moved pepper root to Intara orange and osmium to icy cyan so they don't clash with brand blue, swapped proprietary Mark Pro for Figtree via Google Fonts, and used a `role="contentinfo"` div since Streamlit hides `<footer>`.

## 2026-10-24: redesigned the app as one section of the Intara record #decision

rebuilt the workbench as a single cut face across all four recorded Prosperity 4 days (Streamlit v2 HTML/CSS/canvas component). idea came straight from the data: both goods opened at 10,000 XIRECs on day -2, osmium never moved, and pepper root climbed ~1,000 a day.

ditched the old mixed Prosperity 3/4 desk and sidebar for layered views (order book ground, ~0.6s full-day Trader replay, sourced field notes) backed by gzipped full-day files in `static/intara/`. had to inline GSAP against a scratch object because its UMD wrapper breaks assigning `window.window` in strict module scope.

## 2026-10-15: turned TradeTell into a market workbench #decision

made the app open straight onto a Round 2 market desk with product/time controls, order-book snapshots, public trades, a small Round 1/2 replay lab, and lazy-indexed Ask TradeTell chat. headless Chrome review caught a blocking mobile sidebar, clipped labels, and inflated drawdowns from empty quote rows, fixed by carrying forward the last valid mid price.

## 2026-10-11: ranked retrieval by similarity across corpora #decision

first retrieval benchmark hit 0.0 recall@5 :( weighted rank fusion gave trading/code corpora so much weight that zero wiki pages broke into the top 5, while wiki-only search found 7 of 10 sources. since all three share one embedding model, merging vectors and ranking by cosine similarity jumped recall@5 back to 0.7 (0.4367 MRR).

## 2026-10-11: added replay and retrieval benchmarks before splitting the app #decision

wrote a deterministic replay for bundled Round 1/2 CSVs (noting fill assumptions since CSVs lack queue priority) and a local source-recall benchmark, holding off on persistent indexing and a FastAPI/React split until measurments actually justify them.

## 2026-09-08: ripped out vulnerable ChromaDB #security

GitHub flagged four unpatched ChromaDB advisories, so i removed `chromadb`, `langchain-chroma`, and the SQLite shim and replaced them with an in-process cosine-similarity store. `pip-audit` runs clean without workarounds now.

## 2026-09-08: added deterministic Streamlit smoke boundary #decision

wired `TRADETELL_TEST_MODE=1` to an in-process fake RAG chain so CI can smoke-test the question-and-source UI without hitting Groq, Hugging Face, or live deploys.

## 2026-08-07: added disk-persisted Chroma stores and RAG eval harness #milestone

configured `src/rag/build_rag_system.py` to persist Chroma vectors to `data/vectordb_persisted/` (cutting cold-start re-embedding), wrote up the FastAPI/React decoupling plan, and added `tests/test_rag_eval.py`.

## 2026-06-13: wrote the missing Playwright demo step library #incident

test audit found `e2e/demo/steps/` completely empty while `playwright.demo.config.ts` pointed right at it, plus `01-tradetell-tour.feature` ended mid-scenario with no `Then` step :/ wrote `tradetell.steps.ts` using the selectors from `probe*.mjs` with a `dwell()` helper and 360s timeouts for RAG warmup.

## 2026-06-10: fixed the Streamlit Cloud deploy cascade #incident

reviving the deployed app hit a chain of hidden breakages: renaming the repo (`imc_prosperity` -> `IMC_Prosperity`) had broken the Streamlit Cloud GitHub link, unpinned `langchain` pulled 1.x and broke `langchain.retrievers`, Chroma's SQLite persistence failed on `/mount`, and `import chromadb` crashed on an ancient OpenTelemetry protobuf mismatch.

worse, a swallowed exception (`print`-and-continue) turned that into a cryptic `NoneType` crash three layers away. surfacing the real error unlocked everything.

## 2026-06-10: pinned the whole pip freeze, then walked it back #pivot

tried pinning all of `pip freeze` to match my Mac, which instantly broke Streamlit Cloud (~150 macOS transitive packages lacked Python 3.14 Linux wheels, especially `numpy 1.26.4`) :/ reverted to pinning only the broken bounds (`langchain` 0.2.x, recent OpenTelemetry, `protobuf<7`) and letting the resolver pick wheels for the rest.

## 2026-06-10: backend hops: Google GenAI -> Claude CLI -> Groq #pivot

moved the RAG backend from Google GenAI to a local Claude CLI subprocess (nice locally, impossible on Streamlit Cloud), then over to the Groq HTTP API so it just needs an API key in Streamlit secrets.

## 2026-06-10: repo cleanup, baseline, and chat UI #milestone

cleaned up `.gitignore` (an 826 MB vendored backtester clone, competition zips, and ~1.1M lines of round 3/4 fixtures), migrated the wiki from JSON to Markdown, added baseline files/CI, and rebuilt the old single-input page into a dark-emerald chat UI with history and per-answer sources.

## 2025-06-15: final placement #milestone

IMC Prosperity 4 wrapped, saved `final_placement.png`.

## 2025-04: rounds 1-4 trading algorithms #milestone

built and iterated strategies across all four rounds: market-making on Rainforest Resin, Kelp, and Squid Ink (R1), Picnic Basket arbitrage on Croissants, Jams, and Djembes (R2), volcanic rock vouchers (R3), and magnificent macarons with observation signals (R4).

## 2025-04-09: initialized the RAG assistant #decision

stood up the original assistant: Notion scraper pulling the competition wiki to Markdown, embedded into Chroma alongside trading data and extracted code behind an ensemble retriever and Streamlit UI.
