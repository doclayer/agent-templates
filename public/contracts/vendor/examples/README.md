# Vendor Agreement Extractor Examples

This directory contains example inputs and expected outputs for the Vendor Agreement Extractor agent.

## Examples Overview

### Example 001: Manufacturing Vendor Agreement
- **Scenario**: Master agreement for precision metal components supply
- **Document Type**: Product vendor/supplier agreement
- **Key Features**:
  - 3-year initial term with automatic renewals
  - Volume-based pricing (5-15% discounts)
  - 12-month price protection with 5% annual cap
  - Most Favored Customer clause
  - DDP (Incoterms 2020) delivery terms
  - 24-month product warranty
  - 95% on-time delivery requirement
  - ISO 9001:2015 quality certification required
  - Comprehensive insurance requirements ($5M product liability)
  - Sustainability and ESG provisions

### Example 002: Professional Services Vendor Agreement
- **Scenario**: IT consulting and software development services
- **Document Type**: Services vendor agreement with SOW structure
- **Key Features**:
  - 2-year initial term
  - Time and materials pricing with rate schedule
  - Rate increase capped at 4% annually
  - Key personnel substitution controls
  - Work made for hire (IP assignment to Buyer)
  - 60-day deliverable warranty
  - Professional liability/E&O insurance required
  - Cyber liability coverage
  - Background check requirements
  - Non-solicitation provisions

## Key Differences Between Examples

| Aspect | Example 001 (Manufacturing) | Example 002 (Services) |
|--------|----------------------------|------------------------|
| Products/Services | Physical components | Professional services |
| Pricing Model | Volume-based | Time & materials |
| Delivery Terms | DDP Incoterms 2020 | N/A (remote/on-site) |
| Title Transfer | Upon delivery | Upon creation (work for hire) |
| Warranty Period | 24 months | 60 days |
| Quality Standard | ISO 9001:2015 | Industry best practices |
| Key Insurance | Product liability | Professional liability/E&O |
| Acceptance Period | 30 days | 15 business days |

## Schema Validation

All output files conform to the JSON schema defined in `schema.json`. Required fields include:
- `document_type`: Must be "vendor_agreement"
- `effective_date`: Date in YYYY-MM-DD format
- `parties`: Buyer and vendor information

## Usage

These examples demonstrate extraction across different vendor agreement types:
1. Product/manufacturing supplier agreements with quality and delivery requirements
2. Professional services agreements with SOW structures and IP provisions
3. Different pricing models and warranty structures
4. Various compliance and insurance requirements
