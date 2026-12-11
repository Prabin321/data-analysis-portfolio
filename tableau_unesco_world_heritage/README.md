# UNESCO World Heritage Analysis Dashboard (Tableau)

**Type:** Global Career Accelerator (GCA) training project · **Tool:** Tableau Public · **Status:** Completed

**Live dashboard:** [UNESCO World Heritage Analysis Dashboard on Tableau Public](https://public.tableau.com/views/M2_UNESCO-StudentCompleted/Dashboard3)

![UNESCO World Heritage Analysis Dashboard](figures/dashboard.png)

*Image exported directly from Tableau Public (static render of the published dashboard).*

## Business question

The assignment asked a set of questions about the UNESCO World Heritage List: how many sites there are of each type, which category has the most sites on the List of World Heritage in Danger and why, which countries have the most sites, and which countries have the largest protected area.

## Data

1,121 World Heritage sites inscribed between 1978 and 2019, with category (Cultural, Natural, Mixed), country, area in hectares, and two danger fields: `danger` (1 if the site is currently on the Danger List) and `danger_list` (Yes if the site has ever been on it). The dataset was supplied with the program's Tableau workbook; this folder contains only aggregated tables.

## Dashboard

* KPI tiles: total sites and the share of sites currently endangered.
* Filters for Danger List status and category.
* Four charts: sites per country (top 10), endangered sites by category, heritage area per country (top 10), and a category by Danger List comparison.
* Calculated field: `% of Endangered = SUM([danger]) / COUNT(sites)`.

## Results

All numbers below were re-checked against the data extract packaged in the published workbook.

| Category | Sites | Currently endangered | % of category | Ever on the Danger List |
|---|---:|---:|---:|---:|
| Cultural | 869 | 36 | 4.1% | 56 |
| Natural | 213 | 17 | 8.0% | 31 |
| Mixed | 39 | 0 | 0.0% | 1 |
| **Total** | **1,121** | **53** | **4.73%** | **88** |

* **Most sites:** China (54), Italy (49), Spain (44), France (41), Germany (39), India (37), Mexico (35), United Kingdom (31), Russian Federation (25), Iran (24).
* **Largest total site area:** France (69.4M ha), Australia (45.8M ha), Kiribati (40.8M ha), United States (38.9M ha), Russian Federation (24.6M ha).
* **Danger List:** Cultural sites make up the largest number of endangered sites. My written answer attributes this to there being many more cultural sites, and to their location in populated, development-pressured or conflict-affected areas. Relative to its size, however, the Natural category has the higher share currently endangered (8.0% vs. 4.1%).

### Correction: two definitions of "endangered"

The dashboard uses two different fields. The KPI tile (4.73%, i.e. 53 sites) uses `danger`, which counts sites **currently** on the Danger List. The comparison chart and my written answer ("56 cultural sites on the danger list") use `danger_list = Yes`, which also counts 35 sites that have since been **removed** from the list (they have an end date). The two figures are therefore not contradictory but measure different things: 88 sites have ever been listed and 53 are listed now (36 of them cultural). The conclusion that Cultural has the most endangered sites holds under either definition. The published dashboard itself has not been changed; this note documents the difference.

## Limitations

* Counts only; the dashboard does not examine why sites were listed or removed.
* Transboundary sites are counted once under a combined country label (e.g. "Canada, United States of America").
* Area totals are dominated by a few very large marine and natural sites.

## Files

| Path | Contents |
|---|---|
| `figures/dashboard.png` | Static image of the published dashboard, exported directly from Tableau Public |
| `results/unesco_sites_by_category.csv` | Sites, currently endangered and ever-listed counts by category |
| `results/unesco_top10_countries_by_sites.csv`, `results/unesco_top10_countries_by_area.csv` | Top 10 country tables |
| `tableau_unesco_world_heritage_summary.xlsx` | Standalone Excel summary with formulas and native Excel charts. No row-level data |

[Back to portfolio](../README.md)
