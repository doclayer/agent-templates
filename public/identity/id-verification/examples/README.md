# Identity Document Verification - Field Descriptions

This document describes the comprehensive verification output for identity documents with fraud detection.

## Verification Result Summary

| Field | Type | Description |
|-------|------|-------------|
| `verification_result` | string | PASS, FAIL, or REVIEW |
| `confidence_score` | number | 0.0-1.0 confidence in verification |
| `risk_level` | string | LOW, MEDIUM, HIGH, or CRITICAL |

### Verification Result Logic

**PASS:**
- Risk level LOW
- All critical checks pass
- Document not expired
- Extraction confidence > 0.9

**REVIEW:**
- Risk level MEDIUM or HIGH
- Some checks failed but no definite fraud
- Extraction confidence 0.7-0.9

**FAIL:**
- Risk level CRITICAL
- Definite fraud indicators
- Document expired
- Extraction confidence < 0.7

## Document Classification

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | passport/drivers_license/national_id/residence_permit |
| `issuing_country` | string | ISO 3166-1 alpha-2 code |
| `issuing_country_name` | string | Full country name |
| `document_subtype` | string | ordinary/diplomatic/service/etc. |
| `format_version` | string | Format description |

## Extracted Data

| Field | Type | Description |
|-------|------|-------------|
| `document_number` | string | Primary document identifier |
| `full_name` | string | Complete name |
| `surname` | string | Family name |
| `given_names` | string | First/middle names |
| `date_of_birth` | string | YYYY-MM-DD |
| `sex` | string | M/F/X |
| `nationality` | string | Nationality |
| `expiry_date` | string | YYYY-MM-DD |
| `issue_date` | string | YYYY-MM-DD |
| `place_of_birth` | string | Birth location |
| `address` | string | Address if present |
| `mrz_data` | string | Full MRZ if present |

## Consistency Checks

| Field | Type | Description |
|-------|------|-------------|
| `mrz_visual_match` | boolean | MRZ matches visual zone |
| `mrz_checksum_valid` | boolean | MRZ check digits valid |
| `dates_logical` | boolean | Dates make sense |
| `name_format_valid` | boolean | Name format is valid |
| `document_number_format` | boolean | Document number format valid |
| `details` | array | Specific check results |

## Fraud Indicators

| Field | Type | Description |
|-------|------|-------------|
| `tampering_detected` | boolean | Evidence of tampering |
| `font_inconsistencies` | boolean | Font issues detected |
| `photo_manipulation` | boolean | Photo manipulation detected |
| `security_features_present` | boolean | Expected security features present |
| `unusual_wear_pattern` | boolean | Unusual wear pattern |
| `mrz_alterations` | boolean | MRZ shows alterations |
| `indicators_found` | array | List of specific indicators |
| `fraud_score` | number | Fraud likelihood (0.0-1.0) |

### Fraud Detection Signals

**CRITICAL (Immediate Rejection):**
- MRZ check digits fail validation
- Obvious image manipulation visible
- Document number format invalid for country
- Name in MRZ doesn't match visual zone
- Multiple overlapping text layers
- Security features clearly missing

**HIGH (Manual Review Required):**
- Font inconsistencies between fields
- Unusual text alignment or spacing
- Photo quality inconsistent with document
- Partial MRZ readability
- Color inconsistencies
- Unusual document wear patterns

**MEDIUM (Flag for Review):**
- Minor data discrepancies
- Unusual name formatting
- Expiry within 6 months
- Document from high-risk country
- Poor image quality limiting verification

**LOW (Informational):**
- Non-standard but valid formatting
- Older document version
- Minor image artifacts

## Security Features

| Field | Type | Description |
|-------|------|-------------|
| `hologram_visible` | boolean/string | true/false/unknown |
| `uv_features` | boolean/string | true/false/unknown |
| `microprinting` | boolean/string | true/false/unknown |
| `biometric_chip_symbol` | boolean | Chip symbol present |
| `watermark` | boolean/string | true/false/unknown |
| `security_thread` | boolean/string | true/false/unknown |
| `features_expected` | array | Expected features |
| `features_verified` | array | Verified features |

## Compliance Assessment

| Field | Type | Description |
|-------|------|-------------|
| `kyc_acceptable` | boolean | Acceptable for KYC |
| `document_expired` | boolean | Document is expired |
| `document_expiring_soon` | boolean | Expiring within 6 months |
| `age_verified` | boolean | Age could be verified |
| `minimum_age_check` | object | Age check details |
| `pep_screening_recommended` | boolean | PEP screening recommended |
| `sanctions_screening_recommended` | boolean | Sanctions screening recommended |
| `additional_verification_needed` | array | Additional checks needed |

## Issues Array

Each issue contains:
| Field | Type | Description |
|-------|------|-------------|
| `severity` | string | CRITICAL/HIGH/MEDIUM/LOW/INFO |
| `category` | string | FRAUD/CONSISTENCY/EXPIRY/FORMAT/DATA_QUALITY |
| `description` | string | Detailed description |
| `field_affected` | string | Which field is affected |
| `recommendation` | string | Action to take |

## Audit Trail

| Field | Type | Description |
|-------|------|-------------|
| `verification_timestamp` | string | ISO 8601 timestamp |
| `model_used` | string | Model identifier |
| `extraction_confidence` | number | 0.0-1.0 |
| `verification_version` | string | Version number |

## Risk Level Determination

**CRITICAL:** Fraud score > 0.8, any CRITICAL signal, or multiple HIGH signals

**HIGH:** Fraud score 0.5-0.8, any HIGH signal, or multiple consistency failures

**MEDIUM:** Fraud score 0.2-0.5, minor inconsistencies, or document expiring soon

**LOW:** Fraud score < 0.2, all checks pass, valid document with good image quality
