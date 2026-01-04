# Health Insurance Card Extraction - Examples

This directory contains example inputs and expected outputs for the Health Insurance Card Extractor agent.

## Schema Overview

The extraction schema captures comprehensive health insurance card data including:

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "insurance_card" |
| `card_side` | enum | front, back, or both |
| `insurance_company` | object | Insurer identification and details |
| `plan_info` | object | Plan type, group number, effective dates |
| `member_info` | object | Member ID, name, relationship |

### Insurance Company Information

| Field | Description |
|-------|-------------|
| `name` | Insurance company name (e.g., UnitedHealthcare, Aetna) |
| `logo_identified` | Whether company logo was visually identified |
| `parent_company` | Parent organization if applicable |
| `plan_administrator` | Third-party administrator if different from insurer |

### Plan Information

| Field | Description |
|-------|-------------|
| `plan_name` | Specific plan name |
| `plan_type` | PPO, HMO, EPO, POS, HDHP, Medicare, Medicaid, etc. |
| `group_number` | Group number for employer-sponsored plans |
| `group_name` | Employer or organization name |
| `network` | Network name (BlueCard, First Health, etc.) |
| `effective_date` | Coverage start date (ISO 8601 format) |

### Member Information

| Field | Description |
|-------|-------------|
| `member_id` | Primary member/subscriber ID |
| `member_name` | Name as printed on card |
| `relationship` | subscriber, spouse, dependent, or child |
| `suffix` | Family member suffix (01, 02, etc.) |

### Copay Information

| Field | Description |
|-------|-------------|
| `office_visit` | PCP office visit copay |
| `specialist` | Specialist visit copay |
| `urgent_care` | Urgent care copay |
| `emergency_room` | ER copay |
| `rx_generic` | Generic prescription copay |
| `rx_preferred_brand` | Preferred brand copay |
| `rx_non_preferred` | Non-preferred brand copay |
| `rx_specialty` | Specialty medication copay (often percentage) |

### Pharmacy Benefit Information

| Field | Description |
|-------|-------------|
| `rxbin` | Pharmacy BIN number |
| `rxpcn` | Pharmacy PCN number |
| `rxgroup` | Pharmacy group number |
| `rxid` | Pharmacy member ID (if different) |
| `pbm_name` | Pharmacy Benefit Manager (CVS Caremark, OptumRx, Express Scripts) |

## Plan Types Reference

| Type | Full Name | Key Characteristics |
|------|-----------|---------------------|
| PPO | Preferred Provider Organization | No referral required, out-of-network coverage |
| HMO | Health Maintenance Organization | PCP required, referrals needed, limited network |
| EPO | Exclusive Provider Organization | No referrals, but no out-of-network coverage |
| POS | Point of Service | PCP required, referrals for specialists |
| HDHP | High Deductible Health Plan | Higher deductible, HSA eligible |

## Major US Insurers

### Commercial

- **UnitedHealthcare** (UHC) - Largest US insurer, OptumRx pharmacy
- **Anthem/Blue Cross Blue Shield** - 36 independent BCBS companies
- **Aetna** (CVS Health) - CVS Caremark pharmacy
- **Cigna** - Express Scripts pharmacy
- **Humana** - Strong in Medicare Advantage
- **Kaiser Permanente** - Integrated care model

### Government Programs

- **Medicare** - Federal program for 65+/disabled
- **Medicaid** - State-administered, income-based
- **TRICARE** - Military healthcare
- **VA** - Veterans Affairs healthcare

### Pharmacy Benefit Managers (PBMs)

| PBM | Parent Company |
|-----|----------------|
| CVS Caremark | CVS Health (Aetna) |
| Express Scripts | Cigna |
| OptumRx | UnitedHealth Group |
| Prime Therapeutics | BCBS plans |

## BCBS Alpha Prefix

Blue Cross Blue Shield member IDs begin with a 3-letter alpha prefix identifying the home plan:

- Used for BlueCard national network claims
- Example: `XEA987654321` where `XEA` = BCBS Illinois
- Enables coverage across all 50 states

## Examples

### 001 - BlueCross BlueShield PPO (Typical Commercial Plan)

A standard employer-sponsored PPO plan from BCBS of Illinois. Demonstrates:
- PPO plan structure (no referrals required)
- BlueCard national network participation
- 3-letter BCBS alpha prefix
- CVS Caremark pharmacy benefits
- Comprehensive copay schedule
- Prior authorization requirements
- Suitcase logo identification

### 002 - UnitedHealthcare POS (Managed Care Plan)

A Point of Service plan from UnitedHealthcare. Demonstrates:
- POS plan structure (PCP and referrals required)
- Named PCP on card
- OptumRx pharmacy benefits
- Tiered prescription copays
- Deductible and out-of-pocket max information
- Mental health/substance abuse coverage
- Mail order pharmacy option

## Validation Rules

1. All dates must be in ISO 8601 format (YYYY-MM-DD)
2. Member IDs should follow insurer-specific formats
3. RxBIN numbers are typically 6 digits
4. BCBS alpha prefixes are exactly 3 uppercase letters
5. Copay amounts should include currency symbol or percentage
6. Phone numbers should include area code
7. Effective dates should be reasonable (not in distant past/future)

## Common Edge Cases

- **Family member cards**: Look for suffix (01, 02) or relationship indicator
- **Medicare Advantage**: Combines Medicare + commercial insurer
- **Dual coverage**: Primary/secondary insurance indicators
- **COBRA coverage**: May show original employer group
- **Exchange plans**: ACA marketplace plan identifiers
- **Self-insured employers**: TPA shown as plan administrator
