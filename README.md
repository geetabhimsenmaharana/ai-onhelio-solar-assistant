# ☀️ onHelio

**A RAG assistant that explains solar equipment alerts, troubleshooting and warranties in plain English, grounded in official manufacturer documents and cited to the page.**

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://onhelio.streamlit.app/)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Claude API](https://img.shields.io/badge/LLM-Claude%20API-D97757)
![ChromaDB](https://img.shields.io/badge/Vector%20DB-ChromaDB-FF6F00)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![RAGAS](https://img.shields.io/badge/Eval-RAGAS-6E40C9)

**Live demo:** [onhelio.streamlit.app](https://onhelio.streamlit.app/)

---

## The problem

Solar monitoring platforms raise alerts like *"Module voltage mismatch"* or *"DC isolation disruption"*. What each alert means, how serious it is, what to check and whether the warranty covers the repair are spread across long manufacturer PDFs: warranty terms, application notes, troubleshooting guides. Asset managers, technicians and homeowners rarely have time to dig through them, so alerts get ignored or escalated without context.

## What onHelio does

| Capability | How |
|---|---|
| **Answers in plain English** | Claude answers only from retrieved manufacturer pages |
| **Cites every fact** | Each fact is tagged with its file name and page |
| **Adapts to the reader** | Four roles change *how* the answer is explained, never *which facts* it contains |
| **Rates urgency and certainty** | Every answer carries a severity badge (🟢 Monitor · 🟡 Schedule a visit · 🔴 Act now) and a confidence level |
| **Refuses to guess** | When the documents don't cover a question, it says so |
| **Handles follow-ups** | Short conversation memory, so "and the inverter?" makes sense |
| **Is measured** | RAGAS evaluation of faithfulness and retrieval quality on a hand-verified test set |

Coverage today: **SolarEdge** inverters, power optimizers and warranties (9 public manufacturer documents).

---

## Architecture

```mermaid
flowchart LR
    A[Manufacturer PDFs<br/>+ config.xlsx] --> B[1. Extract<br/>pypdf, page by page]
    B --> C[2. Chunk<br/>1,000 chars · 150 overlap]
    C --> D[(3. ChromaDB<br/>embeddings + metadata)]
    Q[User question<br/>+ role + chat history] --> E[4. Hybrid search<br/>semantic + keyword]
    D --> E
    E --> F[5. Claude<br/>grounded, role-aware answer]
    F --> G[6. Parse header<br/>severity · confidence]
    G --> H[Streamlit chat<br/>badge · answer · sources]
```

| Step | File | What happens |
|---|---|---|
| 1 | `app/extract_text.py` | Reads every PDF listed in `config.xlsx` page by page (pypdf); Markdown files are split by `##` heading so each section is citable |
| 2–3 | `app/build_index.py` | Splits pages into 1,000-character chunks with 150-character overlap and upserts them into a persistent ChromaDB collection with manufacturer, file and page metadata |
| 4 | `app/ask.py` → `search()` | Hybrid retrieval: semantic search (top 4) merged with a keyword/phrase scorer (top 4), deduplicated, keyword hits first |
| 5 | `app/ask.py` → `ask()` | Builds a role-specific system prompt plus cited excerpts and the last 3 conversation turns, then calls Claude |
| 6 | `app/ask.py` → `split_header()` | Parses the required `SEVERITY:` / `CONFIDENCE:` header and validates it against allowed values |
| UI | `app/streamlit_app.py` | Chat screen with role picker, badges, a "Pages searched" panel and per-session cost limits |
| Eval | `app/evaluate.py` | Runs the test set through onHelio and scores it with RAGAS, using Claude as the judge |

### Design decisions

- **Hybrid retrieval.** Alert names and error codes are exact strings that semantic search alone can miss. A keyword scorer rewards matching words and gives a growing bonus for exact 2–5 word phrases (for example "voltage mismatch"), then results are merged with semantic hits.
- **Index-file throttling.** Summary files such as the alert index repeat alert names many times, so they are limited to one keyword slot. That leaves room for the real manufacturer pages that explain causes and fixes.
- **Follow-up aware search.** The previous question is added to the search query, so follow-ups retrieve the right pages.
- **Role changes style, not facts.** The system prompt fixes the facts to the excerpts, and the role guide only changes vocabulary, detail and order.
- **Structured output without a framework.** A two-line header (`SEVERITY`, `CONFIDENCE`) is parsed and validated in Python. Low confidence forces severity to `none`, so the app never rates urgency without evidence.
- **Config in a spreadsheet.** Manufacturers, document folders and official links live in `config.xlsx`, so non-developers can add documents without touching code.
- **Robust to model behavior.** Only text blocks are read (thinking blocks are skipped), and `max_tokens` cut-offs are detected and reported to the user.

### Guardrails

- Answers only from retrieved excerpts, and says so when they don't cover the question
- Any electrical work is flagged for a qualified technician
- Homeowner and Solar Explorer roles never suggest opening equipment
- Public-app cost protection: 20 questions per session (`MAX_QUESTIONS_PER_SESSION`) and 500 characters per question
- API key kept in `.env` locally and in Streamlit Secrets in production, never in the repo

---

## Evaluation

`app/evaluate.py` scores onHelio with **[RAGAS](https://docs.ragas.io/)** on a hand-verified test set (`data/eval/test_questions.csv`) covering warranty terms, claims, warranty extensions, alert lookups and guardrail questions that the documents deliberately don't answer.

| Metric | What it checks |
|---|---|
| **Faithfulness** | Does the answer stick to the retrieved documents? |
| **Context recall** | Did search find the pages that contain the correct answer? |
| **Context precision** | Were the retrieved pages actually relevant? |

Guardrail questions are excluded from the retrieval metrics, since they have no correct source by design. Per-question scores are saved to `data/eval/results.csv`.

```bash
python app/evaluate.py      # costs a few cents
```

---

## Tech stack

| Layer | Tools |
|---|---|
| Language | Python 3.12 |
| PDF extraction | pypdf |
| Vector store | ChromaDB (persistent, default embedding function) |
| Retrieval | Hybrid: semantic + custom keyword/phrase scoring |
| LLM | Claude API (Anthropic), model configurable via `CLAUDE_MODEL` |
| UI & hosting | Streamlit, Streamlit Community Cloud |
| Evaluation | RAGAS 0.2, LangChain (Claude as judge) |
| Config | `config.xlsx` (pandas, openpyxl), python-dotenv |

---

## Project structure

```
onhelio/
├── app/
│   ├── streamlit_app.py      # Chat UI: roles, badges, sources, session limits
│   ├── ask.py                # Hybrid search + prompt + Claude call (also a CLI)
│   ├── extract_text.py       # PDF / Markdown → page-level JSON
│   ├── build_index.py        # Chunking + ChromaDB upsert
│   ├── evaluate.py           # RAGAS evaluation
│   └── check_setup.py        # Validates config.xlsx and lists documents found
├── data/
│   ├── manufacturer/         # One folder of public PDFs per manufacturer
│   └── eval/                 # Test questions and RAGAS results
├── config.xlsx               # Manufacturers, folders and official links
├── requirements.txt
├── .env.example
└── .gitignore                # Keeps .env, db/ and generated files out of Git
```

---

## Getting started

**Prerequisites:** Python 3.12 and an [Anthropic API key](https://console.anthropic.com).

```bash
git clone https://github.com/geetabhimsenmaharana/onhelio.git
cd onhelio

python3.12 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env               # add your ANTHROPIC_API_KEY
streamlit run app/streamlit_app.py # opens http://localhost:8501
```

On first start the app extracts the PDFs and builds the search index automatically (about a minute).

**From the Terminal:**

```bash
python app/ask.py "How long is the SolarEdge optimizer warranty?"
```

**Optional settings** in `.env`:

| Variable | Default | Purpose |
|---|---|---|
| `CLAUDE_MODEL` | `claude-sonnet-5-5` | Model used for answers and evaluation |
| `MAX_QUESTIONS_PER_SESSION` | `20` | Cost limit per visitor |

> ChromaDB doesn't yet install correctly on Python 3.14, so use Python 3.12.

### Add documents or a manufacturer

1. Put the PDFs in `data/manufacturer/<name>/`.
2. Add a row to the `config` tab of `config.xlsx` (for example `Enphase` → `data/manufacturer/enphase`).
3. Rebuild:
   ```bash
   python app/check_setup.py
   python app/extract_text.py
   python app/build_index.py
   ```

### Deploy

1. Go to [share.streamlit.io](https://share.streamlit.io) → **New app**, then select this repo and `app/streamlit_app.py`.
2. Under **Advanced settings**, choose Python 3.12 and add `ANTHROPIC_API_KEY = "..."` to **Secrets**.
3. Deploy. The index builds on first load.

---

## Roadmap

- [ ] More manufacturers: Enphase, SMA, Tesla
- [ ] Alert history ("this alert has happened 3 times this year")
- [ ] Warranty coverage check ("who pays for this repair?")
- [ ] Larger evaluation set and score tracking over time
- [ ] Re-ranking and section-aware chunking

---

## Disclaimer

onHelio is an information tool, **not a replacement for a qualified solar technician**. Any electrical work must be done by a qualified professional. The documents in `data/manufacturer/` are public materials from the manufacturers' official websites, belong to their respective owners, and are included for reference only.

## Author

**Geeta Bhimsen Maharana**, Automation & AI Engineer  
[LinkedIn](https://www.linkedin.com/in/geetabhimsenmaharana/) · [GitHub](https://github.com/geetabhimsenmaharana)
