# Bill of Lading (B/L) Extraction Examples

This directory contains example inputs and expected outputs for the Bill of Lading extractor.

## Field Descriptions

### Document Identification
| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "bill_of_lading" | string |
| `bl_type` | "master" (carrier-issued) or "house" (forwarder-issued) | string |
| `bl_number` | Bill of Lading number | string |
| `booking_number` | Booking reference | string |
| `document_date` | Issue date | ISO 8601 (YYYY-MM-DD) |

### B/L Types
| Type | Description |
|------|-------------|
| Master B/L (MBL) | Issued by ocean carrier to freight forwarder |
| House B/L (HBL) | Issued by freight forwarder to shipper |
| Straight B/L | Non-negotiable, consigned to named party |
| Order B/L | Negotiable, transferable by endorsement |
| Clean B/L | No damage or shortage noted |
| Claused B/L | Contains remarks about cargo condition |

### Carrier Information
| Field | Description | Format |
|-------|-------------|--------|
| `carrier_name` | Shipping line name | string |
| `carrier_code` | SCAC (Standard Carrier Alpha Code) | 2-4 letters |
| `vessel_name` | Ship name | string |
| `voyage_number` | Voyage identifier | string |
| `imo_number` | IMO vessel identification | 7 digits |

### Party Information
| Field | Description |
|-------|-------------|
| `shipper` | Exporter/sender details |
| `consignee` | Importer/receiver (may be "TO ORDER") |
| `notify_party` | Party notified upon arrival |

### Routing
| Field | Description | Format |
|-------|-------------|--------|
| `port_of_loading` | POL full name | string |
| `port_of_loading_code` | UN/LOCODE | 5 characters (e.g., CNSHA) |
| `port_of_discharge` | POD full name | string |
| `port_of_discharge_code` | UN/LOCODE | 5 characters |
| `on_board_date` | Date cargo loaded on vessel | ISO 8601 |

### Container Information
| Field | Description | Format |
|-------|-------------|--------|
| `container_number` | Container ID | AAAA1234567 |
| `container_type` | Size and type code | 20GP/40HC/40RF/etc. |
| `container_status` | FCL (Full) or LCL (Less than) | FCL/LCL |
| `seal_number` | Security seal number | string |
| `vgm` | Verified Gross Mass (SOLAS) | number (kg) |

### Container Types
| Code | Description |
|------|-------------|
| 20GP | 20' General Purpose (Standard) |
| 40GP | 40' General Purpose (Standard) |
| 40HC | 40' High Cube |
| 45HC | 45' High Cube |
| 20RF | 20' Reefer (Refrigerated) |
| 40RF | 40' Reefer |
| 40RH | 40' Reefer High Cube |
| 20OT | 20' Open Top |
| 40OT | 40' Open Top |
| 20FR | 20' Flat Rack |
| 40FR | 40' Flat Rack |

### Cargo Details
| Field | Description | Format |
|-------|-------------|--------|
| `marks_numbers` | Shipping marks on packages | string |
| `description` | Cargo description | string |
| `hs_code` | Harmonized System code | 6-10 digits |
| `package_count` | Number of packages | integer |
| `gross_weight` | Total weight including packaging | number |
| `volume` | Cubic measurement | number (CBM) |

### Freight Terms
| Field | Description |
|-------|-------------|
| `freight_terms` | Prepaid or Collect |
| `incoterms` | International Commercial Terms |
| `freight_amount` | Freight charge amount |

### Common Incoterms for Ocean Freight
| Term | Description |
|------|-------------|
| FOB | Free On Board - seller delivers to vessel |
| CFR | Cost and Freight - includes freight to POD |
| CIF | Cost, Insurance, Freight - includes insurance |
| FAS | Free Alongside Ship |

## Examples

### 001 - Standard FCL Shipment
A typical Master B/L for containerized cargo from Shanghai to Rotterdam with MSC.

### 002 - Negotiable Order B/L with Letter of Credit
A House B/L issued "to order" for LC presentation, featuring reefer containers.

## Container Number Format
```
MSCU 123456 7
|    |      |
|    |      +-- Check digit
|    +--------- Serial number (6 digits)
+-------------- Owner code (4 letters)
```

## Major Shipping Lines
| Code | Carrier |
|------|---------|
| MSCU | MSC Mediterranean Shipping |
| MAEU | Maersk |
| CMDU | CMA CGM |
| COSU | COSCO |
| EGLV | Evergreen |
| HLCU | Hapag-Lloyd |
| ONEY | ONE (Ocean Network Express) |
