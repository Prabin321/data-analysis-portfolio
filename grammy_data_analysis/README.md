# Grammy.com Website Performance Analysis

**Type:** Training project, Global Career Accelerator (GCA) Data Analytics program · **Tools:** Excel (line chart, PivotTables, `XLOOKUP`, `SUMIFS`, `AVERAGEIFS`), online A/B significance calculator, ChatGPT for drafting · **Status:** Completed, including the optional LevelUp A/B test

> The scenario and data were provided by the GCA program. This is a learning exercise, not work performed for or with the Recording Academy.

## Business question

On 1 February 2022 the Recording Academy split its website into Grammy.com (Grammys content only) and RecordingAcademy.com. Did the split improve user engagement?

## Data

* **Grammy.com daily web analytics**, January 2017 to May 2023 (2,342 days): visitors, pageviews, sessions, bounced sessions, average session duration, and event type (award ceremony or regular day), plus a separate table of daily mobile visitors.
* **RecordingAcademy.com daily web analytics** after the split (485 days).
* **LevelUp A/B test:** 7,896 visitors randomly shown the old combined site (control) or one of the new split sites (test), and whether they clicked the homepage call-to-action "Click here to watch highlights from the 64th GRAMMY Awards!".

The data belongs to the GCA program and is not redistributed here; aggregated results are in [`results/`](results/).

## Approach

1. Line chart of daily Grammy.com visitors to find when and why traffic spikes.
2. PivotTable of average daily visitors on award-ceremony days vs. regular days.
3. A `website_content` column labelling each day "Grammys" (on or after 1 Feb 2022) or "Grammys + TRA" (before), so pre- and post-split metrics can be separated.
4. Engagement KPIs per site and period: pages per session (pageviews / sessions), bounce rate (bounced sessions / sessions), average time on site (mean of average session duration).
5. `XLOOKUP` of mobile visitors by date (0 when missing) and the mobile share of visitors.
6. A business memo drafted with ChatGPT, reviewed, and rewritten.
7. LevelUp: hypotheses, PivotTable and significance test for the CTA experiment.

## Results

### Traffic is event-driven

![Daily visitors](figures/daily_visitors.png)

Each year's largest spike is the Grammy Awards ceremony (late January or early February, moved to March 2021 and April 2022 because of COVID-19), with smaller spikes around nomination announcements late in the year. The highest single day is in 2021, about 3.3 million visitors. On award-ceremony days Grammy.com averaged **1,389,590 visitors**, against **32,388** on regular days, about 1.36 million more.

### Engagement before and after the split

| Site and period | Pages per session | Bounce rate | Avg. time on site |
|---|---:|---:|---:|
| Grammy.com + Recording Academy, before split | 1.86 | 41.6% | 102.9 s |
| Grammy.com, after split | 2.25 | 40.2% | 83.0 s |
| RecordingAcademy.com, after split | 2.78 | 33.7% | 128.5 s |

![Engagement KPIs](figures/engagement_kpis.png)

Both new sites have more pages per session than the combined site had. RecordingAcademy.com also has the lowest bounce rate and the longest visits, while Grammy.com visits got shorter, which fits event-driven, task-focused visits (results, winners, performances).

### Mobile

In the post-split Grammy.com period, **73.7%** of visitors came from mobile devices, so mobile page speed and navigation matter for bounce rate and time on site.

### LevelUp: CTA A/B test

| Group | Visitors | CTA clicks | Click rate |
|---|---:|---:|---:|
| Control (combined site) | 3,797 | 119 | 3.13% |
| Test (split sites) | 4,099 | 158 | 3.85% |

The test group's click rate was **23% higher** (relative), and the online calculator reported 96% confidence. That figure is one-sided: a two-proportion z-test on the same counts gives z = 1.74, one-sided p = 0.041 and two-sided p = 0.082. So the evidence for an improvement is suggestive but not conclusive at the conventional two-sided 5% level.

## Recommendation (from the final memo)

Keep the two sites separate: after the split each site has more pages per session than the combined site had, and RecordingAcademy.com has longer, less bouncy visits, which suggests each audience finds more relevant content. Grammy.com should be optimized for short, event-driven, mostly mobile visits (fast pages, clear navigation to winners, highlights and performances), and the CTA experiment should be repeated with a larger sample to confirm the click-rate lift.

## Limitations

* The before/after comparison is observational: the post-split period also differs in time (2022-2023 vs. 2017-2022) and in the events it contains, so the change cannot be attributed to the split alone.
* Average time on site is the plain mean of daily averages, not weighted by sessions.
* The mobile share is computed for the post-split Grammy.com period only, because the mobile table covers those dates.
* ChatGPT's first memo draft needed corrections and reframing, and the memo text was revised by hand.

## Files

| Path | Contents |
|---|---|
| `figures/daily_visitors.png`, `figures/engagement_kpis.png` | Re-plotted from the workbook data and results |
| `results/engagement_kpis.csv`, `results/cta_ab_test_summary.csv` | The KPI and A/B test tables above |
| `analysis/*.png` | Screenshots from the original workbook (charts, PivotTables, written findings, memo) |
| `grammy_data_analysis_summary.xlsx` | Standalone Excel summary: the aggregated results above as formatted tables, with formulas (rates, shares, tests) and native Excel charts. No row-level data |

**Chart provenance.** Images in `figures/` were regenerated in Python (matplotlib) from the values in my original workbook; they are not exports of the original Excel charts. Images in `analysis/` are screenshots taken directly from the original Excel workbook. The original workbook and dataset are not published (see the portfolio's data availability statement).

[Back to portfolio](../README.md)
