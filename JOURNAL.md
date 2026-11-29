# JOURNAL — IMC Prosperity Trading Assistant

> Dated log of decisions, pivots, incidents, and quotes. Add entries as things
> happen — retrospectives need this raw material to land. Reverse-chronological;
> one paragraph max per entry.

## 2026-11-28: Put replay evidence next to strategy answers #decision

Field notes now place their retrieved passages beside a compact replay comparison, and a separate Compare Traders view runs both built-in Traders on the same four tracked days. The view passes those real files through the existing strategy comparison evaluator rather than maintaining a second scoring path. It labels the held-out split and the simulator's limits so readers can use the results as evidence without mistaking them for a competition forecast. This completes the v1.2 strategy comparison work.

## 2026-11-07: Compare candidate strategies on held-out days and rounds #decision

Added a deterministic strategy comparison module (`src.evaluation.strategy_comparison`) that evaluates multiple candidate strategies across bundled historical rounds and partitions market data into in-sample and out-of-sample (held-out) days and rounds. Candidates can be built-in round strategies or external strategy scripts. The evaluation reports aggregate P&L, maximum drawdown, return-to-drawdown ratios, fills, volume, order-limit rejections, and an overfit gap metric comparing mean daily P&L between in-sample and held-out segments to identify generalization failures before deployment. Both JSON and ASCII table outputs are supported from the command line, with seamless delegation via `--compare` on `src.evaluation.strategy_replay`.

## 2026-10-25: Lead the hero with what TradeTell is for #decision

The hero opened on the market's shape and only a small "market workbench" label hinted at the purpose, so first-time visitors could not tell what the page was for. The ground headline now names the three tools ("Read the market. Replay a Trader. Ask the wiki."). A lede says TradeTell is a study tool for IMC Prosperity 4 and what each tool does, and three Prosperity-style action pills lead to them. The market fact became the chart card's title, so the data still explains itself where you look at it. Zooming into a day updates that card and leaves the hero alone. The ground page title changed to "TradeTell | Study IMC Prosperity 4", and the README's "What is TradeTell?" section now opens with the same sentence.

## 2026-10-25: Match Prosperity's design system, not only its palette #decision

The first restyle borrowed Prosperity's colors and fonts but missed how its pieces are built. A closer read of prosperity.imc.com found a pure black ground with stars only behind the hero, a 1184 px content column, transparent cards with 15 px corners, and glass controls edged by a masked 1 px gradient ring. Its line graph has a gradient stroke, a cyan glow, a navy area fill and haloed nodes, and the footer is a navy band. TradeTell now uses all of these. The Trader's P&L is drawn as that line graph, the goods glow in their own colors, the suggested questions became FAQ rows, and a glass icon button opens the index. The starfield is a seeded SVG in `static/`. Its background sits on Streamlit's block container, because the app scrolls inside `.stApp` and a background there stayed fixed to the viewport. Cards keep a black underlay so stars never sit under data. Streamlit hides `<footer>` elements, so the footer is a div with the contentinfo role.

## 2026-10-25: Restyle the section after the Prosperity 4 site #decision

The section concept and its layers stay the same, but the look now follows prosperity.imc.com. The basalt ground and Archivo type are gone. The app now uses a deep-space navy ground with a starfield, a gold glare along the top edge, Oswald uppercase headlines whose second line takes Prosperity's blue gradient, pill buttons in translucent IMC blue, and hairline panels with rounded corners. This reverses the 2026-10-24 call against borrowing the game's look. TradeTell keeps its own name and mark and does not use IMC's logo or wordmark. Pepper root moved to Intara orange and osmium to an icy cyan so neither data color collides with the brand blue. Figtree stands in for Mark Pro, which is proprietary. The fonts load from Google Fonts through the Streamlit theme instead of `static/fonts/`, so the unused Archivo file was removed. The plot now sits inside a panel, so its inner margin dropped from 40 px to 28 px in both the CSS and `frame()`.

## 2026-10-24: Redesign the app as one section of the Intara record #decision

The workbench is now one object: a cut face of the four recorded Prosperity 4 days, built as a Streamlit v2 component that mounts HTML, CSS and canvas JavaScript in the page DOM. The concept came from the data: both goods opened at 10,000 XIRECs on day −2; osmium never left, and pepper root climbed almost exactly 1,000 a day. The legend under the section replaced the sidebar, and its layers are the views: ground (the order book at a probe), Your Trader (a full-day replay drawn on the same ticks) and field notes (sourced answers). The old desk mixed a Prosperity 3 fixture with Prosperity 4 samples, so it was dropped. Full days ship gzipped in `static/intara/`; the browser decompresses them and Python replays from the same files, which made the 800-tick samples redundant. Full-day replays take about 0.6 s, so the Trader layer reruns on every setting change. GSAP is inlined into the component because its UMD wrapper cannot assign `window.window` in strict module scope; it runs against a scratch object instead. Streamlit still paints a white page before its frontend boots and has no custom 404 hook.

## 2026-10-19: Redraw the RAG figure around the process boundary #decision

The figure now makes one point: everything except the Groq call runs inside the Streamlit process. The old version had overlapping labels and an empty top third.

## 2026-10-15: Turned TradeTell into a market workbench #decision

The Streamlit page now opens on a recorded Round 2 market desk, with product and time controls, a price trace scaled to the data, order-book snapshots, and public trades. A Replay lab runs the existing simulator on small tracked Round 1 and Round 2 day-0 samples; Ask TradeTell retains sourced chat and builds its in-memory index only when used. The separate market fixture and replay samples are labeled so their results are not conflated. Headless Chrome review exposed an obscuring mobile sidebar, clipped product labels, and an inflated drawdown: the app now starts with responsive sidebar behavior, uses a product table, and carries forward the last valid mid price when an archive row has no quotes.

## 2026-10-13: Replaced README Mermaid diagrams #decision

The README now uses a six-component request/return figure with a PNG embed and editable HTML source. The vector stores stay separate from Groq in the drawing, so the retrieval step remains visible; a short paragraph carries the full question-to-answer path for readers who cannot use the image.

## 2026-10-11: Rank retrieval by relevance across corpora #decision

The first retrieval benchmark scored 0.0 recall@5. Weighted rank fusion gave the trading and code corpora enough weight that no wiki page could reach the top five, while wiki-only retrieval found 7 of 10 labeled sources. The three stores share one embedding model, so the combined retriever now merges their vectors and ranks by cosine similarity. Recall@5 rose to 0.7 and MRR to 0.4367, the same as wiki-only retrieval. The three remaining misses are wiki-ranking problems for the next change. Parsing, fill, and position-limit tests now run without downloading a model, so the suite can gate CI.

## 2026-10-11: Measure retrieval and strategy results before splitting the app #decision

Added a deterministic replay for the bundled Round 1 and Round 2 data and a source-recall benchmark that uses the app's local retriever. The replay reports its fill assumptions because the CSVs do not include queue priority. The live embedding benchmark stays out of CI because it may need a model download; a future CI gate needs focused tests for parsing, fills, and position limits. Persistent indexing and the API/frontend split remain deferred until startup or deployment measurements call for them.

## 2026-09-08: Removed vulnerable ChromaDB dependency #security

GitHub reported four open ChromaDB advisories with no patched release. Removed `chromadb`, `langchain-chroma`, and the SQLite compatibility shim, and replaced the three local stores with an in-process cosine-similarity store. CI now runs `pip-audit` without Chroma-specific ignores; persistent indexing remains a future, separately reviewed decision.

## 2026-09-08: Deterministic Streamlit smoke boundary #decision

The blocking smoke path sets `TRADETELL_TEST_MODE=1` and uses an in-process fake RAG chain, so CI exercises the rendered question-and-source flow without Groq, Hugging Face, Chroma, or shared deployment services. The full demo remains separate and non-blocking; the smoke test is intentionally small and deterministic.

## 2026-08-29: ChromaDB advisory review #security

The app uses ChromaDB 1.5.9 through LangChain for three local persistent stores. GitHub reports four unpatched advisories. The app does not start a Chroma HTTP server or enable Hugging Face remote code execution, so CI records a temporary, exact-ID exception while Chroma remains in use. Revisit the exception when an upstream fix is available.

## 2026-08-14: Accessible plain-English documentation update #decision

Updated the README headline, summary tagline, and introduction to explain the trading assistant as an automated strategy coach for trading competitions. Replaced specialized jargon with intuitive concepts and removed all em dashes from the introductory prose.

## 2026-08-07 — Disk-persisted vector storage & RAG evaluation harness #milestone

Configured Chroma vector stores in `src/rag/build_rag_system.py`to persist index artifacts to`data/vectordb_persisted/`, eliminating cold-start re-embedding overhead. Created `docs/RAG-EVAL-AND-DECOUPLING-PLAN.md`detailing the roadmap for decoupling Streamlit to a FastAPI backend + React frontend, and added a automated RAG evaluation test suite in`tests/test_rag_eval.py`.

## 2026-06-13 — Demo suite was non-executable; wrote the missing step library #incident

A test audit found `e2e/demo/steps/`completely empty while`playwright.demo.config.ts`pointed`steps`at it — so every Gherkin step in the TradeTell tour was undefined and the demo suite couldn't run at all. The`01-tradetell-tour.feature`scenario was also truncated, ending on a dangling`When I open the retrieved sources`with no`Then`. Wrote `tradetell.steps.ts`reusing the selectors the two`probe*.mjs` scripts had already validated against the live app (`.app-title`, `[data-testid="stChatInput"] textarea`, `[data-testid="stChatMessage"]`, the "Retrieving context…" spinner text, and the `📚 N source document(s)`expander), plus a`dwell()`helper for demo pacing and 360s timeouts to absorb the RAG warm-up. Closed the feature with`Then I see the retrieved source documents`. `bddgen`+`playwright test --list`now resolve all steps and discover all 3 scenarios;`tsc --noEmit` is clean.

## 2026-06-10 — Repo brought up to the standard baseline #milestone

Added the missing project scaffolding in one pass: MIT `LICENSE`, `CONTRIBUTING`,
this journal, a custom SVG banner/logo, a `ci.yml` test gate + Dependabot, repo
metadata (description / homepage / topics), and a README overhaul with badges and
a Mermaid architecture diagram. The repo had shipped a full competition and a live
deploy with essentially a stock README; this closes that gap.

## 2026-06-10 — The Streamlit Cloud deploy cascade #incident

Reviving the deployed app surfaced a chain of failures, each hiding the next. The
GitHub repo rename (`imc_prosperity`→`IMC_Prosperity`) had severed the Streamlit↔GitHub
link, so Cloud was frozen on an ancient commit. Once reconnected: unpinned `langchain`
pulled 1.x and broke `langchain.retrievers`; Chroma's on-disk SQLite persistence failed
on `/mount`; and `import chromadb` crashed because the resolver pulled a 2022-era
OpenTelemetry whose protobuf-generated code is incompatible with a modern protobuf
runtime. Key lesson: a swallowed exception (the vector-store build `print`-and-continue)
turned a clear error into a cryptic `NoneType` crash three layers away — surfacing the
real error was the unlock.

## 2026-06-10 — Full dependency pin, then reverted #pivot

To stop the version whack-a-mole I pinned the entire `pip freeze` to reproduce local
exactly. It broke Cloud's install — ~150 transitive packages pinned to local (macOS)
versions, several without py3.14 Linux wheels (notably `numpy 1.26.4`). Reverted to
pinning **only** the packages that had resolved to broken versions (langchain 0.2.x,
a recent OpenTelemetry, `protobuf<7`) and let the resolver pick installable wheels for
everything else. Targeted pins beat a blanket freeze when the build and dev platforms
differ.

## 2026-06-10 — Backend pivot: Google GenAI → Claude CLI → Groq #pivot

The RAG backend moved twice. Off Google Generative AI to a local Claude CLI subprocess
(nice locally), then to the Groq HTTP API once it was clear the CLI binary can't exist
on Streamlit Cloud. Groq fits the deploy model: an API key in Streamlit secrets, no
local binary. The chain stays provider-agnostic behind `GroqRagChain.invoke`.

## 2026-06-10 — Housekeeping + UI redesign #milestone

Hardened `.gitignore` (an 826 MB vendored backtester clone, competition zips, data
dumps), migrated the Prosperity wiki from scraped JSON to Markdown, and dropped ~1.1 M
lines of round 3/4 test fixtures from tracking. Replaced the single-input Q&A page with
a proper chat UI (history, per-answer sources, example prompts, dark emerald theme).

## 2025-06-15 — Final placement #milestone

IMC Prosperity 4 wrapped; `final_placement.png` recorded the result.

## 2025-04 — Rounds 1–4 trading algorithms #milestone

Built and iterated the round algorithms: market-making on Rainforest Resin, Kelp, and
Squid Ink (round 1); basket arbitrage across the Picnic Baskets and their constituents —
Croissants, Jams, Djembes (round 2); volcanic rock vouchers (round 3); and magnificent
macarons with observation-driven signals (round 4).

## 2025-04-09 — RAG assistant initialized #decision

Stood up the assistant: a Notion scraper pulls the competition wiki to Markdown, which
is embedded into Chroma alongside trading data and extracted code, queried through an
ensemble retriever and a code-generation prompt, behind a Streamlit UI. The retriever
weights wiki / trading / code stores separately so algorithm requests pull real examples.

## 2026-10-23: Reject Any annotations and warnings in CI #decision

Ruff now checks maintained source, the app, and tests for Any in function boundaries. Pytest treats warnings as errors, and the blanket deprecation-warning ignore is gone. The frozen competition tool checkout remains outside lint scope.

## 2026-11-29: Show Field Notes evidence before the first question #decision

Field Notes now shows the four retrieval corpora before a visitor starts a chat:
the competition wiki, Discord notes, the recorded market, and code examples.
The figure separates retrieved passages from replay results, so a generated
answer and a replay of the recorded market are not presented as the same kind
of evidence.
