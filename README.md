# Voter Registration and Turnout Data Brief (U.S. and Arizona, 2020 vs 2024)

An Excel analysis of U.S. Census Bureau data comparing voter registration and turnout across racial and ethnic groups, nationally and in Arizona, with a one-page brief of the findings.

## Files

| File | What it is |
|---|---|
| `csrd_voting_brief.xlsx` | Workbook: raw Census tables, cleaned data, analysis, interactive dashboard, build steps |
| `Voting_Data_Brief.pdf` | One-page brief: key findings, chart, program idea, limitations |
| `chart.png` | Chart used in the brief |

## Key findings (citizens age 18+, 2024)

- **U.S.:** 73.6% registered, 65.3% voted (down 1.5 points from 66.8% in 2020).
- **Arizona:** 69.0% registered, 61.7% voted (margin of error about ±3 points).
- **Largest gap:** Hispanic citizens: 50.6% voted nationally and 48.8% in Arizona.
- **Most of the gap starts at registration:** once registered, about 9 in 10 citizens voted.

## Workbook

| Sheet | Contents |
|---|---|
| About | Purpose, source links, definitions, limitations |
| Dashboard | Area dropdown (United States / Arizona), summary figures, 3 charts |
| Analysis | 2020 vs 2024 change, gaps from the overall rate, share of registered who voted, accuracy checks |
| Clean | Excel Table (`tblVoting`), 20 rows linked by formula to the raw cells, margin-of-error flag |
| Raw_2024 / Raw_2020 | Original Census tables, unedited |
| Steps | How the workbook was built |

## Data cleaning

- 2020 table lists each state name only once; rows below it are blank
- Group labels differ between years ("Hispanic (any race)" vs "Hispanic (of any race)")
- Header rows sit in different places in each file
- 2020 uses "B" when a group is too small to report

Every cleaned value points to its exact source cell, and each percentage is re-checked against the published counts (all 20 rows pass).

## Data source

U.S. Census Bureau, Current Population Survey, Voting and Registration Supplement, Table 4b:
- [November 2024 tables](https://www.census.gov/data/tables/time-series/demo/voting-and-registration/p20-590.html)
- [November 2020 tables](https://www.census.gov/data/tables/time-series/demo/voting-and-registration/p20-585.html)

## Limitations

Self-reported survey estimates usually run higher than official vote counts. State-level estimates for smaller groups (Black and Asian residents in Arizona) have margins of error above ±11 points.

## Tools

Microsoft Excel: Tables, SUMIFS, Data Validation dropdown, conditional formatting, charts.
