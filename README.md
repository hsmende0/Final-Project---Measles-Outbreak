# Measles Outbreaks and Kindergarten Vaccination: Which States Are Most Exposed, and Is It Access or Choice?

**Final project, Helen Mendez, University of Chicago Booth School of Business (fall 2026)**

## Overview
The United States had 6,943 confirmed measles cases in 2026 as of December 3, about three times the 2025 total, and lost its measles elimination status. This project analyzes where kindergarten MMR vaccination is slipping, whether the decline reflects an access problem (insurance, checkups, poverty) or a choice problem (non-medical exemptions), and which states should be prioritized for prevention.

**Target audience:** state and local immunization program managers and pediatric health system planners deciding where to focus outreach and catch-up vaccination.

## Repository contents
| File | Description |
|---|---|
| `Helen_Final_Project_Measles_Analysis.ipynb` | Main report: introduction, data retrieval, cleaning, data quality checks, feature engineering, SQL analysis, exploratory analysis, two models, and conclusions |
| `Helen_Final_Project_SQL_Queries.ipynb` | All 12 SQL queries (SQLite), each commented with what it does, how, why, and its output |
| `Helen_Final_Project_Measles_Presentation.pdf` | In-class presentation |

## Data sources
- **CDC SchoolVaxView (API, data.cdc.gov):** kindergarten MMR coverage and exemption rates by state and school year
- **CDC PLACES 2025 county data (API, data.cdc.gov):** uninsured rate, routine checkups, SNAP use, and population, combined to the state level
- **Johns Hopkins Measles Tracking Team (CSV on GitHub, CC BY 4.0):** laboratory-confirmed measles cases by county and reporting date, January 2025 to December 4, 2026

## How to run
1. Install the required packages:
   ```
   pip install pandas numpy requests matplotlib seaborn plotly scipy statsmodels scikit-learn
   ```
2. Open `Helen_Final_Project_Measles_Analysis.ipynb` and run Kernel → Restart & Run All. It downloads the data from the APIs and saves four cleaned tables to a `clean_data/` folder.
3. Open `Helen_Final_Project_SQL_Queries.ipynb` from the same folder and run it top to bottom. It loads the tables in `clean_data/` into an in-memory SQLite database, so it does not call the APIs again.

The JHU measles file updates weekly, so case counts may differ slightly on a rerun. The figures in the report reflect data through December 4, 2026.

**Note on the maps:** GitHub's notebook preview does not display Plotly charts, so the maps in section 8.5 appear blank when viewed on GitHub. They display normally when the notebook is opened in Jupyter, and both maps also appear in the presentation.

## Methods
- **Python:** API retrieval with pagination, cleaning, data quality checks (missing values, ranges, duplicates, and benchmarks against CDC's published totals), feature engineering (cases per 100,000, coverage tiers, risk flags, z-scores, a vulnerability index, and region dummies), exploratory analysis, and maps
- **SQL:** a joined state analysis table (cross-checked against the pandas version, with identical results), plus queries using joins, window functions, ROLLUP-style subtotals, and subqueries
- **Models:** a linear regression for measles case rates and a logistic regression for high-incidence states, evaluated with a held-out test set and 5-fold cross-validation

## Key findings
1. **Coverage is eroding unevenly.** The median state's kindergarten MMR coverage fell from about 95% before 2019 to 91.5% in 2025-26, and 39 states are below the 95% level needed to prevent spread. Idaho is lowest at 75.2%.
2. **It is a choice problem, not an access problem.** Non-medical exemptions track coverage closely (rank correlation -0.81), while the adult uninsured rate shows no relationship (-0.03).
3. **Low coverage brings more measles.** States below 90% coverage have about 4.6 times the case rate of states at 95% or higher. Outbreaks are local: about 94% of South Carolina's cases are in one county.
4. **The most exposed states have not been hit yet.** Idaho, Oregon, Oklahoma, Alaska, and Nevada are as vulnerable as the hardest-hit states but have had few cases, which makes them the best targets for prevention.

The models show that vulnerability marks where outbreaks can happen, but chance importations largely decide where they happen first.

## Limitations
- The analysis compares states, so it can miss local pockets of low coverage within a state.
- Kentucky and Pennsylvania have no PLACES estimates and are excluded from per-capita rates and both models.
- The adult uninsured rate is only an indirect measure of children's access to vaccination.
- Results show associations between states, not proof of cause.
