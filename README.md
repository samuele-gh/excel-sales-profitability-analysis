# Sales & Profitability Analysis (2011–2014)

Exploratory sales analysis using Microsoft Excel, focusing on regional performance, discount impact, customer profitability, inactivity-based churn risk, and seasonal sales trends.

## Tool

- Microsoft Excel

## Project Overview

This project analyzes **51,290 sales records** from 2011 to 2014. It uses data preparation, aggregation, and interactive visualizations to explore business performance and customer behavior.

The analysis covers:

- **Sales Performance:** Comparison of sales, profit, and average profit margins across markets and product categories.
- **Discount Impact:** Examination of average profit margins across different discount ranges.
- **Customer Profitability:** Ranking of the 15 most profitable customers and comparison of their sales and profit.
- **Customer Churn Risk:** Rule-based segmentation using the number of days since each customer's last order, as of January 1, 2015.
- **Sales Trends & Seasonality:** Quarterly sales trends, monthly growth rates, a three-month moving average, and sales variability.

## Key Findings

- **APAC** generated the highest sales revenue, although profitability varied significantly across markets.
- Average profit margin decreased as discounts increased, turning negative in the **30–40% discount range** for the overall dataset.
- High sales revenue did not always translate into high customer profitability.
- Customers classified as **Medium, Medium-High, or High Risk** represented approximately **13.7% of customers**, but contributed only **1.6% of total profit**.
- Quarterly sales increased from **$335,780 in Q1 2011** to **$1,481,189 in Q4 2014**. Monthly sales had a coefficient of variation of approximately **43%**.

## Analysis Preview

### Sales Performance Analysis
![Sales Performance](screenshots/sales_analysis.png)

### Discount Impact Analysis
![Discount Impact](screenshots/discount_impact.png)

### Customer Profitability
![Top 15 Most Profitable Customers](screenshots/customer_profitability.png)

### Customer Churn Risk Analysis
![Customer Risk Segmentation](screenshots/churn_risk.png)

### Sales Trends & Seasonality
![Sales Trends](screenshots/quarterly_sales_trend.png)
![Sales Trends](screenshots/seasonality.png)

## How to Explore

Download the Excel workbook from this repository and open it in **Microsoft Excel desktop** for full PivotTable, PivotChart, and filter functionality.

The workbook includes the original and cleaned datasets, followed by five analysis worksheets: `Sales Analysis`, `Discount Impact`, `Most Profitable Customers`, `Customer Churn Risk Analysis`, and `Sales Trends & Seasonality`.

Use the interactive filters to explore different segments, and review the notes on each worksheet for the interpretation of results.

## Limitations

This is a descriptive, course-based analysis rather than a study of a real business's operational decisions.

- Churn risk is a **rule-based inactivity classification**, not observed customer churn or a machine-learning prediction. The risk levels depend on predefined time thresholds and a fixed reference date.
- Average profit margin is calculated as the **mean of row-level profit margins** (`Profit / Sales`), which can differ from total profit divided by total sales.
- Discount patterns show an association with profitability, not proof of a causal relationship.
- The coefficient of variation measures sales dispersion; it does not, by itself, establish seasonality.

## Data Sources

- **Superstore sales dataset:** Included in the workbook as `DataSet - raw`.
