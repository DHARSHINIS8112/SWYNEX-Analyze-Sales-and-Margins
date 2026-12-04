
# SWYNEX Technologies - Analyze Sales and Margins

## Project Overview
This project analyzes retail sales transactions from January to May 2026.
It evaluates net sales, gross profit, gross margin, and return rates
across months, product categories, and regions.

## Objectives
- Calculate net sales and gross profit.
- Analyze monthly business performance.
- Compare category-wise and regional profitability.
- Identify return-rate patterns.
- Validate calculations and data quality.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Excel
- OpenPyXL

## Project Workflow
1. Loaded the cleaned Task 1 transaction dataset.
2. Checked records, columns, data types, and missing values.
3. Converted transaction dates and created monthly groups.
4. Standardized category and region names.
5. Calculated net sales, cost, gross profit, and margin.
6. Prepared monthly, category, regional, and combined summaries.
7. Reconciled summary totals with overall KPIs.
8. Executed three validation test cases.
9. Exported the analysis workbook and findings report.

## KPI Definitions

Net Sales = Quantity x Unit Price for non-returned transactions.

Total Cost = Quantity x Unit Cost for non-returned transactions.

Gross Profit = Net Sales - Total Cost.

Gross Margin % = (Gross Profit / Net Sales) x 100.

Return Rate % = (Returned Transactions / All Valid Transactions) x 100.

## Assumptions
- The cleaned Task 1 dataset is used as the analysis input.
- Returned transactions are excluded from sales and cost calculations.
- Returned transactions remain included in the return-rate denominator.
- Returned transactions have no gross margin percentage because net sales are zero.
- Category and region labels are standardized before grouping.
- The analysis covers January to May 2026.

## Validation
Three test cases were completed:
- T01: Normal input - PASS
- T02: Missing or empty input - PASS
- T03: Constraint violation - PASS

All five summary levels reconciled with overall net sales and gross profit.

## Limitations
- The analysis uses a simulated retail practice dataset.
- The dataset covers only five months.
- No customer-level or product-level root-cause analysis was performed.
- Findings describe the available data and do not establish causal relationships.

## Main Deliverables
- SWYNEX_Sales_Margin_Analysis.xlsx
- Validation_Results.csv
- Business_Findings_Report.md
- SWYNEX_Sales_Margin_Analysis.ipynb

## Final KPIs
- Transactions: 483
- Returned Transactions: 39
- Net Sales: 699,180.00
- Total Cost: 454,517.12
- Gross Profit: 244,662.88
- Gross Margin: 34.99%
- Return Rate: 8.07%
