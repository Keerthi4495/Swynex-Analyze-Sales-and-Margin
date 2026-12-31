# Retail Sales Analysis

## Project Overview
This project analyzes retail sales data to understand sales performance, gross profit, and sales trends across different months, regions, and product categories.

## Tools Used
- Microsoft Excel / WPS Spreadsheet
- Pivot Tables
- Excel Charts
- GitHub

## Dataset
The project uses retail sales transaction data containing:
- Order ID
- Date
- Region
- Category
- Quantity
- Unit Price
- Unit Cost
- Returned

## Data Cleaning Steps
1. Checked and removed duplicate records.
2. Identified missing Unit Price values and documented quarantined records.
3. Checked invalid dates and data constraints.
4. Standardized category names by removing extra spaces and inconsistent capitalization.
5. Created calculated columns for Net Sales, Cost, Gross Profit, and Margin Percentage.
6. Created a Month column for monthly analysis.

## Calculations
- Net Sales = Quantity × Unit Price (excluding returned records)
- Cost = Quantity × Unit Cost (excluding returned records)
- Gross Profit = Net Sales − Cost
- Margin Percentage = (Gross Profit / Net Sales) × 100

## Analysis and Dashboard
The analysis includes:
- Monthly Sales and Gross Profit
- Region-wise Sales and Gross Profit
- Category-wise Sales
- Dashboard visualizations using column, bar, and doughnut charts

## Key Findings
- West region recorded the highest net sales of ₹202,200.
- West region recorded the highest gross profit of ₹69,206.94.
- The return rate was 8% (40 returned records out of 500).

## Validation
Six validation checks (T01–T06) were documented:
- T01: Duplicate count = 0
- T02: 7 missing Unit Price records quarantined
- T03: Constraint violations = 0
- T04: Category standardization passed
- T05: Total sales calculations checked
- T06: Final dataset validation = 490 rows and 9 columns

## Assumptions and Limitations
- Returned records are excluded from Net Sales and Cost calculations.
- Missing Unit Price values are not assumed to be zero.
- Invalid dates are not used for month-wise analysis.
- The analysis is based on the available dataset and its recorded values.

## Files Included
- Retail_Sales_Analysis.xlsx – Final analysis workbook and dashboard
- retail-sales-raw.xlsx – Original dataset
- data-dictionary.csv – Dataset column descriptions
- validation-template.csv – Validation results

## Conclusion
This project demonstrates data cleaning, validation, calculation, analysis, and dashboard creation using spreadsheet tools.
