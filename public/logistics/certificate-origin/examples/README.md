# Certificate of Origin (CO) Extraction Examples

This directory contains example inputs and expected outputs for the Certificate of Origin extractor.

## Field Descriptions

### Document Identification
| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "certificate_of_origin" | string |
| `certificate_type` | Type of CO issued | non_preferential/preferential/gsp/movement_certificate |
| `certificate_form` | Form variant | Generic CO, EUR.1, Form A, USMCA, etc. |
| `certificate_number` | Certificate reference | string |
| `issue_date` | Date of issuance | ISO 8601 (YYYY-MM-DD) |

### Certificate Types
| Type | Purpose | Examples |
|------|---------|----------|
| Non-Preferential | Proves origin only (no duty benefit) | Generic CO from Chamber of Commerce |
| Preferential | Claims FTA/trade preference benefits | EUR.1, USMCA, AANZFTA |
| GSP | Generalized System of Preferences | Form A |
| Movement Certificate | EU/regional origin proof | EUR.1, EUR-MED, ATR |

### Issuing Authority
| Field | Description |
|-------|-------------|
| `name` | Chamber of Commerce or government body |
| `country` | Country of issuance |
| `stamp_present` | Whether official stamp is visible |
| `signature_present` | Whether authorized signature is present |

### Party Information
| Field | Description |
|-------|-------------|
| `exporter` | Seller/exporter details |
| `consignee` | Buyer/importer details |
| `producer` | Manufacturer (if different from exporter) |

### Origin Declaration
| Field | Description |
|-------|-------------|
| `country_of_origin` | Declared origin country |
| `origin_criteria_code` | How origin was determined |
| `cumulation_applied` | If regional cumulation applies |
| `declaration_text` | Origin statement text |

### Origin Criteria Codes
| Code | Description |
|------|-------------|
| WO | Wholly Obtained (grown, harvested, extracted) |
| PE | Produced Entirely from originating materials |
| PSR | Product Specific Rules (tariff shift + value) |
| RVC | Regional Value Content threshold met |
| CTC | Change in Tariff Classification |

### USMCA Origin Criteria
| Code | Description |
|------|-------------|
| A | Wholly obtained or produced entirely in territory |
| B | Produced entirely from originating materials |
| C | Produced using non-originating materials (PSR met) |
| D | Produced entirely in FTA territory (specific rules) |

### Major Trade Agreements
| Region | Agreement | Form |
|--------|-----------|------|
| North America | USMCA | USMCA Certificate |
| Europe | EU Single Market | EUR.1 |
| Asia-Pacific | RCEP | RCEP Form |
| Asia-Pacific | CPTPP | CPTPP Certificate |
| Australia-ASEAN | AANZFTA | AANZ Form |
| Developing Countries | GSP | Form A |

### Preferential Information
| Field | Description |
|-------|-------------|
| `trade_agreement` | Name of FTA or preference program |
| `preference_criterion` | Specific rule used to qualify |
| `tariff_treatment` | Preferential tariff claimed |
| `duty_rate_claimed` | Reduced duty rate percentage |

### EUR.1 Specific Fields (Boxes)
| Box | Content |
|-----|---------|
| Box 1 | Exporter name and address |
| Box 2 | Certificate used for (country/group) |
| Box 3 | Consignee details |
| Box 4 | Country of origin |
| Box 5 | Country of destination |
| Box 6 | Transport details |
| Box 7 | Remarks |
| Box 8 | Item numbers and marks |
| Box 9 | Gross weight or quantity |
| Box 10 | Invoice numbers |
| Box 11 | Customs endorsement |
| Box 12 | Exporter declaration |

## Examples

### 001 - Generic Certificate of Origin (Chamber-Issued)
A standard non-preferential CO issued by a Chamber of Commerce for general trade.

### 002 - USMCA Preferential Certificate
A preferential certificate for US-Mexico-Canada trade claiming origin criterion C.

## Validity Considerations

- **Single Shipment**: Valid for one specific shipment only
- **Blanket Certificate**: Covers multiple shipments over a period (typically 12 months)
- **Retroactive Issue**: Some certificates may be issued after shipment with special notation
- **Duplicate/Replacement**: Marked as duplicate if original lost

## Common Chamber of Commerce Issuers

- International Chamber of Commerce (ICC)
- Local/National Chambers of Commerce
- Approved exporters (self-certification)
- Customs authorities (for certain preferential COs)
