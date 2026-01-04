# Financial KPIs Examples

This directory contains examples for the Financial KPIs agent template. The agent extracts and computes key financial performance indicators from income statements and financial reports.

## Expected Output Fields

The JSON output should include the following fields:

### Required Fields
- `period`: Reporting period (e.g., "Q3 2024", "FY 2024")
- `revenue`: Total revenue/net sales amount
- `ebitda`: Earnings Before Interest, Taxes, Depreciation, and Amortization
- `gross_margin`: Gross profit as percentage of revenue
- `net_margin`: Net income as percentage of revenue

### Optional Fields
- `cost_of_goods_sold`: Cost of goods sold / cost of revenue
- `gross_profit`: Revenue minus COGS
- `operating_expenses`: Total operating expenses
- `depreciation`: Depreciation and amortization expense
- `interest_expense`: Interest expense
- `net_income`: Net income / net profit
- `ebitda_margin`: EBITDA as percentage of revenue
- `operating_margin`: Operating income as percentage of revenue
- `revenue_growth`: Year-over-year revenue growth percentage

## Formatting Guidelines

- Use ISO 8601 format for dates (YYYY-MM-DD)
- Include currency symbols in amounts (e.g., "$2,500,000")
- Express margins and percentages with % symbol (e.g., "52%")
- Use comma separators for large numbers
- Round percentages to whole numbers or one decimal place

## Calculation Formulas

- **Gross Margin** = (Gross Profit / Revenue) x 100
- **EBITDA** = Operating Income + Depreciation + Amortization
- **EBITDA Margin** = (EBITDA / Revenue) x 100
- **Net Margin** = (Net Income / Revenue) x 100
- **Operating Margin** = (Operating Income / Revenue) x 100

## Example Coverage

The examples cover:
1. **001 - Standard quarterly report**: Clear income statement with all KPIs
2. **002 - Annual report with segments**: Complex financial statement with segment breakdown

## Common Pitfalls

- Verify that Gross Profit = Revenue - COGS
- Ensure EBITDA calculation is consistent
- Watch for different naming conventions (Net Sales vs Revenue, COGS vs Cost of Revenue)
- Handle both absolute values and pre-calculated percentages
