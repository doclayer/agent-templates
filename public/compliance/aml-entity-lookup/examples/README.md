# AML Entity Lookup - Field Descriptions

This document describes the fields extracted by the AML Entity Lookup agent from sanctions screening and PEP check documents.

## Core Entity Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `entity_name` | string | Yes | Full legal name of the screened individual or organization |
| `entity_type` | enum | Yes | Type of entity: `individual` or `organization` |
| `aliases` | array | No | Known aliases, alternate names, or AKAs |
| `date_of_birth` | date | No | Date of birth for individuals (ISO 8601: YYYY-MM-DD) |
| `nationality` | string | No | Country of nationality (full name or ISO code) |
| `jurisdiction` | string | No | Country/jurisdiction of incorporation for organizations |
| `registration_number` | string | No | Company registration number for organizations |

## Screening Metadata

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `screening_date` | date | Yes | Date screening was performed (ISO 8601: YYYY-MM-DD) |
| `screening_provider` | string | No | Name of the screening service provider |
| `reference_id` | string | No | Unique reference identifier for this screening |
| `document_type` | string | No | Type of source document (e.g., `sanctions_screening_report`) |

## Sanctions Match Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ofac_match` | enum | No | OFAC SDN list status: `POSITIVE`, `NEGATIVE`, or `POTENTIAL` |
| `ofac_details` | object | No | Detailed OFAC match information (SDN ID, program, listing date, reason) |
| `eu_sanctions_match` | enum | No | EU Consolidated list status |
| `un_sanctions_match` | enum | No | UN Security Council list status |
| `match_confidence` | number | No | Confidence score as decimal (0.00 to 1.00) |
| `match_type` | enum | No | Matching algorithm: `EXACT`, `PHONETIC`, or `FUZZY` |

## PEP (Politically Exposed Person) Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `pep_status` | enum | No | PEP status: `CONFIRMED`, `POTENTIAL`, or `NEGATIVE` |
| `pep_details` | object | No | Detailed PEP information including position, country, and relationship type |

### PEP Details Sub-fields

| Field | Type | Description |
|-------|------|-------------|
| `position` | string | Official title or political position held |
| `country` | string | Country of political exposure |
| `relationship` | enum | `DIRECT` (person is PEP) or `ASSOCIATED` (family/close associate) |
| `tenure_start` | date | Start date of political position |
| `tenure_end` | date | End date (null if currently in position) |

## Adverse Media Fields

| Field | Type | Description |
|-------|------|-------------|
| `adverse_media.count` | integer | Total number of negative news items found |
| `adverse_media.categories` | array | Categories (e.g., fraud, corruption, tax evasion) |
| `adverse_media.items` | array | Individual media items with date, source, and summary |

## Risk Assessment Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `risk_level` | enum | Yes | Overall risk: `LOW`, `MEDIUM`, `HIGH`, or `CRITICAL` |
| `risk_factors` | array | No | List of factors contributing to risk assessment |
| `recommended_action` | enum | Yes | Next step: `CLEAR`, `ENHANCED_DUE_DILIGENCE`, `ESCALATE`, or `REJECT` |

## Risk Level Determination

- **LOW**: No sanctions matches, no PEP status, no adverse media
- **MEDIUM**: Potential (fuzzy) matches requiring review, minor adverse media, or expired PEP status
- **HIGH**: Confirmed PEP status, significant adverse media, or high-risk jurisdiction
- **CRITICAL**: Positive sanctions match on any list

## Recommended Action Mapping

- **CLEAR**: Risk level LOW, proceed with standard onboarding
- **ENHANCED_DUE_DILIGENCE**: Risk level MEDIUM, collect additional documentation
- **ESCALATE**: Risk level HIGH, requires senior compliance review
- **REJECT**: Risk level CRITICAL, do not proceed with relationship
