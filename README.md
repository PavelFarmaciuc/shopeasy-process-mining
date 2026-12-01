# ShopEasy – Process Mining of the Returns Process (DvG Sprint 3)

Semester project for the module "Digitalisierung von Geschäftsprozessen" (HKA, WS 2026/27).
Analysis of the ShopEasy returns event log (1,500 returns, 16,189 events) with Python and pandas:
data understanding, the Sprint 1 KPIs and the weaknesses of the as-is process.

## Notebooks (in presentation order)

| Notebook | Content |
| --- | --- |
| `general_analysis.ipynb` | Data understanding and data quality |
| `kpi5_channels.ipynb` | KPI 5 – share of standardized registration channels |
| `kpi1_throughput.ipynb` | KPI 1 – time from registration to refund |
| `kpi2_manual_entries.ipynb` | KPI 2 – manual entries per return |
| `kpi4_handover.ipynb` | KPI 4 – handover time between roles |
| `kpi3_rule_based_decisions.ipynb` | KPI 3 – share of rule-based decisions |
| `weaknesses.ipynb` | Waste metrics, known and new weaknesses |

`analysis_summaries.md` collects the result of each notebook.
`Sprint3_Process_Mining_Farmaciuc.pdf` is the submitted report.

## Data

`data/retouren_eventlog.csv` (event log) and `data/retouren_metadaten.csv` (one row per return),
linked by `case_id`.

## Run

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pandas jupyter
```
Then open the notebooks in VS Code or Jupyter and run them top to bottom.

## AI use

Parts of the code and texts were created with the help of Claude (Anthropic); decisions and checks were made by the author.
