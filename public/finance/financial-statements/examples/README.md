# Financial Statements Extractor Examples

This directory contains examples for the Financial Statements Extractor agent template. The agent extracts structured data from balance sheets, income statements, cash flow statements, and statements of equity.

## Expected Output Fields

The JSON output should include the following sections:

### Document Metadata
- `document_type`: Type of financial statement
- `statement_type`: Specific statement type (balance_sheet, income_statement, etc.)
- `reporting_standard`: GAAP, IFRS, or Other
- `period_end`: End date of reporting period (ISO 8601)
- `period_type`: Annual, Quarterly, or Monthly
- `comparative_periods`: Whether prior period data is included

### Entity Information
- `company_name`: Legal name of the company
- `ticker_symbol`: Stock ticker if public
- `fiscal_year_end`: Month-Day of fiscal year end
- `reporting_currency`: Currency code (USD, EUR, etc.)

### Balance Sheet
- Assets (current and non-current)
- Liabilities (current and non-current)
- Stockholders' equity components
- Total assets, liabilities, and equity

### Income Statement
- Revenue and cost of revenue
- Gross profit
- Operating expenses and operating income
- Other income/expense
- Net income and EPS

### Cash Flow Statement
- Operating activities
- Investing activities
- Financing activities
- Net change in cash

### Key Metrics
- Profitability ratios (margins)
- Liquidity ratios (current ratio)
- Leverage ratios (debt-to-equity)

## Formatting Guidelines

- Dates: ISO 8601 format (YYYY-MM-DD)
- Currency amounts: Symbol with comma separators ($1,234,567.00)
- Percentages: Include % symbol (45.2%)
- Ratios: Decimal format (1.85)
- Negative values: Use parentheses for accounting format ($1,234)

## Example Coverage

The examples cover:
1. **001 - Annual Balance Sheet**: Complete balance sheet with all major line items
2. **002 - Quarterly Income Statement**: Q3 income statement with year-over-year comparison

## Validation Rules

- Total Assets = Total Liabilities + Total Equity
- Gross Profit = Revenue - Cost of Revenue
- Operating Income = Gross Profit - Operating Expenses
- Net Change in Cash = Operating + Investing + Financing activities
