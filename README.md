# Canadian Retail Growth Analysis

For our Big Data 1 group project at Humber College, we used Statistics Canada retail trade data to assess where Canadian Tire could prioritize expansion. I took on the provincial analysis. My question was whether the largest markets were also the ones with the strongest recent growth.

## What I did

I used Spark SQL and PySpark in Databricks to compare the ten provinces by annual retail sales, market share, year-over-year growth, and compound annual growth from 2022 to 2025. I also compared January through May 2026 with the same months in 2025 and examined how much provincial retail activity the available metropolitan areas represented.

The group built the API ingestion and cleaning workflow that fed my analysis. I worked from the prepared views, filtered to unadjusted total retail trade, and kept the time periods consistent within each comparison.

## What I found

Ontario was the largest market at **$319.5 billion** in 2025 retail sales, about **38%** of the total across the ten provinces. Alberta was smaller at **$106.9 billion**, but its January–May sales grew **7.11%** from the same period in 2025, the highest rate among the ten provinces in the project snapshot. British Columbia led full-year 2025 growth at **6.43%**, then grew **1.31%** in the January–May comparison.

I would shortlist Alberta for closer review. Provincial retail sales can show where the market is growing. A store-level decision would also need local demand, competition, operating costs, and the company’s own performance data.

![Two horizontal bar charts compare 2025 retail sales and January–May sales growth across the ten provinces](assets/provincial-sales-and-growth.png)

## Review the analysis

- [Provincial summary CSV](provincial-summary.csv) contains the archived results. Sales are in billions of Canadian dollars. The growth and share columns are percentages.
- [Spark SQL and PySpark notebook](provincial-analysis.ipynb) contains my section of the group notebook. Its queries use views and tables from the course Databricks workspace. The CSV and chart can be reviewed without that workspace.
- [Statistics Canada table 20-10-0056-01](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=2010005601) is the public data source. The results here reflect the project snapshot through May 2026. Later releases may revise historical values.

This was a student team case study using market-wide sales data. The notebook excerpt shows my provincial analysis, and the chart was recreated from its saved results.
