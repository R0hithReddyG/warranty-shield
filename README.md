# 🛡️ Warranty Shield

Explainable warranty-claim risk triage app with LangGraph integration.

Warranty Shield helps warranty teams triage incoming claims by computing an
explainable risk score for every claim, surfacing red flags, and routing
high-risk claims to human review — with an optional workflow built on LangGraph.

## Features

- **Explainable risk scoring** — every claim gets a 0–100 risk score with a
  full breakdown of contributing factors:
  - Claim amount thresholds
  - Prior claim history (count and total value)
  - Claim category risk (e.g. lost/stolen, accidental damage)
  - Early-claim windows (urgent ≤ 14 days, watch ≤ 30 days after purchase)
  - Red-flag keyword detection in the narrative (lost, stolen, urgent, cash, refund, no receipt, discarded)
  - Missing serial-number penalty
- **Streamlit UI** — submit claims, filter the claim list by risk level, status
  or score, and inspect score breakdowns and the workflow's event log. Claims
  are kept in memory for the current session.
- **LangGraph workflow** (optional) — classify → verify → score →
  narrative analysis → decision. A missing serial number, or a description
  that suggests a higher-risk category than the one chosen, sends an otherwise
  low-risk claim to review. Narrative analysis is a placeholder for a future LLM
  call and does not affect the decision. Falls back to the scoring engine when
  disabled.
- **Configurable business rules** — thresholds are typed, validated Pydantic
  settings that environment variables can override.

## Quick start

Requires Python 3.10+.

```bash
# 1. Create a virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 2. Install the package (editable, with dev tools)
pip install -e ".[dev]"

# 3. Configure environment (optional)
cp .env.example .env

# 4. Run the app
streamlit run app/main.py
```

The UI opens at http://localhost:8501.

## 🌐 Host it publicly (resume-ready)

Free one-click hosting from your GitHub repo — the repo ships with everything
needed (`requirements.txt`, `.streamlit/config.toml`, `Dockerfile`).
See **[DEPLOY.md](DEPLOY.md)** for the full walkthrough:

| Platform | Cost | Effort |
| --- | --- | --- |
| **Streamlit Community Cloud** | Free | ⭐ Easiest — deploy from GitHub in 5 min |
| Render / Railway (Docker) | Free tier | Medium |
| Hugging Face Spaces (Docker) | Free | Medium |

## Running tests

```bash
pytest
```

## Linting & type checking

```bash
ruff check app tests
mypy app
```

## Configuration

Defaults live in `app/config/__init__.py`, grouped into sections:

| Section | Purpose |
| --- | --- |
| `scoring` | Risk thresholds, early-claim windows, red-flag keywords, penalties |
| `ui` | Streamlit page settings |
| `langgraph` | Enable/disable the workflow |

Override a section with a JSON environment variable, or the same line in `.env`.
Fields you leave out keep their defaults:

```bash
SCORING={"high_risk_threshold": 80}
LANGGRAPH={"enabled": false}
```

## Project structure

```
app/
├── config/        # Pydantic settings and business-rule configuration
├── models/        # Pydantic data models (claims, scoring results, events)
├── services/      # Scoring engine, claim service, LangGraph agent
├── ui/            # Streamlit interface
├── utils/         # Logging, formatting, and helper utilities
└── main.py        # Streamlit entry point
tests/             # pytest suite
```

## License

MIT
