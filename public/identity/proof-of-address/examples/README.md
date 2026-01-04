# Proof of Address Examples

This directory contains example inputs and expected outputs for the Proof of Address Document Extractor agent template.

## Overview

The Proof of Address agent extracts and validates address information from utility bills, bank statements, government correspondence, and other address verification documents. It is designed for KYC (Know Your Customer) compliance and supports global address formats.

## Examples

### 001 - US Electricity Bill (Con Edison)

**Scenario:** A standard electricity bill from Con Edison for a residential customer in New York City.

**Input:** Monthly electric service statement showing:
- Customer name: Maria T Rodriguez
- Service address in Manhattan (West 57th Street)
- Statement dated December 10, 2025
- Account number and billing details

**Key Validation Points:**
- Document type: TIER_1 (utility bill - strong proof)
- Complete US address with ZIP+4 format
- Recent document (within 90 days)
- Account number present

**Validity:** VALID - All KYC requirements met.

### 002 - UK Bank Statement (HSBC)

**Scenario:** A savings account statement from HSBC UK for a customer in London.

**Input:** Monthly bank statement showing:
- Customer name: Mrs Sarah Elizabeth Thompson
- Address in Kensington, London with UK postcode
- Statement period October 2025
- Partial account number (masked for security)

**Key Validation Points:**
- Document type: TIER_1 (bank statement - strong proof)
- Complete UK address with postcode
- Within 90-day window
- Title and full name present

**Validity:** VALID - All KYC requirements met.

## Proof Tiers

| Tier | Acceptance Level | Document Types |
|------|-----------------|----------------|
| TIER_1 | Strong Proof (Most Accepted) | Bank statements, utility bills (electricity, gas, water), government letters, mortgage statements |
| TIER_2 | Acceptable Proof | Credit card statements, insurance documents, tenancy agreements, payslips |
| TIER_3 | Limited Acceptance | Mobile phone bills, internet bills, subscription statements |

## Output Schema

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Category (utility_bill, bank_statement, government_letter, etc.) |
| `document_subtype` | string | Specific type (electricity_bill, current_account_statement, etc.) |
| `proof_tier` | string | TIER_1, TIER_2, or TIER_3 |

### Issuer Object

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Company or organization name |
| `type` | string | utility, bank, government, insurance, telecom, other |
| `country` | string | ISO 3166-1 alpha-2 country code |
| `contact` | string | Phone number or address if shown |

### Addressee Object

| Field | Type | Description |
|-------|------|-------------|
| `full_name` | string | Name as shown on document |
| `title` | string | Mr/Mrs/Ms/Dr if present |
| `first_name` | string | First name |
| `last_name` | string | Last name |
| `account_number` | string | Account or customer number |

### Address Object

| Field | Type | Description |
|-------|------|-------------|
| `full_address` | string | Complete address as printed |
| `address_line_1` | string | First line (house number, street) |
| `address_line_2` | string | Second line if present |
| `city` | string | City or town |
| `state_province` | string | State, province, or county |
| `postal_code` | string | ZIP or postal code |
| `country` | string | Country name |
| `country_code` | string | ISO 3166-1 alpha-2 |

### Validity Assessment Object

| Field | Type | Description |
|-------|------|-------------|
| `is_valid_poa` | boolean | Overall validity for proof of address |
| `document_age_days` | number | Age of document in days |
| `within_90_days` | boolean | Document dated within last 90 days |
| `within_6_months` | boolean | Document dated within last 6 months |
| `address_complete` | boolean | Address includes all required components |
| `name_present` | boolean | Full name is visible |
| `date_present` | boolean | Document date is visible |
| `issues` | array | List of any validity issues |

## Document Date Requirements

Most KYC requirements specify:
- Document must be dated within last 3 months (90 days) - standard
- Some accept up to 6 months
- Government documents may be accepted up to 12 months

## Address Format Examples

**United States:**
```
123 Main Street, Apt 4B
New York, NY 10001
```

**United Kingdom:**
```
Flat 2, 45 High Street
London
SW1A 1AA
```

## Validity Rules

A document is VALID for proof of address if:
- Full name is clearly visible
- Complete address including postal code
- Document dated within acceptance window
- Issued by a recognized institution
- Account number or reference visible

A document is INVALID if:
- No date present
- Address incomplete (missing postal code)
- Only email address, no physical address
- Name not matching (e.g., "Occupant" or business name only)
- Document older than 6 months
