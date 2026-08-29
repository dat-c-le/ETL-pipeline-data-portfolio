# Dat Le - Data Portfolio

MSBA Candidate | Data Engineering · Analytics · Visualization

---

## Projects

### Disability Employment ETL Pipeline
**Tools:** Python · Census ACS API · BLS API · Google BigQuery · Looker Studio

> Built an end-to-end data pipeline for **Enabled Talent**, a nonprofit focused on disability employment, to replace a manual, spreadsheet-based data process with a reusable, cloud-based analytics system.

**What I built:**
- Automated extraction of **818 BLS CPS labor series** and **4 Census ACS tables** spanning **52 states × 14 years**, producing **~85,000 rows** across 5 BigQuery production tables
- Diagnosed and fixed a silent Census API bug that had wiped **13 years of state-level data** (2010–2023) across two tables with no visible error — recovered by replacing a column blacklist with a Census variable-ID regex whitelist
- Ran Pearson correlation analysis on **1,700+ state-year observations**, finding that less-than-high-school attainment is the strongest negative predictor of disability employment rate (r = −0.79, p < 0.001)
- Delivered full client handover: data validation tooling, one-click pipeline launcher, and documentation for non-technical users to refresh the data independently

**Dashboard:**

<!-- Replace these with screenshots exported from Looker Studio -->
<!-- Tip: File > Share > Download report → screenshot each page -->

| Overview | State Snapshot (Bar) |
|---|---|
| ![Dashboard overview](assets/dashboard_overview.png) | ![State bar chart](assets/dashboard_state_bar.png) |

| State Snapshot (Bar 2) | Trends Over Time |
|---|---|
| ![State bar chart 2](assets/dashboard_state_bar2.png) | ![Trends line chart](assets/dashboard_trends_line.png) |

| Scatter Analysis |
|---|
| ![Scatter chart](assets/dashboard_scatter.png) |

**Links:**
- [Full case study →](case-studies/enabled-talent-etl-pipeline.md) (business problem, methodology, insights, recommendations)
- [GitHub Repository](https://github.com/dat-c-le/enabled-talent-etl-pipeline)

---

<!-- Add more projects below using the same template -->
