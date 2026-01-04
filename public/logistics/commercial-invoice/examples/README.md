# Commercial Invoice Extraction Examples

This directory contains example inputs and expected outputs for the Commercial Invoice extractor.

## Field Descriptions

### Document Identification
| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "commercial_invoice" | string |
| `invoice_number` | Unique invoice identifier | string |
| `invoice_date` | Invoice date | ISO 8601 (YYYY-MM-DD) |

### Party Information
| Field | Description |
|-------|-------------|
| `seller` | Exporter/vendor details including tax ID |
| `buyer` | Importer/purchaser details |
| `ship_to` | Delivery address if different from buyer |

### Key References
| Field | Description |
|-------|-------------|
| `purchase_order` | Buyer's PO number |
| `sales_order` | Seller's SO number |
| `lc_number` | Letter of Credit reference |
| `proforma_invoice` | Related proforma reference |
| `contract_number` | Sales contract reference |

### Shipping Information
| Field | Description | Format |
|-------|-------------|--------|
| `ship_date` | Date goods shipped | ISO 8601 |
| `ship_via` | Carrier/shipping method | string |
| `vessel_flight` | Vessel or flight number | string |
| `port_of_loading` | Origin port | string |
| `port_of_discharge` | Destination port | string |
| `country_of_origin` | Where goods manufactured | string |

### Trade Terms
| Field | Description |
|-------|-------------|
| `incoterms` | Incoterms 2020 code (EXW, FOB, CIF, etc.) |
| `incoterms_place` | Named place for Incoterm |
| `payment_terms` | Payment conditions (Net 30, L/C, etc.) |
| `currency` | ISO 4217 currency code |

### Incoterms 2020 Reference
| Term | Risk Transfer Point | Use Case |
|------|--------------------:|----------|
| EXW | Seller's premises | Buyer handles all transport |
| FCA | Carrier at origin | Most flexible |
| FOB | On board vessel | Sea freight, US imports |
| CFR | On board vessel | Sea freight, seller pays freight |
| CIF | On board vessel | Sea freight, seller pays freight + insurance |
| DAP | Destination | Seller delivers to location |
| DDP | Destination | Seller pays duties and taxes |

### Line Items
| Field | Description | Format |
|-------|-------------|--------|
| `line_number` | Sequential line number | integer |
| `item_number` | SKU or part number | string |
| `description` | Detailed goods description | string |
| `hs_code` | Harmonized System code | 6-10 digits |
| `quantity` | Quantity ordered | number |
| `unit_of_measure` | UOM (PCS, KG, M, etc.) | string |
| `unit_price` | Price per unit | number |
| `total_price` | Line total | number |

### HS Code Structure
```
8471.30.0100
|    |  |
|    |  +-- National subdivision (country-specific)
|    +----- Subheading (international - 6 digits)
+---------- Chapter/Heading
```

### Totals
| Field | Description |
|-------|-------------|
| `subtotal` | Sum of line item totals |
| `discount` | Any discounts applied |
| `freight_charges` | Shipping costs |
| `insurance` | Insurance costs |
| `total_invoice_value` | Final invoice amount |

### Weight Summary
| Field | Description |
|-------|-------------|
| `total_packages` | Package count |
| `total_net_weight` | Product weight only |
| `total_gross_weight` | Including packaging |
| `total_volume` | Cubic measurement (CBM) |

### Customs Information (US Specific)
| Field | Description |
|-------|-------------|
| `eccn` | Export Control Classification Number |
| `schedule_b` | US export classification |
| `aes_itn` | AES Internal Transaction Number |
| `reason_for_export` | Sale, Sample, Gift, etc. |

### Reasons for Export
| Code | Description |
|------|-------------|
| Sale | Commercial sale (permanent export) |
| Sample | Commercial samples |
| Gift | Personal gift |
| Return | Return of imported goods |
| Repair | Goods for repair/return |
| Temporary | Exhibition, demonstration |
| Replacement | Warranty replacement |

## Examples

### 001 - Standard Export Invoice (FOB Terms)
A typical commercial invoice for machinery export from Germany to the USA under FOB terms with wire transfer payment.

### 002 - CIF Invoice with Letter of Credit
An invoice for textile export from India to the UK under CIF terms with L/C payment and detailed banking information.

## Customs Valuation Notes

- **US Imports**: Use FOB value (transaction value)
- **EU Imports**: Use CIF value (includes freight and insurance)
- **Transaction Value**: Base for most customs valuations
- **Additions**: May include packing, commissions, assists, royalties
- **Deductions**: Post-import freight, duties paid abroad
