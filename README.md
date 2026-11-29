# Project 15: Indian Grid Daily Power Generation Mix (Hydro, Thermal, Nuclear) & Deficit Analyzer

[![Course](https://img.shields.io/badge/Course-Programming%20in%20Python-blue.svg)](https://duk.ac.in)
[![Python](https://img.shields.io/badge/Python-3.11%2B-brightgreen.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 1. Project Overview

India's electricity grid runs across five regional zones—Northern, Western, Southern, Eastern, and North-Eastern—each with a very different mix of coal-fired thermal, hydroelectric, and nuclear power. In this project, we analyze daily power generation and peak demand records from 2017 to 2020 to answer three practical questions:

1. **Data Reliability:** How much of the raw daily grid log passes strict physical bounds and summation checks?
2. **Monsoon Substitution:** When monsoon rains boost hydroelectric output, how much does coal-fired thermal generation scale down to make room for it?
3. **Clean Energy vs. Shortages:** Does generating a high share of clean electricity (above $40\%$) prevent severe peak power deficits (above $1,000\text{ MW}$)?

We built the solution in two forms inside this repository: an exploratory Jupyter notebook (`notebooks/development_cycle.ipynb`) documenting our step-by-step trials and assertions, and a standalone command-line application (`run_pipeline.py` + `src/`) that runs end-to-end from a single terminal command.

---

## 2. Repository Structure

```text
indian-grid-generation-mix-analyzer/
├── README.md                                        # Project overview, setup, and results summary
├── requirements.txt                                 # Python dependencies
├── run_pipeline.py                                  # Standalone CLI pipeline entry point
├── data/
│   ├── raw/
│   │   └── daily_power_generation_india_raw.csv     # Raw Kaggle input dataset (2017–2020)
│   └── processed/
│       ├── clean_daily_power_generation.csv         # Validated clean dataset (4,943 rows)
│       └── power_grid_audit.log                     # Timestamped log of rejected rows
├── src/
│   ├── __init__.py                                  # Package initializer
│   ├── ingestion.py                                 # Line-by-line CSV validator and exporter (Q1–Q2)
│   ├── analyzer.py                                  # GridGenerationMixAnalyzer OOP class & models (Q3–Q9)
│   └── visualizer.py                                # Matplotlib, Seaborn & Plotly charts (Q10–Q12)
├── notebooks/
│   └── development_cycle.ipynb                      # Exploratory notebook with tests & assertions
└── reports/
    ├── figures/
    │   ├── primary_envelope.png                     # Southern Region stacked generation & demand
    │   ├── correlation_heatmap.png                  # Feature correlation matrix & deficit boxplots
    │   └── distribution_regimes.png                 # Regional clean-energy share distributions
    ├── interactive_dashboard.html                   # Offline interactive Plotly HTML dashboard
    └── Project_Report.pdf                           # Final 3–4 page technical report
```

---

## 3. Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/rohan-duk/indian-grid-generation-mix-analyzer.git
   cd indian-grid-generation-mix-analyzer
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate        # On Windows Git Bash: source venv/Scripts/activate
   pip install -r requirements.txt
   ```

---

## 4. Execution Instructions

### A. Running the Standalone Application
Run the full ingestion, analysis, and visualization pipeline from the project root:
```bash
python run_pipeline.py --input data/raw/daily_power_generation_india_raw.csv --output-dir data/processed --report-dir reports
```
This command cleans the raw CSV, writes `data/processed/clean_daily_power_generation.csv` and `data/processed/power_grid_audit.log`, prints headline statistical metrics to the console, saves all static PNG charts inside `reports/figures/`, exports `reports/interactive_dashboard.html`, and exits with code `0`.

### B. Running the Development Notebook
To inspect our exploratory checks, unit assertions, and intermediate tables:
```bash
jupyter notebook notebooks/development_cycle.ipynb
```

---

## 5. Key Analytical & Statistical Findings (Q1–Q12 Summary)

| Stage / Task | Analytical Focus | Key Result & Practical Takeaway |
| :--- | :--- | :--- |
| **Q1–Q2 (Ingestion)** | Line-by-line schema, region, and summation audit | Out of `4,945` raw records, `4,943` passed validation and `2` faulty rows were logged in `power_grid_audit.log`. |
| **Q3 (OOP Engine)** | Encapsulated `GridGenerationMixAnalyzer` class | Blocks premature calculations with `RuntimeError` and rejects unknown regions with `ValueError`. |
| **Q4 (Shannon Index)** | Vectorized 2D NumPy fuel-mix diversity $H$ | Southern Region mean Shannon Index $H = 0.5733$ (scale $0$ to $1.0986$), reflecting a thermal-led mix with seasonal hydro support. Verified with `np.allclose()`. |
| **Q5 (Boolean Masks)** | High clean-energy days ($>40\%$) vs. severe deficit days ($>1,000\text{ MW}$) | Cross-verified NumPy bitwise masking (`&`, `~`) against Python `set` intersection (`set_check_passed = True`) across all `4,943` records. |
| **Q6 (OLS Regression)** | $\text{Thermal} = b_0 + b_1\text{Hydro} + b_2\text{Peak\_Demand}$ | Achieved $R^2 = 0.9902$ ($99.02\%$ variance explained). Negative hydro slope and negative elasticity confirm coal generation scales back during monsoon hydro surges. |
| **Q7 (Grid Audit)** | Regional calendar completeness & annual growth | Audited observed days vs. expected calendar days and computed year-over-year generation growth per region. |
| **Q8 (Monsoon Pivot)** | Monsoon (Jun–Sep) vs. Non-Monsoon comparison | Built a multi-metric pivot table comparing average hydro share and total MU generation across all 5 regions with national `All_Grid` margins. |
| **Q9 (Peak Ranking)** | Wide-to-long reshaping via `pd.melt()` | Ranked the Top 5 single-day generation peaks for Thermal, Nuclear, and Hydro power across the 2017–2020 window. |
| **Q10–Q12 (Visuals)** | Static figures & interactive HTML dashboard | Generated Southern stacked area envelope (`primary_envelope.png`), correlation/deficit panels (`correlation_heatmap.png`), clean-share violins (`distribution_regimes.png`), and offline Plotly dashboard. |
| **Viva Case Study** | Southern Region pre-monsoon vs. peak monsoon swing | Hydro share rose from $7.82\%$ in May to $12.59\%$ in August, a seasonal jump of $+4.77$ percentage points. |

---

## 6. Standalone Interactive Visualizations

The interactive Plotly dashboard is saved locally as a self-contained HTML artifact so it works offline without running a Python server:
- **File Location:** `reports/interactive_dashboard.html`
- **Features:** Faceted daily generation curves across all five regional grids, interactive fuel-source legend toggles (`Thermal_Gen_MU`, `Hydro_Gen_MU`, `Nuclear_Gen_MU`), hover tooltips, and a synchronized bottom date range slider.

---

## 7. Contributor Git Commit & Pull Request Log

| Contributor Name | GitHub Handle | Assigned Module / Tasks | Branch Name(s) | Reviewed By |
| :--- | :--- | :--- | :--- | :--- |
| Rohan (Team Lead) | `@rohan-duk` | Repo setup, `GridGenerationMixAnalyzer` OOP class & Shannon index (`src/analyzer.py`), visualizations (`src/visualizer.py`), CLI runner (`run_pipeline.py`) | `feature/env-setup`, `feature/oop-analyzer`, `features/visualizations`, `feature/cli-pipeline` | `[Teammate 2 Name]` & `[Teammate 3 Name]` |
| `[Smrithi]` | `@smrithics26` | Defensive CSV parser, bounds auditor & log exporter (`src/ingestion.py`, Q1–Q2) | `feature/ingestion` | `[Teammate 3 Name]` |
| `[Abhijit]` | `@Abhi-loq4` | NumPy boolean masking & OLS regression (`src/analyzer.py`, Q5–Q6), Pandas completeness audit, pivot table & `pd.melt()` ranking (Q7–Q9) | `feature/numpy-modeling`, `feature/pandas-analytics` | Rohan (`@rohan-duk`) |