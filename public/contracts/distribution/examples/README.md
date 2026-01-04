# Distribution Agreement Extractor Examples

This directory contains example inputs and outputs for the Distribution Agreement Extractor agent template.

## Overview

The Distribution Agreement Extractor extracts terms from distribution agreements, reseller agreements, and channel partner contracts. It captures territory, exclusivity, pricing, and sales obligations.

## Examples

### Example 001: Exclusive Distribution Agreement (Medical Devices)

**Input:** An exclusive distribution agreement between a US medical device manufacturer and a German distributor for the DACH Region (Germany, Austria, Switzerland).

**Key Characteristics:**
- Exclusive distribution with defined territory
- Physical products (medical devices) with traditional distribution model
- Reserved accounts with commission to distributor
- Minimum annual purchase commitments with escalation
- 5-year initial term with automatic 2-year renewals
- EXW Incoterms 2020 delivery terms

**Notable Features:**
- Tiered volume discount structure (35-45%)
- Price protection for inventory
- Most favored customer pricing guarantee
- Right of first refusal for new products
- 2% cooperative marketing funds
- 6-month sell-off period with buyback option
- 2-year product warranty
- ICC arbitration in Zurich

### Example 002: Non-Exclusive Software Reseller Agreement

**Input:** A non-exclusive reseller agreement between a US software vendor and a Singapore-based technology partner for the Asia-Pacific region.

**Key Characteristics:**
- Non-exclusive with no territorial protection
- Software/SaaS products with electronic delivery
- No minimum purchase requirements (activity-based status)
- 1-year initial term with month-to-month renewal
- 30-day termination for convenience

**Notable Features:**
- Flat 25% discount with deal registration bonus (up to 15% additional)
- Customer registration through partner portal
- Training and certification requirements
- No sell-off period or inventory repurchase
- Short 30-day warranty period
- Vendor may update terms with 60 days notice
- 6-month liability cap based on commissions

## Output Schema

The extraction captures:

- **document_type**: "distribution_agreement"
- **agreement_type**: distributor, reseller, agent, or franchise
- **parties**: Supplier and distributor details
- **products**: Description, product list reference, new product handling
- **territory_exclusivity**: Territory, exclusivity type, customer restrictions, reserved accounts, cross-territory policy
- **appointment_rights**: Right to sell, sublicensing, subdistributors
- **pricing_discounts**: Pricing structure, discount schedule, resale pricing controls, price protection
- **purchase_requirements**: Minimums, targets, failure consequences, forecasting
- **marketing_promotion**: Obligations, funds, trademark usage, approval requirements
- **ordering_delivery**: Order process, delivery terms, returns policy
- **term_termination**: Duration, renewal, convenience/cause termination, post-termination rights
- **intellectual_property**: Trademark license, restrictions, ownership
- **reporting_audit**: Reporting requirements, audit rights
- **warranties_indemnity**: Product warranty, mutual indemnification

## Key Differences Highlighted

| Aspect | Example 001 (Exclusive) | Example 002 (Non-Exclusive) |
|--------|------------------------|----------------------------|
| Exclusivity | Exclusive in territory | Non-exclusive, no protection |
| Products | Physical medical devices | Software/SaaS |
| Term | 5 years + 2-year renewals | 1 year + month-to-month |
| Minimum Purchase | EUR 1.5M-2.5M/year | No minimum (activity-based) |
| Discount | 35-45% tiered | 25% flat + deal registration |
| Termination Notice | 12 months | 30 days |
| Sell-off Period | 6 months | None |
| Warranty | 2 years | 30 days |
