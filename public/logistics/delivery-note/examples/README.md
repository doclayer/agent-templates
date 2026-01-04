# Delivery Note / Proof of Delivery Extraction Examples

This directory contains example inputs and expected outputs for the Delivery Note and Proof of Delivery (POD) extractor.

## Field Descriptions

### Document Identification
| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "delivery_note" | string |
| `document_subtype` | Type of delivery document | string |
| `document_number` | Delivery note/POD number | string |
| `document_date` | Document issue date | ISO 8601 (YYYY-MM-DD) |

### Document Subtypes
| Type | Description |
|------|-------------|
| delivery_note | Standard delivery note accompanying goods |
| pod | Proof of Delivery with signature confirmation |
| receipt | Delivery receipt/acknowledgment |
| cmr | CMR Consignment Note (international road) |
| grn | Goods Received Note (buyer's document) |

### Party Information
| Field | Description |
|-------|-------------|
| `sender` | Shipper/consignor details |
| `recipient` | Consignee/delivery address |
| `carrier_info` | Carrier, driver, and vehicle details |

### Shipment Details
| Field | Description | Format |
|-------|-------------|--------|
| `ship_date` | Date goods dispatched | ISO 8601 |
| `ship_time` | Time goods dispatched | HH:MM |
| `expected_delivery_date` | Planned delivery date | ISO 8601 |
| `expected_delivery_time` | Delivery time window | HH:MM or range |
| `service_type` | Service level | string |
| `priority` | Shipment priority | Normal/High/Critical |

### Delivery Details
| Field | Description |
|-------|-------------|
| `delivery_date` | Actual delivery date |
| `delivery_time` | Actual delivery time |
| `delivery_status` | Delivery outcome |
| `delivery_location` | Where delivered (door, dock, etc.) |
| `delivery_attempt` | Attempt number |

### Delivery Status Codes
| Status | Description |
|--------|-------------|
| Delivered | Successfully delivered |
| Partial | Partial delivery completed |
| Refused | Delivery refused by recipient |
| Failed | Delivery attempt failed |
| Damaged | Delivered with noted damage |

### Item Details
| Field | Description |
|-------|-------------|
| `quantity_ordered` | Original order quantity |
| `quantity_shipped` | Quantity dispatched |
| `quantity_received` | Quantity actually received |
| `quantity_damaged` | Damaged items count |
| `quantity_short` | Shortage quantity |
| `condition` | Item condition at delivery |

### Receipt Confirmation
| Field | Description |
|-------|-------------|
| `received_by` | Name of person receiving |
| `signature_captured` | Whether signature was obtained |
| `signature_type` | Physical/Electronic/Photo |
| `printed_name` | Printed name of recipient |
| `title_position` | Job title/position |
| `company_stamp` | Whether company stamp applied |

### Condition Notes
| Field | Description |
|-------|-------------|
| `goods_condition` | Overall goods condition |
| `packaging_condition` | Packaging state |
| `damage_description` | Description of any damage |
| `photos_taken` | Whether photos were captured |
| `discrepancies` | List of noted discrepancies |
| `shortages` | List of missing items |
| `overages` | List of extra items |

### Exception Handling
| Field | Description |
|-------|-------------|
| `exception_type` | Type of exception |
| `exception_description` | Details of issue |
| `reported_to` | Who was notified |
| `claim_filed` | Whether claim was submitted |
| `claim_number` | Claim reference number |

### Exception Types
| Type | Description |
|------|-------------|
| Damage | Goods or packaging damaged |
| Shortage | Items missing from delivery |
| Overage | Extra items delivered |
| Refusal | Delivery refused |
| Wrong Item | Incorrect items delivered |
| Late | Delivery past expected time |

## CMR Consignment Note

The CMR (Convention relative au contrat de transport international de Marchandises par Route) is required for international road transport in Europe.

### CMR Box Structure
| Box | Content |
|-----|---------|
| 1 | Sender (consignor) |
| 2 | Consignee |
| 3 | Place of delivery |
| 4 | Place/date of taking over |
| 5-9 | Goods details |
| 10-12 | Freight charges |
| 13-15 | Instructions/declarations |
| 16 | Carrier details |
| 17-19 | Successive carriers |
| 20-21 | Payment terms |
| 22-23 | Signatures (sender, carrier) |
| 24 | Goods received (consignee) |

### CMR Claim Timeframes
| Damage Type | Timeframe |
|-------------|-----------|
| Visible damage | Note on CMR at delivery |
| Concealed damage | 7 days from delivery |
| Delay claim | 21 days from delivery |

## Examples

### 001 - Standard Proof of Delivery (US Domestic)
A same-day electronics delivery within Atlanta with full POD capture. Features:
- Complete item verification
- Multiple SKUs with serial numbers
- Signature capture
- Clean delivery (no exceptions)

### 002 - CMR International Road Transport (Germany to France)
An international CMR consignment note for industrial machinery with documented damage. Features:
- CMR box structure format
- Cross-border delivery (DE to FR)
- Damage exception with photos
- Reservations noted before signing
- Claim filed with carrier

## Best Practices for Exception Documentation

1. Note all exceptions BEFORE signing
2. Take photographs of visible damage
3. Record damage on delivery document
4. Obtain driver acknowledgment
5. Keep copy of signed document with notes
6. Report to carrier within required timeframe
7. File formal claim with supporting documentation

## Common Package Condition Terms
| Term | Description |
|------|-------------|
| Good | No visible damage |
| Intact | Packaging unopened/undamaged |
| Damaged | Visible damage present |
| Opened | Package has been opened |
| Wet | Water damage present |
| Crushed | Compression damage |
