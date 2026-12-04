# SWYNEX – Analyze Sales and Margins

## Project Overview
This project was completed as part of the SWYNEX Technologies Data Analyst Internship – Task 2.

The objective is to analyze retail sales transactions, calculate key profitability metrics, and identify business trends across months, product categories, and regions.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook
- Microsoft Excel

## Project Objectives
- Calculate Net Sales and Gross Profit.
- Analyze monthly sales and profitability.
- Compare performance across product categories.
- Evaluate regional sales performance.
- Calculate Gross Margin and Return Rate.
- Validate data quality and business calculations.

## Key Business Metrics

| KPI | Result |
|---|---:|
| Total Transactions | 483 |
| Returned Transactions | 39 |
| Net Sales | 699,180.00 |
| Total Cost | 454,517.12 |
| Gross Profit | 244,662.88 |
| Gross Margin | 34.99% |
| Return Rate | 8.07% |

## Key Findings
- March recorded the highest monthly net sales.
- May generated the highest monthly gross profit.
- Home category achieved the highest category-level gross profit.
- Electronics had the highest category return rate.
- West recorded the highest regional net sales.
- North achieved the highest regional gross margin.

## Project Structure
- `Input/` – Raw and cleaned datasets and data dictionary.
- `Output/` – Excel analysis workbook and validation results.
- `Validation/` – Validation evidence and results.
- `Evidence/` – Project screenshots.
- `Documentation/` – README and business findings report.
- `Notebook/` – Jupyter Notebook containing the analysis.

## Validation
Three test cases were performed:
- T01 – Normal input validation.
- T02 – Empty input validation.
- T03 – Constraint violation validation.

All three test cases passed.

## Business Recommendations
- Investigate the higher return rate in Electronics.
- Monitor South region returns.
- Maintain the strong profitability of the Home category.
- Review March's lower gross margin compared with other months.

## Assumptions and Limitations
- Returned transactions are excluded from net sales and cost calculations.
- Valid returned transactions are included in the return-rate calculation.
- The analysis covers January to May 2026.
- The dataset is simulated and findings should be interpreted within that context.

## Author
**Dharshini S**  
MCA Graduate | Aspiring Data Analyst

**Project:** SWYNEX Technologies – Data Analyst Internship
