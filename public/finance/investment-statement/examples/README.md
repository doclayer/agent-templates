# Investment Statement Examples

This directory contains examples for the Investment Statement agent template. The agent extracts data from brokerage statements, investment account statements, and retirement account statements, capturing holdings, transactions, and account values.

## Expected Output Fields

The JSON output should include the following sections:

- `document_type`: Always "investment_statement"
- `statement_type`: Type of account (brokerage, ira, 401k, 529, trust)
- `statement_date`: Statement date (YYYY-MM-DD)
- `statement_period`: Start and end dates of statement period
- `account_info`: Account details (institution, account number, type, holder)
- `account_summary`: Beginning/ending values, net change, cash balance
- `activity_summary`: Deposits, withdrawals, dividends, interest, capital gains, fees
- `holdings`: List of securities with symbol, name, quantity, price, market value, cost basis, unrealized gain/loss
- `asset_allocation`: Breakdown by asset class (stocks, bonds, cash, alternatives)
- `transactions`: Transaction history with date, type, symbol, quantity, price, amount
- `dividends_interest`: Dividend and interest income detail
- `fees_charges`: Account fees and charges
- `retirement_specific`: For retirement accounts - contributions, RMD info
- `tax_information`: Tax-related data (qualified dividends, capital gains)
- `validation`: Data quality flags

## Formatting Guidelines

- Use ISO 8601 format for dates (YYYY-MM-DD)
- Include currency symbols in amounts (e.g., "$10,500.00")
- Mask sensitive account numbers (e.g., "XXXX-1234")
- Express percentages with "%" symbol
- Use positive amounts for gains, negative for losses

## Example Coverage

The examples cover:
1. **Individual brokerage account**: Standard taxable investment account with diverse holdings
2. **Retirement account (IRA)**: Traditional IRA with retirement-specific fields and RMD information

## Common Pitfalls

- Ensure holdings sum to total account value
- Verify transaction amounts match activity summary
- Check that unrealized gains/losses calculate correctly from cost basis
- Confirm asset allocation percentages sum to 100%
