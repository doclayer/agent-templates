# Employment Agreement Extractor Examples

This directory contains example inputs and outputs for the Employment Agreement Extractor agent template.

## Overview

The Employment Agreement Extractor extracts terms from employment agreements, offer letters, and employment contracts. It captures compensation, benefits, restrictive covenants, and termination provisions.

## Examples

### Example 001: Standard Offer Letter (Product Manager)

**Input:** An offer letter for a Senior Product Manager position at a technology company in California.

**Key Characteristics:**
- Offer letter format (less formal than executive agreement)
- At-will employment (standard for California)
- RSU equity grant with standard 4-year vesting
- No non-compete (prohibited in California)
- Hybrid work arrangement

**Compensation Details:**
- Base salary: $185,000 annually
- Target bonus: 20% ($37,000)
- Signing bonus: $25,000 with 12/24 month clawback
- Equity: 10,000 RSUs, 4-year vest with 1-year cliff

**Notable Features:**
- California-specific: No non-compete, explicit acknowledgment
- Standard tech benefits package
- Mandatory arbitration with class action waiver
- CIIA (Confidentiality, Invention Assignment, Non-Solicitation) referenced as separate agreement
- 3 months severance for without-cause termination

### Example 002: Executive Employment Agreement (CFO)

**Input:** A formal executive employment agreement for a Chief Financial Officer at a financial services company.

**Key Characteristics:**
- Formal executive agreement with fixed 3-year term
- Comprehensive change of control protections
- Double-trigger equity acceleration
- 280G tax gross-up provision
- Garden leave clause

**Compensation Details:**
- Base salary: $550,000 annually
- Target bonus: 75% ($412,500), max 150% of target
- Signing bonus: $150,000 with 18-month clawback
- Equity: 200,000 NQSOs + 50,000 RSUs, 4-year vesting
- Annual equity target: $400,000

**Notable Features:**
- Enhanced severance: 18 months for without-cause, 2 years for CoC
- Good Reason definition with 30-day cure period
- 18-month non-compete (enforceable in Delaware/NY)
- 24-month employee non-solicitation
- Executive perquisites (car allowance, financial planning, club membership)
- Section 409A compliance language
- Clawback policy reference

## Key Differences: Offer Letter vs. Executive Agreement

| Aspect | Example 001 (Offer Letter) | Example 002 (Executive Agreement) |
|--------|---------------------------|-----------------------------------|
| Format | Letter format | Formal contract |
| Term | At-will | 3-year fixed term |
| Severance | 3 months | 18 months (24 months on CoC) |
| Equity | RSUs only | NQSOs + RSUs + annual grants |
| Non-compete | None (California) | 18 months (Delaware) |
| Good Reason | Not available | Available with cure period |
| CoC Provisions | None | Double-trigger + 280G gross-up |
| Garden Leave | No | Yes |
| Governing Law | California | Delaware |

## Output Schema

The extraction captures:

- **document_type**: "employment_agreement"
- **document_subtype**: offer_letter, employment_contract, executive_agreement, amendment
- **parties**: Employer and employee details
- **position**: Title, department, reports to, location, work arrangement, duties
- **compensation**: Base salary, bonus, commission, signing bonus
- **equity**: Grant details, vesting, acceleration provisions
- **benefits**: Health, retirement, PTO, other benefits
- **term**: At-will vs. fixed term, renewal provisions
- **termination**: Cause definition, severance, notice periods, release requirements
- **restrictive_covenants**: Non-compete, non-solicitation, confidentiality, non-disparagement
- **intellectual_property**: Invention assignment, work for hire
- **other_provisions**: Arbitration, governing law, entire agreement
- **change_of_control**: CoC definition, acceleration, enhanced severance
- **signatures**: Signing status, dates, deadlines
- **validation**: Summary of key terms completeness

## State-Specific Considerations

The agent identifies state-specific enforceability issues:

- **California**: Non-competes unenforceable; invention assignment must exclude personal projects
- **Delaware**: Non-competes enforceable for executives with consideration
- **New York**: Non-competes enforceable if reasonable in scope and duration
- **Massachusetts**: Non-competes require garden leave pay
