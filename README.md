# MIS Report Automation

**Builds a complete monthly management report, with charts and written commentary, in one command.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square) ![SQL](https://img.shields.io/badge/SQL-CC2927?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square) ![PDF](https://img.shields.io/badge/PDF-B30B00?style=flat-square)

![October 2026 trends](sample_output/trends_2026_10.png)

## How it works

```mermaid
flowchart LR
    D[Source data] --> C{Data checks<br/>pass?}
    C -->|no| X[No report]
    C -->|yes| K[16 KPIs<br/>in SQL]
    K --> M[Compare with last month,<br/>last year and target]
    M --> W[Write the<br/>commentary]
    W --> E[Excel pack]
    W --> P[One-page PDF]
    style X fill:#dc2626,color:#fff
```

## It explains what changed

Three problems were hidden in the October 2026 test data, and the report found all three:

| | |
|---|---|
| 🐌 **Onboarding slowed down** | 67.8% of applications decided within 48 hours, against a 90% target |
| 📈 **Disputes jumped** | Duplicate charges rose from 151 to 438 cases |
| ⚠️ **Late payments crept up** | The 30+ day rate passed its 4% target |

Open the finished [Excel pack](sample_output/MIS_2026_10.xlsx) or [PDF](sample_output/MIS_2026_10.pdf).

## Run it

```bash
pip install -r requirements.txt
python -m mis.build                    # latest month
python -m mis.build --month 2026-06    # any month from 2025-10 to 2026-10
python -m pytest -q
```

All data is synthetic, and the commentary is a first draft for a person to review.


📄 Rules, assumptions and full documentation: [docs/DETAILS.md](docs/DETAILS.md)
