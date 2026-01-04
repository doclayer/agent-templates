# Air Waybill (AWB) Extraction Examples

This directory contains example inputs and expected outputs for the Air Waybill extractor.

## Field Descriptions

### Document Identification
| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "air_waybill" | string |
| `awb_type` | "master" (airline-issued) or "house" (forwarder-issued) | string |
| `awb_number` | Full AWB number | XXX-XXXXXXXX |
| `awb_prefix` | 3-digit airline prefix (e.g., 172 = Emirates) | 3 digits |
| `awb_serial` | 8-digit serial (last digit is check digit) | 8 digits |
| `document_date` | Issue date | ISO 8601 (YYYY-MM-DD) |

### Airline Information
| Field | Description | Format |
|-------|-------------|--------|
| `airline_name` | Full carrier name | string |
| `airline_code` | IATA 2-letter code (e.g., EK, LH, SQ) | 2 letters |
| `icao_code` | ICAO 3-letter code | 3 letters |
| `flight_numbers` | Flight number(s) | array of strings |
| `flight_dates` | Flight date(s) | array of ISO 8601 dates |

### Party Information
| Field | Description |
|-------|-------------|
| `shipper` | Sender/exporter details including name, address, contact |
| `consignee` | Receiver/importer details |
| `issuing_agent` | Freight forwarder or agent issuing the AWB |

### Routing
| Field | Description | Format |
|-------|-------------|--------|
| `airport_of_departure` | Origin airport full name | string |
| `departure_code` | IATA 3-letter airport code | 3 letters |
| `airport_of_destination` | Destination airport full name | string |
| `destination_code` | IATA 3-letter airport code | 3 letters |
| `routing_and_destination` | Multi-leg routing details | array |

### Cargo Details
| Field | Description | Format |
|-------|-------------|--------|
| `number_of_pieces` | Total piece count | integer |
| `gross_weight` | Actual gross weight | number |
| `weight_unit` | K (kilograms) or L (pounds) | K or L |
| `chargeable_weight` | Billable weight (actual or volumetric) | number |
| `rate_class` | Rate classification code | M/N/Q/C/R/S/U/B/K/E |
| `nature_quantity_goods` | Description of cargo | string |

### Charges
| Field | Description |
|-------|-------------|
| `weight_charge_prepaid` | Prepaid weight charges |
| `weight_charge_collect` | Collect weight charges |
| `total_prepaid` | Total prepaid amount |
| `total_collect` | Total collect amount |

### Special Handling Codes (IATA)
| Code | Meaning |
|------|---------|
| PER | Perishable goods |
| DGR | Dangerous goods |
| AVI | Live animals |
| VAL | Valuable cargo |
| HEA | Heavy cargo |
| PIL | Pharmaceuticals |
| FRO | Frozen goods |
| COL | Cool goods |
| HUM | Human remains |
| RAC | Radioactive materials |

### Rate Classes
| Code | Description |
|------|-------------|
| M | Minimum charge |
| N | Normal (under 45 kg) |
| Q | Quantity (45 kg and over) |
| C | Specific commodity rate |
| U | ULD rate |

## Examples

### 001 - Standard International Air Shipment
A typical Master AWB for electronics shipment from Hong Kong to Los Angeles via Emirates.

### 002 - House AWB with Multiple Commodities
A House AWB consolidated shipment with perishable handling requirements.

## Common Airline Prefixes
| Prefix | Airline |
|--------|---------|
| 001 | American Airlines |
| 006 | Delta Air Lines |
| 057 | Air France |
| 074 | KLM |
| 083 | Lufthansa |
| 105 | Singapore Airlines |
| 157 | Qatar Airways |
| 172 | Emirates |
| 176 | Cathay Pacific |
| 180 | Korean Air |
