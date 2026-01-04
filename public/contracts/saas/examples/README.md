# SaaS Agreement Extractor Examples

This directory contains example inputs and expected outputs for the SaaS Agreement Extractor agent.

## Examples Overview

### Example 001: Enterprise Healthcare SaaS Agreement
- **Scenario**: Multi-year healthcare analytics platform subscription
- **Document Type**: Comprehensive enterprise SaaS agreement with order form
- **Key Features**:
  - 3-year initial term with auto-renewal
  - 250 Named User licenses at $425,000/year
  - $125,000 one-time implementation fee
  - 99.9% uptime SLA with service credits
  - HIPAA compliance with HITRUST certification
  - Full data processing agreement (DPA) included
  - Extensive security provisions (SOC 2, ISO 27001)
  - 24x7 critical issue support with dedicated CSM
  - 60-day post-termination data retrieval period

### Example 002: SMB Legal Tech Monthly SaaS
- **Scenario**: Monthly subscription e-signature platform for law firm
- **Document Type**: Simpler MSA format with monthly billing
- **Key Features**:
  - 1-year term with monthly billing
  - 50 Concurrent User licenses at $2,500/month
  - Implementation fee waived (standard setup)
  - 99.5% uptime SLA (no service credits)
  - Business hours support only
  - Limited GDPR compliance (US-focused)
  - No DPA included (available on request)
  - 30-day post-termination data access
  - Unilateral amendment rights for Provider

## Key Differences Between Examples

| Aspect | Example 001 | Example 002 |
|--------|-------------|-------------|
| Customer Size | Enterprise | SMB |
| Term Length | 3 years | 1 year |
| Billing | Annual in advance | Monthly in arrears |
| License Type | Named User | Concurrent |
| Uptime SLA | 99.9% | 99.5% |
| Service Credits | Yes | No |
| Support Level | 24x7 critical, dedicated CSM | Business hours only |
| Compliance | HIPAA, HITRUST, SOC 2, ISO 27001 | SOC 2 only |
| DPA | Included | Available on request |
| Price Protection | 5% annual cap | None |

## Schema Validation

All output files conform to the JSON schema defined in `schema.json`. Required fields include:
- `document_type`: Must be "saas_agreement"
- `effective_date`: Date in YYYY-MM-DD format
- `parties`: Provider and customer information
- `services`: Service description and features
- `subscription`: Term and license details

## Usage

These examples demonstrate extraction across different SaaS agreement complexity levels:
1. Enterprise agreements with comprehensive data protection and compliance
2. SMB agreements with simpler terms and fewer protections
3. Different billing models (annual vs. monthly)
4. Various SLA structures and remedies
