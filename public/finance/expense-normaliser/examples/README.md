# Expense Normaliser Examples

This directory contains examples for the Expense Normaliser agent template. The agent categorizes expense items and normalizes currency and VAT/tax information.

## Expected Output Fields

The JSON output should include the following fields:

### Required Fields
- `document_type`: Type of expense document (expense_report, receipt, travel_expense)
- `date`: Transaction date in ISO 8601 format
- `vendor`: Merchant/vendor name
- `total`: Total amount including tax

### Transaction Details
- `description`: Description of goods/services
- `receipt_number`: Receipt or reference number
- `category`: Expense category (see standard categories)

### Amount Fields
- `amount`: Subtotal (pre-tax amount)
- `currency`: Currency code (USD, EUR, GBP, etc.)
- `vat`: Tax amount with rate if known (e.g., "$12.55 (10%)")
- `total`: Total amount including all taxes

### Travel-Specific Fields
- `employee`: Employee name
- `trip_purpose`: Business purpose of travel
- `flight_cost`: Airfare amount
- `hotel_cost`: Lodging amount
- `meals_cost`: Meals amount
- `taxi_cost`: Ground transportation amount
- `currencies`: Array of currencies used in multi-currency expenses

## Standard Expense Categories

- **Travel**: Airfare, Rail, Lodging, Car Rental, Parking, Mileage
- **Meals & Entertainment**: Business Meals, Client Entertainment, Team Events
- **Office & Supplies**: Office Supplies, Equipment, Software
- **Professional Services**: Consulting, Legal, Training, Conferences
- **Other**: Telecommunications, Utilities, Miscellaneous

## Formatting Guidelines

- Dates: ISO 8601 format (YYYY-MM-DD)
- Amounts: Currency symbol + comma separators ($1,234.56)
- Tax: Show amount and rate when available ($12.55 (10%))
- Multi-currency: Preserve original amounts, list all currencies

## Example Coverage

The examples cover:
1. **001 - Single receipt**: Standard expense receipt with VAT
2. **002 - Multi-currency travel**: International travel with multiple currencies

## Common Pitfalls

- Ensure dates are converted to ISO 8601 format
- Normalize vendor names to proper case
- Handle different tax naming (VAT, GST, Sales Tax)
- Preserve original currency for multi-currency expenses
