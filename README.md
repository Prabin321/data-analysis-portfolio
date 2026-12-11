# Data Analysis Portfolio

**Prabin Uprety** · B.S. Computer Science, Data Science minor · University of Texas at Arlington

Business and data analysis projects in Excel and Tableau: A/B testing, KPI design, PivotTable analysis, dashboard design and written recommendations. Each project folder has its own README with the business question, data, method, results, recommendations and limitations. Every number in them was re-checked against the underlying workbook, and where my original answer was wrong the README says so and gives the corrected figure.

## Projects

### Global Career Accelerator (GCA) Data Analytics program: training projects

These are case-study assignments from the GCA program. The datasets and business scenarios were provided by the program; the analysis, charts and written recommendations are my own work. They are training exercises, not engagements with the companies named. The program's datasets are not redistributed here: each folder contains figures and aggregated result tables instead.

| Project | Question | Methods | Key result |
|---|---|---|---|
| [H&M Email A/B Test](hm_ab_testing/) | Does an urgency subject line raise email opens? | Hypothesis test design, sample size, PivotTable, significance test | Open rate 19.13% vs. 17.55% (+9.0% relative), significant at the 5% level |
| [Grammy.com Website Performance](grammy_data_analysis/) | Did splitting Grammy.com and RecordingAcademy.com improve engagement? | Time series, PivotTables, `XLOOKUP`, `SUMIFS`, KPI comparison, CTA A/B test | Pages per session 1.86 before vs. 2.25 / 2.78 after; CTA click rate +23% (one-sided p = 0.04; two-sided p = 0.08) |
| [DoorDash Delivery Analysis](doordash_delivery_analysis/) | How do delivery time, volume and cuisine mix differ by market? | Date arithmetic, descriptive statistics, PivotTables (% of column) | 49.9 min average delivery (SD 21.6) over 50,036 orders; market-specific cuisine recommendations |
| [BART Ridership Analysis](bart_ridership_analysis/) | How is 2021 ridership split by day type, line and location? | Feature engineering with date/text functions, `SUMIF` | 82.5% of 24.6M riders on weekdays; 79.0% at Yellow Line stations |
| [YouTube Trending Analysis](youtube_trending_analysis/) | When is a trending video's view count exceptional? | Data typing, structured-table formulas, filtering, PivotTable | 6,351 videos, 1.96M average views; category averages from 0.46M to 6.03M |
| [Terracotta Customer Survey](terracotta_survey_analysis/) | What do plant buyers value, and what should the shop advertise? | `XLOOKUP` enrichment, PivotTables, segment analysis | 79.3% buy low-maintenance plants; care needs (26.7%) and pet safety (25.8%) lead purchase reasons |
| [Winter Sports Search Interest](winter_sports_interest_analysis/) | How do the Olympics drive interest in winter sports? | Line, bar and stacked bar charts on Google Trends data | Niche sports spike every fourth February; hockey and snowboarding keep year-round interest |

### Tableau dashboards (GCA training projects)

| Project | Question | Methods | Key result |
|---|---|---|---|
| [Intel Data Center Location Analysis](tableau_intel_data_center_location/) ([live dashboard](https://public.tableau.com/views/Intel-data-centerdashboardcompleted/IntelDataCenterLocationAnalysisEnergyAvailabilitySustainability)) | Which U.S. region suits a new data center, based on energy surplus and renewable share? | Calculated fields, `LOOKUP` table calculation, period parameter with `DATETRUNC`, interactive dashboard | Northwest (+21.7M MWh surplus, 52.2% renewable) and Central (+10.8M MWh, 41.0%) recommended; California has the largest deficit (-64.9M MWh) |
| [UNESCO World Heritage Analysis](tableau_unesco_world_heritage/) ([live dashboard](https://public.tableau.com/views/M2_UNESCO-StudentCompleted/Dashboard3)) | Where are World Heritage sites, and which are endangered? | KPI tiles, filters, calculated field, bar and comparison charts | 1,121 sites; 53 (4.73%) currently on the Danger List, 36 of them cultural |

## Related repositories

| Repository | What it is | Status |
|---|---|---|
| [Credit Card Fraud Detection](https://github.com/Prabin321/credit-card-fraud-detection) | Logistic Regression baseline vs. CatBoost on 699,960 transactions (Kaggle Playground S6E11) | Completed |
| [Airline Passenger Satisfaction Prediction](https://github.com/Prabin321/airline-passenger-satisfaction-prediction) | Logistic Regression on 699,635 passengers (Kaggle Playground S6E10), validation ROC-AUC 0.9205 | Completed |
| [Olist Commerce Intelligence](https://github.com/Prabin321/Olist-Commerce-Intelligence) | E-commerce analytics on the nine-table Olist dataset with Python, SQLite and SQL | In progress |

## Tools

**Excel:** PivotTables, structured tables, `XLOOKUP`, `SUMIF(S)`, `AVERAGEIFS`, date and text functions, charts · **Tableau:** calculated fields, table calculations, parameters, filters, dashboards · **Statistics:** A/B test design, two-proportion z-tests, descriptive statistics

## Data availability

The GCA datasets and my original workbooks were provided through the program, and permission to redistribute them has not been confirmed, so they are kept private and are not published here. Each project folder instead contains aggregated result tables (`results/`), figures, screenshots of aggregated results and written findings (`analysis/`), and a standalone Excel summary workbook (`*_summary.xlsx`) built only from aggregated values.

Removed from the current version because they showed row-level program data: three GCA data files, and three screenshots of raw data rows (two Grammy traffic tables and a YouTube dataset preview). Git history was not rewritten, so copies may still be reachable through older commits.

Redistribution not yet confirmed (published as aggregates or excerpts only):

* **Winter Sports:** `results/february_olympic_interest.csv` and the line charts reproduce Google Trends index values from the program's dataset (five February values for five sports, and monthly series in the charts).
* **Grammy:** the daily-visitor charts plot the daily series from the program's dataset as a line, without a table of values.
* **Tableau projects:** the published Tableau Public workbooks package the program's data; this repository contains only aggregates.

## How the charts were made

* `figures/` in the Excel projects: regenerated in Python (matplotlib) from values in my original workbooks, not exported from Excel.
* `analysis/`: screenshots taken directly from my original Excel workbooks.
* `figures/dashboard.png` in the Tableau projects: exported directly from Tableau Public.
* Charts inside `*_summary.xlsx`: native Excel charts built on the aggregated tables in that workbook.

## Repository layout

Each project folder uses only the subfolders it needs:

```
<project>/
├── README.md            business question, data, method, results, recommendations, limitations
├── <project>_summary.xlsx   aggregated results with formulas and Excel charts
├── figures/             charts (see "How the charts were made")
├── results/             aggregated result tables (CSV)
└── analysis/            screenshots from the original Excel workbooks
```

**Connect:** [GitHub](https://github.com/Prabin321) · [LinkedIn](https://www.linkedin.com/in/pr-up-p296780/)
