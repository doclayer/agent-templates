# Credit Report Extraction - Examples

## Overview

Tri-merge credit reports combine data from Equifax, Experian, and TransUnion bureaus. They are essential for mortgage underwriting to assess creditworthiness, calculate debt-to-income ratios, and identify liabilities.

## Examples

### Example 001 - Excellent Credit Profile
- **Credit Score**: 752 (Middle Score)
- **Credit History**: 15+ years
- **Derogatory Items**: None
- **Collections**: None
- **Notable Features**:
  - Existing mortgage in good standing
  - Low credit utilization (12%)
  - Clean payment history
  - Diverse credit mix

### Example 002 - Credit with Issues
- **Credit Score**: 681 (Middle Score)
- **Credit History**: 10 years
- **Derogatory Items**: 2 (recent late payment, collection)
- **Collections**: 1 ($450 in dispute)
- **Notable Features**:
  - Recent 30-day late payment
  - Higher credit utilization (38%)
  - Disputed collection account
  - First-time homebuyer (no mortgage history)

## Key Fields

| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "credit_report" | String |
| `report_type` | tri_merge/single_bureau | String |
| `representative_score` | Score used for underwriting | Integer |
| `total_monthly_liabilities` | Sum of all monthly payments | Decimal |
| `derogatory_accounts` | Count of negative items | Integer |
| `credit_utilization` | Revolving balance/limit | Percentage |

## Credit Score Requirements by Loan Type

| Loan Type | Minimum Score | Notes |
|-----------|---------------|-------|
| Conventional | 620 | 740+ for best pricing |
| FHA | 580 (3.5% down) | 500-579 requires 10% down |
| VA | No minimum | Lenders typically require 620+ |
| USDA | 640 | Program requirement |

## Representative Score Calculation

- **Single Borrower**: Middle of 3 scores
- **Co-Borrowers**: Lower of the two middle scores

## Underwriting Considerations

### Red Flags
- Recent late payments (within 12-24 months)
- Open collections (especially if undisputed)
- High credit utilization (>30%)
- Disputed accounts (may need resolution)
- Multiple recent inquiries

### Positive Indicators
- Long credit history
- Low utilization
- No derogatory items
- Mortgage payment history
- Stable employment on file

## Validation Rules

1. All three bureaus must report
2. SSN must match application
3. All scores must be available
4. Address should be consistent with application
5. Disputed accounts require letter of explanation
