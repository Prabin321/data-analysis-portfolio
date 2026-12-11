# H&M Email Subject Line A/B Test

**Type:** Training project, Global Career Accelerator (GCA) Data Analytics program · **Tools:** Excel (PivotTables, formulas), online A/B test calculators · **Status:** Completed

> The business scenario and dataset were provided by the GCA program. This is a learning exercise, not work performed for or with H&M.

## Business question

For a seasonal promotion, H&M's marketing team sent two versions of the same promotional email that differed only in the subject line. Did adding urgency to the subject line increase the email open rate?

| Group | Subject line |
|---|---|
| Control | 20% off + free shipping |
| Test | Your last chance to score 20% off + free shipping |

## Data

9,437 email records with three fields: `group` (control / test), `subject line` (derived in Excel from the group with an `IF` formula) and `opened` (1 = opened, 0 = not opened). The dataset belongs to the GCA program and is not redistributed here; [`results/ab_test_summary.csv`](results/ab_test_summary.csv) holds the aggregated counts used below.

## Approach

1. **Hypotheses.** H0: the new subject line has the same open rate as the original. H1: the new subject line increases the open rate (one-sided).
2. **Test design.** With a historical open rate of 18% and a target of 20%, the minimum detectable effect is about **11%** (relative), and a sample size calculator gave a required total sample of about **9,300 emails**. The collected sample (9,437) meets that.
3. **Aggregation.** A PivotTable counts emails sent and opened per group.
4. **Significance.** The open rates were compared with an online A/B significance calculator.

## Results

| Group | Emails sent | Opened | Open rate |
|---|---:|---:|---:|
| Control | 4,764 | 836 | 17.55% |
| Test | 4,673 | 894 | 19.13% |

![Open rate by group](figures/open_rate_by_group.png)

* The test subject line had a **1.58 percentage point higher open rate**, a **9.0% relative lift**.
* The calculator reported the difference as significant at about 98% confidence. A two-proportion z-test on the same counts agrees: z = 1.99, one-sided p = 0.023 (two-sided p = 0.047), so the result is significant at the 5% level either way.
* The groups differ in size by 91 emails, and the test group recorded 58 more opens.

PivotTable built in the workbook:

![PivotTable](analysis/pivot_table.png)

## Recommendation

Use the urgency subject line for this kind of promotional email, since it raised opens with statistical support. Opens are only the first step, so before treating it as a revenue win I would track click-through rate, conversion rate, revenue per email sent and average order value: a subject line that wins opens but loses purchases is not an improvement.

## Limitations and risks

* **Type I error:** rejecting H0 risks a false positive, i.e. the lift is due to chance.
* **Confounders discussed in the workbook:** send timing (weekday vs. weekend, holidays) and differences in audience segments. Both are mitigated by sending both variants at the same time to randomly assigned recipients over a full business cycle.
* Only one metric (open rate) was available; nothing in the data shows the effect on sales.

## Files

| Path | Contents |
|---|---|
| `figures/open_rate_by_group.png` | Open rate per group, re-plotted from the workbook's PivotTable values |
| `analysis/pivot_table.png` | Screenshot of the PivotTable in the original workbook |
| `results/ab_test_summary.csv` | Emails sent, opened and open rate per group |
| `hm_ab_testing_summary.xlsx` | Standalone Excel summary: the aggregated results above as formatted tables, with formulas (rates, shares, tests) and native Excel charts. No row-level data |

**Chart provenance.** Images in `figures/` were regenerated in Python (matplotlib) from the values in my original workbook; they are not exports of the original Excel charts. Images in `analysis/` are screenshots taken directly from the original Excel workbook. The original workbook and dataset are not published (see the portfolio's data availability statement).

[Back to portfolio](../README.md)
