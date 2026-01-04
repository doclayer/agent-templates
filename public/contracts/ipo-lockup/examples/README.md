# IPO Lock-Up Extractor Examples

This directory contains example inputs and outputs for the IPO Lock-Up Extractor agent template.

## Overview

The IPO Lock-Up Extractor identifies lock-up periods and exceptions in IPO underwriting agreements and lock-up agreements. It captures restricted parties, shares locked, transfer restrictions, early release conditions, and penalties for violations.

## Examples

### Example 001: Individual Insider Lock-Up Agreement

**Input:** A formal lock-up agreement for a co-founder and CTO in connection with a technology company's IPO.

**Key Characteristics:**
- Individual executive holder (insider)
- Standard 180-day lock-up period
- Detailed transfer restrictions and permitted exceptions
- Market cap-based early release trigger
- Comprehensive penalty provisions

**Lock-Up Details:**
- Shares locked: 3,200,000 total (2.5M common stock, 500K vested options, 200K RSUs)
- Percentage: ~8.5% of post-IPO outstanding
- Lock-up period: 180 days from SEC effectiveness
- Early release: 25% release if market cap exceeds $10B for 20 consecutive days after day 90

**Notable Features:**
- Underwriter acknowledgment (Morgan Stanley and Goldman Sachs)
- 10b5-1 plan exception (pre-existing plans only, no sales during lock-up)
- Form 16 filing restrictions for permitted transfers
- 18-day automatic extension for material announcements
- 90-day penalty extension for violations

### Example 002: Institutional Investor Lock-Up Summary

**Input:** A lock-up agreement summary document covering multiple institutional investors in a biotech company's IPO.

**Key Characteristics:**
- Multiple institutional holders with varying lock-up terms
- Two-tier lock-up structure (180 days standard, 90 days for crossovers)
- Performance-based early release tied to clinical trial results
- Orderly market provisions post-lock-up

**Lock-Up Details:**
- Total shares locked: 65,000,000 (80.2% of post-IPO outstanding)
- 180-day lock-up: 53,500,000 shares (66.0%)
- 90-day lock-up: 11,500,000 shares (14.2% - crossover investors)
- Float: 16,000,000 shares (19.8%)

**Notable Features:**
- Differentiated lock-up terms for crossover investors
- Price-based early release (133% of IPO price for 10 consecutive days)
- Clinical milestone release (positive Phase 3 results for lead candidate)
- 12-month post-lock-up standstill provisions for major holders (>5%)
- Orderly selling requirements to minimize market impact
- Distribution exceptions for institutional fund structures

## Key Differences: Individual vs. Institutional Lock-Up

| Aspect | Example 001 (Individual) | Example 002 (Institutional) |
|--------|-------------------------|----------------------------|
| Format | Full legal agreement | Summary document |
| Holder Type | Insider (executive) | Institutional investors |
| Lock-Up Period | 180 days standard | 180 days + 90 days (crossover) |
| Shares Locked | 3.2M shares (8.5%) | 65M shares (80.2%) |
| Early Release | Market cap trigger | Price and clinical milestone triggers |
| Post-Lock-Up | No restrictions | 12-month orderly selling |

## Output Schema

The extraction captures:

- **document_type**: "ipo_underwriting_agreement" or "lockup_agreement"
- **company**: Company name
- **ipo_date**: IPO or pricing date
- **lockup_period**: Duration and measurement basis
- **restricted_parties**: List of persons/entities subject to lock-up
- **exceptions**: Permitted transfers and activities
- **penalties**: Consequences for violation
- **shareholder**: Specific holder information
- **shares_locked**: Number and percentage of shares subject to lock-up
- **lockup_expiration**: Specific expiration date
- **early_release_conditions**: Conditions for early release of shares
- **transfer_restrictions**: Prohibited activities during lock-up

## Common Lock-Up Elements

### Standard Lock-Up Period
- Most IPOs use 180-day lock-up for insiders
- Crossover/late-stage investors may receive 90-day terms
- Strategic investors sometimes negotiate shorter periods

### Permitted Transfers
1. Gift transfers (transferee must assume lock-up)
2. Family/trust transfers
3. Charitable donations
4. Estate distributions
5. Intra-fund distributions (institutional)
6. Tax withholding
7. Pre-existing 10b5-1 plans (execution only, no sales)

### Early Release Triggers
- Stock price performance (typically 133-150% of IPO price)
- Market cap thresholds
- Business milestones (clinical trials, revenue targets)
- Underwriter discretion
- Subsequent offering participation

### Penalty Provisions
- Lock-up extension (typically 90 days)
- Profit disgorgement
- Injunctive relief
- Exclusion from future offerings
