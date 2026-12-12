# Southern Company Grid Demand Data Pipeline
End-to end automated daily scheduled pipeline through GitHub Actions (Python → BigQuery → dbt → BigQuery) that feeds into Power BI Dashboards 

![daily-pipeline](https://github.com/ksampath0/energy-demand-pipeline/actions/workflows/daily.yml/badge.svg)

This is an automated scheduled daily pipeline measuring how accurate the Georgia grid operator forecasts
day-ahead electricity demand and determines when it is inaccurate.

The main question scope to be answered here: When grid operators (Southern Company) release their daily day-ahead demand forecast, how accurate is it, and if there are inaccuracies, can they be predicted? 

**Note on November 26th & December 3rd Failed Run: 
EIA's API went down on these days and the script is designed to keep trying, waiting of 1, 2, 4, 8, & 16 seconds in between (total of 5 attempts).
Luckily the code has accounted for these sorts of inconveniences and so it has a 2 day buffer '(OVERLAP_DAYS = 2)' so the next days run pulls the missing data with it into the raw data table.

The Actions workflow has 53 daily runs (from Oct 20th - Dec 12th), I disabled the workflow as a stopping point in the project as BigQuery free trail comes to an end :( 
