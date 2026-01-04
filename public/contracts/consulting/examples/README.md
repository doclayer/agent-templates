# Consulting Agreement Extractor Examples

This directory contains example inputs and outputs for the Consulting Agreement Extractor agent template.

## Overview

The Consulting Agreement Extractor extracts terms from consulting agreements and independent contractor contracts. It captures scope, fees, deliverables, IP assignment, and contractor status provisions.

## Examples

### Example 001: Individual Consultant - Retainer Model

**Input:** A consulting agreement between a technology company and an individual consultant (sole proprietor) for strategic business consulting services.

**Key Characteristics:**
- Individual consultant (sole proprietor doing business as)
- Monthly retainer model ($15,000/month) plus hourly rate for additional work ($250/hour)
- 12-month fixed term
- Non-compete limited to term only (not post-termination)
- Net 30 payment terms

**Notable Features:**
- Work-for-hire with full IP assignment
- Pre-existing IP license back to company
- 12-month non-solicitation for employees and customers
- Limited non-compete (during term only, specific competitors listed)
- $1M insurance requirements

### Example 002: Corporate Contractor - Fixed Fee Project

**Input:** An independent contractor agreement between a fintech company and a consulting corporation for development of a fraud detection system.

**Key Characteristics:**
- Corporate contractor (incorporated entity)
- Fixed project fee ($475,000) with milestone-based payments
- Project-based engagement with defined phases
- No non-compete provision
- Net 15 payment terms (shorter than typical)

**Notable Features:**
- Financial services context with GLBA/SOX compliance
- SOC 2 Type II security requirements
- Higher insurance requirements ($5M E&O and Cyber Liability)
- Key personnel restrictions with consent requirement for replacement
- 5-year confidentiality (indefinite for trade secrets)
- 18-month mutual non-solicitation
- Background check requirements for personnel

## Output Schema

The extraction captures:

- **parties**: Company and consultant details including entity type
- **services**: Scope, deliverables, project name, acceptance criteria, change process
- **term**: Start/end dates, project-based flag, termination provisions
- **compensation**: Fee type, rates, payment terms, expense policies
- **intellectual_property**: Work-for-hire, assignment, pre-existing IP, license back
- **independent_contractor**: Relationship status, benefits, taxes, insurance, control
- **confidentiality**: Obligations, duration, return of materials
- **non_solicitation**: Presence, scope, duration
- **non_compete**: Presence, scope, duration
- **representations_warranties**: Authority, conflicts, professional manner, compliance
- **indemnification**: Mutual indemnification scope
- **limitation_of_liability**: Cap amount, consequential damages exclusion
- **insurance**: Required types and coverage amounts
- **governing_law**: Jurisdiction
- **signatures**: Signing status and dates

## Usage Notes

These examples demonstrate the agent's ability to:
1. Distinguish between individual and corporate consultants
2. Parse different compensation models (retainer vs. fixed fee)
3. Extract complex milestone-based payment schedules
4. Identify industry-specific requirements (fintech compliance)
5. Handle varying insurance and confidentiality requirements
