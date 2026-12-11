# DoorDash Delivery Analysis

**Type:** Training project, Global Career Accelerator (GCA) Data Analytics program · **Tools:** Excel (date arithmetic, `AVERAGE`, `STDEV`, PivotTables with "% of column total", bar chart) · **Status:** Completed, including the optional LevelUp section

> The scenario and dataset were provided by the GCA program. This is a learning exercise, not work performed for or with DoorDash.

## Business question

How long do deliveries take, how do order volume, delivery time and order value differ between markets, and which cuisines should DoorDash prioritize in each market?

## Data

50,036 orders placed between 1 and 7 February 2015 in six US markets, with order and delivery timestamps, store category, item counts, subtotal, and the number of on-shift and busy dashers. Some fields have blanks (for example 1,195 orders have no store category). The dataset belongs to the GCA program and is not redistributed here; aggregated results are in [`results/`](results/).

## Approach

1. **Delivery time in minutes:** `(delivery_at - created_at) * 1440` for every order.
2. **Summary statistics:** mean and standard deviation of delivery time.
3. **Market PivotTable:** order count, average delivery time and average subtotal by market.
4. **Cuisine PivotTable:** orders by store category, sorted descending, then split by market and shown as a percentage of each market's orders.
5. **LevelUp:** average delivery time by cuisine, sorted, with a horizontal bar chart and the slowest cuisine highlighted.

## Results

**Delivery time.** Orders took **49.9 minutes** on average, with a standard deviation of **21.6 minutes**. That spread is large relative to the mean: some customers get their food quickly while others wait much longer, so delivery times are not very predictable.

**Markets.**

| Market | Orders | Avg. delivery time (min) | Avg. subtotal |
|---|---:|---:|---:|
| New York City | 14,343 | 47.5 | 26.38 |
| Chicago | 11,785 | 49.0 | 28.87 |
| San Francisco | 9,310 | 55.0 | 27.23 |
| Los Angeles | 5,924 | 50.8 | 25.52 |
| Boston | 4,729 | 48.1 | 24.45 |
| Seattle | 3,945 | 49.7 | 24.70 |

![Market summary](figures/market_summary.png)

New York City has both the most orders and the fastest average delivery; Chicago has the highest average order value; San Francisco is the slowest market.

**Cuisines.** American is the most-ordered category overall, and it is also the top category within 3 of the 6 markets (Boston, Los Angeles, San Francisco). Share of each market's orders for the most common cuisines (from the PivotTable; percentages include orders with no category in the denominator):

| Cuisine | Boston | Chicago | Los Angeles | New York City | San Francisco | Seattle |
|---|---:|---:|---:|---:|---:|---:|
| American | **14.0%** | 5.0% | **12.0%** | 10.2% | **13.8%** | 6.3% |
| Mexican | 5.5% | 6.9% | 10.9% | **12.3%** | 6.4% | **8.3%** |
| Pizza | 6.9% | **8.2%** | 8.5% | 8.6% | 10.7% | 8.2% |
| Sandwich | 3.9% | 3.9% | 4.1% | 6.6% | 4.4% | 7.4% |
| Chinese | 7.3% | 6.2% | 4.5% | 3.6% | 3.8% | 4.8% |
| Japanese | 4.0% | 5.4% | 4.3% | 2.8% | 7.0% | 5.3% |
| Thai | 3.1% | 4.7% | 2.7% | 3.4% | 2.6% | 6.4% |

Bold marks the top category in each market. In Boston, 7.25% of orders are from Chinese restaurants, and Seattle has the highest share of sandwich orders of any market.

**Slowest cuisines (LevelUp).** Spanish restaurants had the longest average delivery time (66.3 minutes), followed by tapas (61.8) and Moroccan (60.2). Most of the slowest categories have very few orders, so among high-volume categories Japanese (55.4 minutes over 2,340 orders) is the more useful target.

![Longest delivery by cuisine](figures/longest_delivery_by_cuisine.png)

## Recommendations

1. **Feature Mexican and pizza restaurants in New York City and Los Angeles.** Mexican is the top category in New York City (12.3%) and the second in Los Angeles (10.9%, after American at 12.0%), with pizza in the top three in both.
2. **Promote Asian cuisines on the West Coast.** Japanese accounts for 7.0% of orders in San Francisco and 5.3% in Seattle, and Seattle has the highest Thai share (6.4%).
3. **Promote sandwich shops in Seattle and American food in Boston.** Seattle has the highest sandwich share of all markets (7.4%, its third-largest category), and American is Boston's top category at 14.0%.
4. **Delivery operations.** Keep enough dashers on shift at peak times in high-volume New York City, and look at routing and dasher incentives in San Francisco, the slowest market.

*Correction to the original workbook answers:* the submitted text described Mexican as the top category in Los Angeles and sandwiches as Seattle's most popular cuisine. The PivotTable shows Mexican is second in Los Angeles and sandwiches third in Seattle, so the recommendations above are worded to match the data.

## Limitations

* One week of data (February 2015), so no seasonality.
* Delivery time has extreme outliers (maximum 950 minutes; 45 orders over 3 hours) that were not removed and raise the mean and standard deviation; a median would be more robust.
* Cuisine averages for categories with very few orders are unreliable.
* Order counts are a proxy for demand; there is no data on customer satisfaction or revenue to DoorDash.

## Files

| Path | Contents |
|---|---|
| `figures/market_summary.png`, `figures/longest_delivery_by_cuisine.png` | Re-plotted from the workbook data |
| `results/market_summary.csv` | Orders, average delivery time and subtotal by market |
| `results/top10_cuisine_share_by_market.csv` | Share of each market's orders for the 10 most common cuisines |
| `results/avg_delivery_time_by_cuisine.csv` | Average delivery time and order count for every cuisine |
| `doordash_delivery_analysis_summary.xlsx` | Standalone Excel summary: the aggregated results above as formatted tables, with formulas (rates, shares, tests) and native Excel charts. No row-level data |

**Chart provenance.** Images in `figures/` were regenerated in Python (matplotlib) from the values in my original workbook; they are not exports of the original Excel charts. The original workbook and dataset are not published (see the portfolio's data availability statement).

[Back to portfolio](../README.md)
