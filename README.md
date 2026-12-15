# Audit Desk

**With a fixed amount of reviewer time, which payments deserve a closer look, and can you defend each choice?**

Audit Desk connects accounting controls to anomaly detection and a case-review workflow. It ranks payments with transparent rules, an Isolation Forest, or a mix of both. Each flag comes with its reasons, and reviewers record their decisions as case notes. It works on real U.S. federal contract payments as well as a labelled synthetic benchmark.

> Educational and research project. A flag is a prompt for a closer look, **never evidence of wrongdoing** by a named organisation or person.

## What it does today

| Area | What is implemented | Where |
|---|---|---|
| Real public spending | About 1,200 contract actions for a chosen agency and fiscal year from USAspending.gov: the 100 most recent in each month. The top 10% are flagged using unusually large amounts for the agency, the same amount to the same recipient within 7 days, round amounts, and weekend records, combined with an Isolation Forest score. Every flag shows its reasons, a link to the official record and the buying office's typical payment. De-obligations (money returned) stay visible but out of the review queue. | `src/public_spending.py`, Your data page |
| Labelled benchmark | Chronological train/validation/test split by when both transaction and approval data are available, with repeat invoice groups purged across the split. Rules, Isolation Forest and a hybrid are compared at the same 10% review budget, and validation picks the hybrid weight. | `src/audit_research.py`, [research protocol](docs/RESEARCH_PROTOCOL.md) |
| Currency handling | Original amounts kept beside the USD equivalent, converted only with FX rates dated on or before the transaction | `src/audit_research.py` |
| Case workflow | Inbox-style review queue, case status, reviewer notes, conflict detection and append-only change history (SQLite) | `src/database.py`, Review page |

## Data

| Source | What it is | Rights |
|---|---|---|
| **USAspending.gov** | Real U.S. federal contract transactions | U.S. government data (public domain). Cached for 7 days in git-ignored `data/cache/`. |
| **Synthetic benchmark** | 25,000 generated transactions with planted anomalies (5,000 in the dashboard demo) | Fictional. It does not represent any real organisation. |

**Real spending has no fraud labels.** No public source says which payments were improper, so the app makes no accuracy claim for real data. It only ranks and explains.

## Results so far (synthetic benchmark)

From the recorded run in [research results](docs/RESEARCH_RESULTS.md): 4,938 test transactions with 494 review slots each.

| Method | Precision | Recall |
|---|---:|---:|
| Rules | 47.4% | 82.7% |
| Isolation Forest | 42.3% | 73.9% |
| Hybrid (ML weight 0.25) | 51.4% | 89.8% |

The hybrid did best on this planted data. The generator and the rules share assumptions, though, so this does not show real-world fraud-detection performance.

## Run it

Requires Python 3.12+ (and Node.js 20+ for the web app).

**Web app (main interface):** React and TypeScript on a FastAPI backend.

```bash
pip install -r requirements.txt
cd web && npm install && npm run build && cd ..
python -m uvicorn api.main:app --port 8000
```

Then open http://localhost:8000. Cases are saved to `data/processed/investigations.db`, or to the path in `AUDIT_DB_PATH`. For live reloading, run `python -m uvicorn api.main:app --reload --port 8000` and `cd web && npm run dev`, then open http://localhost:5173.

**Streamlit research view:** `streamlit run dashboard/app.py`

**Tests and the reproducible benchmark:**

```bash
python -m unittest discover -s tests -v
python scripts/run_research.py
```

## Architecture

```text
src/        shared, tested code (public-spending client and scoring, benchmark research, case database)
api/        FastAPI endpoints that call src/ and serve the built React app
web/        React + TypeScript front end (the product interface)
dashboard/  Streamlit research view on the same src/ code
tests/      unit, API and public-spending tests
docs/       research protocol and recorded results
```

**Interface policy:** React is the product interface and gets every feature in full. Streamlit is a lean research view: it keeps its existing pages and shows new results as simple tables and charts.

## Limits

- **Retrospective review only:** this is a look back over past payments, not real-time fraud prevention.
- **Labelled value isn't savings:** the money attached to a labelled anomaly is not money recovered or saved.
- **Reasons are rule evidence:** a rule explains why a payment was flagged, not what caused it.
- **Sampled real data:** each month contributes only its 100 most recent actions, so this is not a full census of the agency's spending.
- **The synthetic generator is simple:** it does not reproduce real economic distributions.
- **Case history isn't tamper-proof:** it is not a production audit log.

## Roadmap

The next stage uses the real spending data for research questions with published benchmarks:
- Does federal spending surge at fiscal year-end, as Liebman & Mahoney (2017) found, and do year-end payments look different?
- What did the 2020 emergency procurement surge change?
- What can Benford's-law screening detect, and what can't it?

The cross-project roadmap and the record of which concepts have been learned and applied live in the [Fintech Research Lab hub](https://github.com/iso-derek/fintech-research-lab).

## Author

Derek Ohimai Isokpehi · [GitHub](https://github.com/iso-derek)
