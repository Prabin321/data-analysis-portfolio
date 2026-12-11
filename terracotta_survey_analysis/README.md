# Terracotta Plant Shop Customer Survey Analysis

**Type:** Training project, Global Career Accelerator (GCA) Data Analytics program · **Tools:** Excel (`XLOOKUP`, structured tables, PivotTables with "% of grand total" and "% of parent row total") · **Status:** Completed, including the optional LevelUp section

> Terracotta is a small plant shop used as the case-study scenario in the GCA program; the survey data was provided by the program.

## Business question

The shop owner had three questions about his customer survey:

1. Which types of plants do customers buy most often?
2. Are there factors that are consistently important when customers choose a plant?
3. What information should the shop advertise to boost (online) sales?

## Data

217 survey responses with the plant type usually bought, a free-text answer to "What factor is most important to you when choosing a plant to buy?", purchase frequency, preferred care information and preferred pots. Two lookup tables come with it: plant care information (light, water, maintenance level, toxicity) for each plant type, and a category assigned by a senior analyst to each free-text answer. The survey belongs to the GCA program and is not redistributed here (it also contains free-text customer comments); aggregated results are in [`results/`](results/).

## Approach

1. `XLOOKUP` each response's plant type in the plant-info table to add its **maintenance level** and whether it is **safe for pets and children**.
2. `XLOOKUP` each free-text answer in the categorized responses to add its **reason-for-purchase category**.
3. PivotTables of responses by maintenance level, by pet safety and by reason (as a share of all responses, sorted).
4. LevelUp: a PivotTable of reasons within each purchase-frequency group (% of parent row total).

## Results

![Survey summary](figures/survey_summary.png)

* **Plants bought:** **79.3%** of respondents usually buy low-maintenance plants (15.7% medium, 5.1% high), and **99.5%** buy plants that are safe for pets and children.
* **Reasons:** the most common deciding factors are **care requirements (26.7%)** and **pet or child safety (25.8%)**, followed by benefits (18.9%), rare or unique species (12.4%) and size (11.1%). Price is the least common at 5.1%.

**Reasons by purchase frequency (LevelUp).**

| Purchase frequency | Respondents | Care requirements | Pet / child safety | Benefits | Rare species | Size | Price |
|---|---:|---:|---:|---:|---:|---:|---:|
| Weekly | 22 | 27.3% | 22.7% | 9.1% | 13.6% | 22.7% | 4.5% |
| Monthly | 59 | 25.4% | 27.1% | 22.0% | 11.9% | 8.5% | 5.1% |
| Every few months | 90 | 31.1% | 22.2% | 18.9% | 11.1% | 11.1% | 5.6% |
| Once a year | 4 | 25.0% | 50.0% | 25.0% | 0% | 0% | 0% |
| Rarely, special occasions | 42 | 19.0% | 31.0% | 19.0% | 16.7% | 9.5% | 4.8% |

* Care requirements are the top reason for weekly buyers and for people who buy every few months.
* Occasional buyers ("rarely" and "once a year") cite pet and child safety most often; the "once a year" group has only 4 respondents, so it says little on its own.
* Price is a minor factor in every group (at most 5.6%). The original LevelUp answer said occasional buyers focus more on price, which the PivotTable does not support, so it is not repeated here.

## Recommendation

Organize the online store around care level, with low-maintenance plants featured prominently since they are what most customers buy. Add a clear filter and labels for pet- and child-safe plants. On product pages, lead with care requirements and safety, then the plant's benefits. Target beginners and pet owners with educational content and themed bundles (for example, low-light pet-safe plants), and use safety reassurance in messaging aimed at occasional buyers.

## Limitations

* 217 responses from one shop's customers; small subgroups (weekly 22, once a year 4) make segment differences uncertain.
* The reason categories were assigned by another analyst (provided with the assignment), and each response has a single category even when the free text mentions several factors.
* The survey asks which plants people "typically" buy, not actual purchase records.

## Files

| Path | Contents |
|---|---|
| `figures/survey_summary.png` | Maintenance level and reason-for-purchase shares, re-plotted from the workbook |
| `results/plant_type_summary.csv` | Shares by maintenance level and pet safety |
| `results/reason_for_purchase.csv` | Share of responses per reason category |
| `results/reason_by_purchase_frequency.csv` | The LevelUp table above |
| `terracotta_survey_analysis_summary.xlsx` | Standalone Excel summary: the aggregated results above as formatted tables, with formulas (rates, shares, tests) and native Excel charts. No row-level data |

**Chart provenance.** Images in `figures/` were regenerated in Python (matplotlib) from the values in my original workbook; they are not exports of the original Excel charts. The original workbook and dataset are not published (see the portfolio's data availability statement).

[Back to portfolio](../README.md)
