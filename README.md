# Project4_Forecasting.md
"Advanced Logistics &amp; Revenue Audit of 77k+ records. Implemented CTEs and Window Functions in BigQuery to identify $1.6M in profit-at-risk and forecast sales velocity."

## Project 4: Sales Growth & Velocity Analysis

**Business Objective:** Identify high-growth product categories to optimize inventory and marketing spend.

```sql
/* Project 4: Monthly Sales Growth & Performance Analysis */
WITH monthly_sales AS (
  SELECT 
    -- Handling the specific date column name found in the schema
    DATE_TRUNC(EXTRACT(DATE FROM `order date _DateOrders_`), MONTH) AS sales_month,
    `Category Name`,
    SUM(Sales) AS total_monthly_sales
  FROM `my-project-0209-483609.Supply_Chain_Audit.audit_raw`
  WHERE `Order Status` != 'CANCELED'
  GROUP BY 1, 2
)

SELECT 
  sales_month,
  `Category Name`,
  total_monthly_sales,
  -- Window Function: Compares current month to the previous one
  LAG(total_monthly_sales) OVER (PARTITION BY `Category Name` ORDER BY sales_month) AS prev_month_sales,
  -- Calculating Growth Percentage and handling division by zero
  ROUND(
    ((total_monthly_sales - LAG(total_monthly_sales) OVER (PARTITION BY `Category Name` ORDER BY sales_month)) 
    / NULLIF(LAG(total_monthly_sales) OVER (PARTITION BY `Category Name` ORDER BY sales_month), 0)) * 100, 
  2) AS mom_growth_pct
FROM monthly_sales
ORDER BY sales_month DESC, mom_growth_pct DESC;
'''
