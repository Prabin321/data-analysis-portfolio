# YouTube Trending Videos Analysis

**Type:** Training project, Global Career Accelerator (GCA) Data Analytics program · **Tools:** Excel (structured tables, `ROWS`, `SUM`, `AVERAGE`, sorting and filtering, PivotTables) · **Status:** Completed, including the optional LevelUp section

> The dataset and scenario were provided by the GCA program as a learning exercise. It is not work performed for YouTube or a client.

## Business question

What does a typical trending video look like, how do views differ by category, and when should a view count such as 2 million be considered exceptional?

## Data

6,351 trending videos (one row per video) that trended between 14 November 2017 and 14 June 2018, with 15 columns: identifiers, dates, title, channel, category, tags, views, likes, dislikes, comment count, and three True/False flags (`comments_disabled`, `ratings_disabled`, `video_error_or_removed`). The dataset belongs to the GCA program and is not redistributed here; the category summary is in [`results/category_summary.csv`](results/category_summary.csv).

## Approach

1. **Understanding the columns.** I classified the 15 columns as 7 numeric, 5 text and 3 boolean. Some numeric-looking columns are not quantities: `trending_date` and `publish_time` are dates, and `category_id` is a code, so summing or averaging them is meaningless.
2. **Key metrics** with structured-table formulas, and **sorting and filtering** to answer targeted questions.
3. **A PivotTable** of video count and average views by category, used to judge whether 2 million views is exceptional.
4. **Recommendations and further data**, developed with ChatGPT as a brainstorming partner and checked against the category table.

## Results

| Question | Answer |
|---|---:|
| Videos in the dataset | 6,351 |
| Total likes across all videos | 352,957,165 |
| Average views per trending video | 1,962,117 |
| Videos published before 2010 | 9 |
| Most-viewed video outside Music and Entertainment | "To Our Daughter" |
| Gaming videos with more than 10 million views | 5 |
| Nonprofits & Activism videos above the overall average views | 2 |

![Average views by category](figures/avg_views_by_category.png)

**Is 2 million views exceptional?** It depends on the category. In Education, News & Politics, Howto & Style, Science & Technology, Comedy, Sports and People & Blogs, 2 million is well above the category average, so it stands out. In Music (average 6.03M), Film & Animation (2.55M) and Gaming (2.33M) it is below the category average: good, but not exceptional. Context such as channel size and how long the video has been online also matters, so a fair definition compares a video with its own category and channel rather than a single cut-off.

## Recommendations

These are hypotheses for a content strategy, not results measured in this dataset (it has no watch-time, retention or click-through data):

* Compare performance within a category, and favour categories where standing out against the category average is realistic.
* Focus on early engagement in the first 24-48 hours, strong titles and thumbnails, and publishing when the audience is active.
* To explain trending properly, collect watch time and audience retention, click-through rate from impressions, shares and comment sentiment, upload timing, video length and channel size, and normalize results by category or channel size.

## Limitations

* Only videos that did trend are included, so the data cannot say what makes a video trend versus not trend.
* Averages are pulled up by a few very large videos; medians by category would be a useful addition.
* Views are a snapshot at trending time, not lifetime totals.

## Files

| Path | Contents |
|---|---|
| `figures/avg_views_by_category.png` | Average views by category, re-plotted from the workbook's PivotTable |
| `results/category_summary.csv` | Video count and average views per category |
| `analysis/*.png` | Screenshots from the original workbook (data summary, category table, written answers) |
| `youtube_trending_analysis_summary.xlsx` | Standalone Excel summary: the aggregated results above as formatted tables, with formulas (rates, shares, tests) and native Excel charts. No row-level data |

**Chart provenance.** Images in `figures/` were regenerated in Python (matplotlib) from the values in my original workbook; they are not exports of the original Excel charts. Images in `analysis/` are screenshots taken directly from the original Excel workbook. The original workbook and dataset are not published (see the portfolio's data availability statement).

[Back to portfolio](../README.md)
