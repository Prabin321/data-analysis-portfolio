# Winter Sports Search Interest Analysis

**Type:** Training project, Global Career Accelerator (GCA) Data Analytics program · **Tools:** Excel (line, bar and stacked bar charts, summary tables) · **Status:** Completed, including the optional LevelUp section

> The dataset and scenario were provided by the GCA program as a learning exercise.

## Business question

How does public interest in winter sports change over time, and how much of it is driven by the Winter Olympics?

## Data

Monthly Google Trends search interest (scale 0-100) for nine sports (curling, luge, speed skating, Nordic combined, biathlon, alpine skiing, bobsleigh, hockey and snowboarding) from January 2004 to March 2022, 219 months. The data is a summary table (sport in columns, month in rows). It belongs to the GCA program and is not redistributed here; aggregated values are in [`results/`](results/).

## Approach

1. Line charts of monthly interest for curling, luge, and hockey with snowboarding.
2. Interpretation of the repeating patterns, checked against ChatGPT's suggestions and my own reading of the charts.
3. A table and bar chart of average interest for the five remaining sports.
4. LevelUp: a horizontal stacked bar chart of interest in February of each Olympic year (2006, 2010, 2014, 2018, 2022).

## Results

**Curling** has near-zero interest most of the time and sharp spikes every four years in February, matching the Winter Olympics (2006, 2010, 2014, 2018, 2022).

![Curling](figures/curling_interest.png)

**Luge** follows the same Olympic cycle but with less consistent spikes; the 2010 spike is by far the largest, while the other Olympic years stay low.

![Luge](figures/luge_interest.png)

**Hockey and snowboarding** are different: both keep a much higher baseline all year with a regular winter season each year, plus smaller Olympic spikes. Unlike curling and luge, they never fall to near zero outside Olympic years.

![Hockey and snowboarding](figures/hockey_snowboarding_interest.png)

**Five less-searched sports.** Over the whole period, bobsleigh had the highest average interest of the five (1.38), followed by speed skating (1.13), alpine skiing (1.05), biathlon (0.66) and Nordic combined (0.42). Bobsleigh also had the highest total interest of the five in the February Olympic months.

| Five sports: average interest | February Olympic-year interest (stacked) |
|---|---|
| ![Average](figures/five_sports_average_interest.png) | ![Stacked](figures/olympic_february_interest_stacked.png) |

## Takeaways

* Interest in niche winter sports is event-driven: most of it is concentrated in Olympic Februaries, so content or marketing tied to these sports should be timed to the Olympic calendar.
* Sports with a regular season or a recreational following (hockey, snowboarding) have steady year-round interest, with the Olympics adding a smaller bump.
* Using ChatGPT helped name the Olympic pattern and explain why spikes happen, but it does not compute anything from the data unless asked and tends to assume big events drive every trend. In this dataset the charts confirm that assumption.

## Limitations

* Google Trends values are relative (each series scaled to its own peak within the query), so levels are not absolute search volumes.
* "Hockey" is an ambiguous search term (ice hockey, field hockey, NHL news), so its baseline likely includes searches unrelated to the Olympics.
* The data ends in March 2022 and is monthly, so shorter spikes are averaged out.

## Files

| Path | Contents |
|---|---|
| `figures/` | The five charts from the assignment, re-plotted from the workbook data |
| `results/average_interest_by_sport.csv` | Average monthly interest for all nine sports, January 2004 to March 2022 |
| `results/february_olympic_interest.csv` | February Olympic-year values used for the stacked bar chart |
| `winter_sports_interest_analysis_summary.xlsx` | Standalone Excel summary: the aggregated results above as formatted tables, with formulas (rates, shares, tests) and native Excel charts. No row-level data |

**Chart provenance.** Images in `figures/` were regenerated in Python (matplotlib) from the values in my original workbook; they are not exports of the original Excel charts. The original workbook and dataset are not published (see the portfolio's data availability statement).

[Back to portfolio](../README.md)
