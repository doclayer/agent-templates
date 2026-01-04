# Form 1008 Transmittal Summary - Examples

## Overview

The Transmittal Summary (Fannie Mae Form 1008) is used to transmit loan files to the secondary market (Fannie Mae/Freddie Mac). It summarizes key loan data for underwriting and investor delivery.

## Examples

### Example 001 - Purchase Transaction (Single Family)
- **Property Type**: Single Family Home
- **Transaction**: Purchase
- **Loan Amount**: $520,000
- **LTV**: 80%
- **Borrowers**: Married couple (co-borrowers)
- **Underwriting**: Desktop Underwriter (DU) - Approve/Eligible
- **Notable**: Standard conventional purchase with 20% down payment

### Example 002 - Rate/Term Refinance (Condo)
- **Property Type**: Condominium
- **Transaction**: Rate/Term Refinance
- **Loan Amount**: $380,000
- **LTV**: 72.38%
- **Borrowers**: Single borrower
- **Underwriting**: Loan Prospector (LP) - Accept/Eligible
- **Notable**: Refinance with lender credits, lower LTV

## Key Fields

| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "1008_transmittal" | String |
| `loan_type` | conventional/fha/va/usda | String |
| `loan_purpose` | purchase/cash_out_refi/rate_term_refi | String |
| `ltv` | Loan-to-Value ratio | Percentage |
| `housing_expense_ratio` | Front-end DTI | Percentage |
| `total_debt_ratio` | Back-end DTI | Percentage |
| `underwriting_method` | du/lp/manual | String |
| `du_lp_findings` | Automated underwriting result | String |

## Qualifying Ratio Guidelines (Conventional)

| Metric | Standard Limit | With Compensating Factors |
|--------|----------------|---------------------------|
| Front-end DTI | 28% | Up to 36% |
| Back-end DTI | 36% | Up to 45-50% |
| LTV (Primary) | Up to 97% | Varies by program |
| Credit Score | 620 minimum | 740+ for best pricing |

## Validation Rules

1. LTV must not exceed program limits
2. DTI ratios must be within guidelines (or have compensating factors)
3. Credit score must meet minimum requirements
4. All required conditions must be listed
5. Underwriting decision must be documented with case ID
