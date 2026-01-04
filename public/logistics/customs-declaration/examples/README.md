# Customs Declaration Extraction Examples

This directory contains example inputs and expected outputs for the Customs Declaration extractor.

## Field Descriptions

### Document Identification
| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "customs_declaration" | string |
| `declaration_type` | "import", "export", or "transit" | string |
| `form_type` | Form identifier (CBP 7501, SAD, CN23, etc.) | string |
| `declaration_number` | Entry/Declaration number | string |
| `declaration_date` | Date of declaration | ISO 8601 (YYYY-MM-DD) |

### Common Form Types
| Form | Region | Description |
|------|--------|-------------|
| CBP 7501 | US | Entry Summary (consumption entry) |
| CBP 3461 | US | Entry/Immediate Delivery |
| SAD | EU | Single Administrative Document |
| CN22/CN23 | International | Postal customs declarations |
| C88 | UK | UK Import Declaration |
| ATA Carnet | International | Temporary imports |

### US Entry Types
| Code | Description |
|------|-------------|
| 01 | Free Entry (immediate delivery) |
| 02 | Informal Entry (under $2,500) |
| 03 | Consumption Entry (most common) |
| 06 | Foreign Trade Zone Entry |
| 07 | FTZ Consumption Entry |
| 21 | Warehouse Entry |
| 23 | Temporary Importation Bond (TIB) |

### EU Customs Procedure Codes
| Code | Description |
|------|-------------|
| 40 00 | Release for free circulation (standard import) |
| 42 00 | Release for free circulation with VAT exemption |
| 51 00 | Inward processing |
| 53 00 | Temporary admission |
| 71 00 | Customs warehousing |
| 10 00 | Standard export |

### Party Information
| Field | Description |
|-------|-------------|
| `importer_exporter` | Importer of record details |
| `consignee` | Ultimate consignee receiving goods |
| `exporter_manufacturer` | Foreign exporter/manufacturer |
| `broker_agent` | Customs broker handling declaration |

### Key Identifiers
| Field | Description | Region |
|-------|-------------|--------|
| `eori_number` | Economic Operators Registration ID | EU |
| `ein_ssn` | Employer ID Number | US |
| `mid` | Manufacturer Identification | US |
| `importer_number` | Importer of Record number | US |

### Line Item Details
| Field | Description | Format |
|-------|-------------|--------|
| `hs_code` | Harmonized System tariff code | 6-10 digits |
| `entered_value` | Declared customs value | number |
| `duty_rate` | Applicable duty rate | percentage |
| `duty_amount` | Calculated duty | number |
| `preference_claimed` | Trade preference (FTA, GSP, etc.) | string |

### Duties and Fees (US)
| Fee | Description |
|-----|-------------|
| Duty | Customs duty based on HTS rate |
| MPF | Merchandise Processing Fee (0.3464%) |
| HMF | Harbor Maintenance Fee (0.125%) |
| AD/CVD | Anti-dumping / Countervailing duties |

### Duties and Taxes (EU)
| Tax | Description |
|-----|-------------|
| A00 | Customs duty |
| B00 | VAT (Value Added Tax) |

## Examples

### 001 - US CBP Form 7501 Import Entry
A standard US consumption entry (Type 03) for electronics imported from China through the Port of Los Angeles. Features:
- Multiple line items with different HTS codes
- MPF and HMF fee calculation
- Continuous bond
- MFN (Most Favored Nation) rates

### 002 - EU Single Administrative Document (SAD)
An EU import declaration for textiles from India into Germany via Hamburg. Features:
- SAD box structure format
- GSP (Generalized System of Preferences) claimed
- Dual line items with commodity codes
- VAT calculation
- Direct representation by customs agent

## HTS/HS Code Format

Harmonized System codes are structured hierarchically:
```
8471.30.0100
|    |  |
|    |  +---- National subdivision (4 digits, US)
|    +------- Subheading (2 digits)
+------------ Heading (4 digits)
```

## Trade Preferences
| Preference | Description |
|------------|-------------|
| MFN | Most Favored Nation (standard rate) |
| GSP | Generalized System of Preferences |
| USMCA | US-Mexico-Canada Agreement |
| FTA | Free Trade Agreement |
| Duty-Free | Zero duty rate |

## Customs Value Elements

Transaction value includes:
- Price actually paid or payable
- Plus: Packing costs, commissions, assists, royalties
- Minus: Post-import freight, installation costs

## Declaration Status
| Status | Description |
|--------|-------------|
| Submitted | Declaration filed |
| Accepted | Accepted by customs |
| Released | Goods released for delivery |
| Held | Under examination or review |
| Liquidated | Final duty determination made |
