# Domestic aviation traffic in India

This project explores how passenger traffic varies by city pair and month, how closely the two directions match, and how passenger volumes relate to freight.

## Files and source

- [city.csv](city.csv) is the original monthly passenger, freight and mail dataset from [Vonter’s India Aviation Traffic repository](https://github.com/Vonter/india-aviation-traffic/blob/main/aggregated/domestic/city.csv). The local copy has 68,394 rows and 10 columns.
- [aviation_traffic_eda.ipynb](aviation_traffic_eda.ipynb) contains the analysis, charts, ten observations and validation checks.
- [processed_city.csv](processed_city.csv) contains 68,362 rows and 21 columns, one row per normalized city pair and month.

## How to run

Keep the notebook and original CSV together. From that folder, run the following commands in a Python environment.

```bash
python -m pip install jupyterlab pandas numpy "matplotlib>=3.10" seaborn
python -m jupyterlab
```

Open the notebook and select **Run → Run All Cells**. The final code cell writes or replaces `processed_city.csv`. Use the included input file to reproduce the reported figures.

## Method

The notebook checks missing values, duplicate keys, invalid records and outliers. It trims city names, puts each pair in alphabetical order and swaps the directional measurements accordingly. It excludes one same-city record and sums differing reports for the same pair and month, consolidating 31 extra rows. This assumes the reports are additive. Missing freight and mail remain unknown.

Charts and summary statistics compare distributions, monthly trends, routes and correlations. The 11 new features include a date, quarter, route identifier, passenger total, directional difference and balance, freight and mail totals, traffic band, and monthly rank and share.

## Key findings

- Delhi–Mumbai led with 61.5 million reported passenger movements. The top ten routes accounted for 22% of the total.
- Traffic fell 56.3% from 2019 to 2020. Among years with all 12 months reported, 2025 led with 166.9 million movements.
- The median route-month had 5,868.5 movements, well below the mean of 20,916.

The years 2015, 2021, 2024 and 2026 have incomplete coverage. Passenger counts measure movements, so one person may be counted more than once.
