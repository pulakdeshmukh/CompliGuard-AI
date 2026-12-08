# 🔍 AML Intelligence System

> A fully local, open-source Anti-Money Laundering detection system powered by LLMs, RAG, and real regulatory documents.

Built by **Team Phir Hera Pheri**

---

## What This Does

Ingests financial transactions, analyzes them using a local LLM (llama3.2), cross-references real regulatory documents (RBI, FATF, PMLA), and generates a visual compliance dashboard with full audit trails.

Every flagged transaction gets:
- A risk score (1–10) with reasoning
- Exact regulation quotes from RBI / FATF / PMLA
- India vs Global compliance gap analysis
- Automatic SAR (Suspicious Activity Report) PDF generation

---

## Features

| Feature | Description |
|---|---|
| 🧠 LLM Analysis | llama3.2 via Ollama — runs 100% locally |
| 📚 RAG Regulations | ChromaDB + nomic-embed-text embeddings |
| 🌍 World Map | Interactive choropleth with transaction arcs |
| 🤖 Agent Mode | 4 specialized investigation tools per transaction |
| 🧬 Synthetic Identity Detector | HuggingFace embeddings + cosine similarity clustering |
| 📄 SAR Generator | Auto-generates official PDF reports |
| 🗂️ Panama Papers Backtest | Accuracy test against real ICIJ confirmed shell companies |

---

## Tech Stack

```
Python          → core language
Ollama          → runs LLM locally (llama3.2)
LangChain       → connects LLM to tools and RAG
ChromaDB        → vector database for regulations
HuggingFace     → embeddings (nomic-embed-text)
Streamlit       → dashboard UI
Pandas          → data processing
NetworkX        → transaction graph
Pyvis           → graph visualization
Plotly          → charts
Faker           → fake transaction generation
```

---

## Project Structure

```
aml-detector/
├── data_generator.py               → generates fake transactions
├── analyzer.py                     → Tier 1 filter + RAG + LLM analysis
├── parser.py                       → extracts structured fields from LLM output
├── rag.py                          → ChromaDB regulation database builder
├── graph.py                        → transaction network visualization
├── worldmap.py                     → interactive world map
├── dashboard.py                    → main Streamlit UI
├── sar_generator.py                → auto SAR PDF generator
├── agent.py                        → agentic investigation system (4 tools)
├── synthetic_identity_detector.py  → embedding-based fake profile detection
├── panama_downloader.py            → ICIJ Panama Papers data loader
├── panama_backtest.py              → accuracy measurement against real dirty entities
├── rbi_aml.pdf                     → RBI KYC Master Direction
├── fatf_recommendations.pdf        → FATF 40 Recommendations
└── pmla.pdf                        → Prevention of Money Laundering Act 2002
```

---

## How It Works

### Analysis Pipeline

```
transactions.csv
      ↓
Tier 1 Heuristic Filter
(amount, country, business type)
      ↓
RAG — ChromaDB similarity search
(fetches relevant RBI + FATF + PMLA chunks)
      ↓
llama3.2 LLM Analysis
(risk score, typology, compliance check)
      ↓
parser.py → parsed_results.csv
      ↓
Streamlit Dashboard
```

### Agent Mode Pipeline

```
Each transaction →
  Tool 1: Jurisdiction Risk Check (FATF grey/black list)
  Tool 2: Typology Identifier (structuring, crypto, shell company...)
  Tool 3: Regulation Searcher (ChromaDB RAG)
  Tool 4: Compliance Gap Checker (India vs Global)
      ↓
LLM Synthesis of all 4 tool outputs
      ↓
Final verdict
```

### Synthetic Identity Detector

```
All entity names → nomic-embed-text embeddings
      ↓
Pairwise cosine similarity (threshold: 0.82)
      ↓
Union-Find clustering
      ↓
Risk scoring (cluster size + similarity score)
      ↓
synthetic_identities.csv
```

---

## Setup

### Prerequisites

- Python 3.10+
- [Ollama](https://ollama.ai) installed and running
- llama3.2 and nomic-embed-text models pulled

```powershell
ollama pull llama3.2
ollama pull nomic-embed-text
```

### Installation

```powershell
# Clone the repo
git clone https://github.com/VoidWalker9000/aml-detector
cd aml-detector

# Create virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Build the Regulation Database

```powershell
# Run once — builds ChromaDB from the 3 regulation PDFs
python rag.py
```

### Generate Sample Data

```powershell
python data_generator.py
```

### Run Analysis

```powershell
python analyzer.py
python parser.py
```

### Launch Dashboard

```powershell
streamlit run dashboard.py
```

---

## Panama Papers Backtest

Tests system accuracy against real ICIJ confirmed shell companies.

```powershell
# Download ICIJ data (paste in browser):
# https://offshoreleaks-data.icij.org/offshoreleaks/csv/full-oldb.LATEST.zip
# Unzip into aml-detector/ folder, then:

python panama_downloader.py   # filters India-connected entities
python panama_backtest.py     # runs overnight, measures recall
```

---

## Regulations Used

| Document | Source |
|---|---|
| RBI KYC Master Direction (Aug 2025) | Reserve Bank of India |
| FATF 40 Recommendations | Financial Action Task Force |
| Prevention of Money Laundering Act 2002 | Government of India |

---

## Key Design Decisions

- **No hardcoding** — everything dynamic
- **100% local** — Ollama + ChromaDB = GDPR compliant by design
- **LLM quotes exact regulation text** — no paraphrasing
- **India vs Global compliance gap** — catches regulatory arbitrage
- **Risk scoring rubric** — prevents LLM clustering everything at 6-7
- **Chunk size 200, overlap 40** — precise regulation retrieval

---

## Roadmap

- [x] Transaction analysis with RAG
- [x] World map with transaction arcs
- [x] Agent mode with 4 specialized tools
- [x] SAR PDF auto-generator
- [x] Synthetic identity detector
- [x] Panama Papers backtest
- [ ] Real-time streaming pipeline
- [ ] CrewAI multi-agent system
- [ ] FATF jurisdiction overlay
- [ ] Cloud deployment with hosted LLM

---

## License

MIT License — free to use, modify, and distribute.

---

*Built with llama3.2 + LangChain + ChromaDB + Streamlit — Team Phir Hera Pheri*
