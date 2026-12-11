# BART Ridership Analysis (2021)

**Type:** Training project, Global Career Accelerator (GCA) Data Analytics program · **Tools:** Excel (date and text functions, `IF`, `SUMIF`, structured tables) · **Status:** Completed, including the optional LevelUp section

> The business scenario and dataset were provided by the GCA program. This is a learning exercise, not work performed for or with BART (Bay Area Rapid Transit).

## Business question

How is BART ridership split between weekdays and weekends, between the Yellow Line and the rest of the network, and between downtown San Francisco and other stations, and what does that suggest for service planning?

## Data

18,250 rows of daily passenger counts by station for 1 January to 31 December 2021 (50 stations; columns `Date`, `Station Code`, `Lines`, `TotalPassengers`). The dataset belongs to the GCA program and is not redistributed here; [`results/ridership_summary.csv`](results/ridership_summary.csv) holds the aggregated totals.

## Approach

Feature engineering in the `BART_Rides` table:

| New column | Formula idea |
|---|---|
| `Month` | month extracted from `Date` |
| `DayOfWeek` | weekday number with Monday = 1 and Sunday = 7 |
| `FirstLetter` | first letter of the `Lines` string |
| `YellowLine` | "Yes" if `FirstLetter` is "Y", otherwise "No" (per the data dictionary) |
| `Downtown` | "Yes" for the four downtown San Francisco stations EM, MT, PL, CC |

Metrics were then calculated with `SUM` and `SUMIF` over `TotalPassengers` (weekday = `DayOfWeek <= 5`).

## Results

| Metric | Passengers | Share of total |
|---|---:|---:|
| Total passengers, 2021 | 24,583,309 | 100% |
| Weekday (Mon-Fri) | 20,281,852 | 82.5% |
| Weekend (Sat-Sun) | 4,301,457 | 17.5% |
| Stations on the Yellow Line | 19,425,399 | 79.0% |
| Downtown SF stations (EM, MT, PL, CC) | 6,932,181 | 28.2% |

![Ridership segments](figures/ridership_segments.png)

## Interpretation and recommendations

* **Weekday vs. weekend.** 82.5% of 2021 riders travelled on a weekday, consistent with a system built around work and school commutes, with weekend travel more discretionary (leisure, events, airport trips). Suggested response: keep peak weekday reliability as the priority, and on weekends shift to steadier all-day service on leisure, airport and event corridors, possibly supported by event-based scheduling and fare promotions.
* **Yellow Line.** 79.0% of passenger counts were at stations on the Yellow Line. To judge its effect on efficiency and rider experience, the next data to collect would be on-time performance, peak-hour crowding by station, and trip timing, which would show whether to add Yellow Line service at crowded stations or rebalance service across lines.
* **Downtown.** Only 28.2% of passengers travelled through the four downtown stations, so 71.8% of ridership is spread across non-downtown stations; scheduling should cover suburban and regional demand and reverse-commute and off-peak riders, not only downtown peak flows.

## Limitations

* The station-to-line mapping comes from the `Lines` column; a station served by several lines is counted for the line given by its first letter, which is the rule the assignment specified.
* 2021 ridership was affected by the COVID-19 pandemic, so these shares may not represent a typical year.
* Daily totals only: no hourly data, trip origin-destination pairs, crowding or reliability measures, so the recommendations above are hypotheses for further analysis, not findings from this dataset.

## Files

| Path | Contents |
|---|---|
| `figures/ridership_segments.png` | Passenger totals by segment, re-plotted from the workbook's results |
| `results/ridership_summary.csv` | The metric table above |
| `bart_ridership_analysis_summary.xlsx` | Standalone Excel summary: the aggregated results above as formatted tables, with formulas (rates, shares, tests) and native Excel charts. No row-level data |

**Chart provenance.** Images in `figures/` were regenerated in Python (matplotlib) from the values in my original workbook; they are not exports of the original Excel charts. The original workbook and dataset are not published (see the portfolio's data availability statement).

[Back to portfolio](../README.md)
