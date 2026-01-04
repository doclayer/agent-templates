# EU Mortgage Document Extraction - Examples

## Overview

EU mortgage documents follow the Mortgage Credit Directive (MCD) 2014/17/EU, which standardizes pre-contractual information across member states through the European Standardised Information Sheet (ESIS).

## Examples

### Example 001 - German ESIS (Apartment Purchase)
- **Country**: Germany (DE)
- **Language**: English
- **Loan Amount**: EUR 420,000
- **Interest Type**: Mixed (10-year fixed, then variable)
- **Security**: Grundschuld (German land charge)
- **Notable Features**:
  - Beleihungswert (lending value) calculation
  - Fixed period with EURIBOR-based variable rate after
  - Annual special repayment option (Sondertilgung)
  - Vorfaelligkeitsentschaedigung calculation

### Example 002 - French ESIS (Apartment Purchase)
- **Country**: France (FR)
- **Language**: French
- **Loan Amount**: EUR 280,000
- **Interest Type**: Fixed for full term (20 years)
- **Security**: Caution Credit Logement (bank guarantee)
- **Notable Features**:
  - Caution bancaire instead of traditional mortgage
  - Assurance emprunteur (credit insurance) required
  - Delegation d'assurance option (Lagarde law)
  - 10-day mandatory reflection period

## Key Fields

| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "eu_mortgage" | String |
| `document_subtype` | esis/loan_agreement/valuation/land_registry | String |
| `country` | ISO 3166-1 alpha-2 code | String (DE, FR, NL, etc.) |
| `aprc` | Annual Percentage Rate of Charge | Percentage |
| `term_months` | Loan duration in months | Integer |
| `repayment_type` | annuity/linear/interest_only/bullet | String |

## Country-Specific Mortgage Types

### Germany (DE)
| Type | Description |
|------|-------------|
| Grundschuld | Non-accessory land charge (most common) |
| Hypothek | Accessory mortgage |
| Beleihungswert | Conservative lending value (~70-80% market) |
| Bauspardarlehen | Building society loan |

### France (FR)
| Type | Description |
|------|-------------|
| Hypotheque | Traditional mortgage |
| PPD (Privilege de Preteur) | Lender's priority |
| Caution bancaire | Bank guarantee (Credit Logement) |
| PTZ | Zero-interest loan for first-time buyers |

### Netherlands (NL)
| Type | Description |
|------|-------------|
| NHG | National mortgage guarantee |
| Annuiteitenhypotheek | Annuity mortgage |
| Lineaire hypotheek | Linear repayment |

## APRC Calculation (EU Standard)

The Annual Percentage Rate of Charge includes:
- Nominal interest rate
- Arrangement/origination fees
- Required insurance premiums
- Valuation fees (if required by lender)
- Other mandatory costs

Standardized across EU per Directive 2014/17/EU.

## Validation Rules

1. ESIS must be provided before binding offer
2. APRC must be clearly displayed
3. Reflection/cooling-off period must be observed
4. Affordability assessment required
5. All mandatory disclosures must be present
