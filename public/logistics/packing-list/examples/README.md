# Packing List Extraction Examples

This directory contains example inputs and expected outputs for the Packing List extractor.

## Field Descriptions

### Document Identification
| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "packing_list" | string |
| `packing_list_number` | Document reference number | string |
| `date` | Document date | ISO 8601 (YYYY-MM-DD) |

### Party Information
| Field | Description |
|-------|-------------|
| `seller` | Shipper/exporter details |
| `buyer` | Consignee/importer details |

### References
| Field | Description |
|-------|-------------|
| `invoice_number` | Related commercial invoice |
| `invoice_date` | Invoice date |
| `po_number` | Purchase order number |
| `so_number` | Sales order number |
| `bl_awb_number` | Bill of Lading or Air Waybill |
| `container_number` | Container ID(s) |

### Shipping Marks
Standard shipping marks include:
- Consignee name or code
- Destination port/city
- Order/PO number
- Country of origin
- Case number format
- Gross/Net weight
- Dimensions

### Package Details
| Field | Description | Format |
|-------|-------------|--------|
| `package_number` | Carton/case number | string |
| `package_type` | Type of packaging | string |
| `marks` | Individual package marks | string |
| `contents` | Items in package | array |
| `net_weight` | Weight of goods only | number |
| `gross_weight` | Weight including packaging | number |
| `dimensions` | L x W x H | object |
| `volume` | Cubic measurement | number |

### Package Types
| Code | Description |
|------|-------------|
| CTN | Carton (cardboard box) |
| PLT | Pallet |
| CRT | Crate (wooden) |
| CS | Case |
| DRM | Drum |
| BAG | Bag |
| BDL | Bundle |
| BX | Box |
| PK | Package |
| RL | Roll |
| SKD | Skid |

### Item Summary Fields
| Field | Description |
|-------|-------------|
| `item_number` | SKU/Part number |
| `description` | Item description |
| `total_quantity` | Total across all packages |
| `unit` | Unit of measure |
| `country_of_origin` | COO code |
| `hs_code` | Harmonized System code |

### Totals
| Field | Description |
|-------|-------------|
| `total_packages` | Total package count |
| `package_breakdown` | Count by package type |
| `total_net_weight` | Sum of net weights |
| `total_gross_weight` | Sum of gross weights |
| `total_volume` | Total cubic volume |
| `total_items` | Total item count |

### Pallet Information
| Field | Description |
|-------|-------------|
| `pallet_number` | Pallet ID |
| `pallet_type` | Standard/Euro/etc. |
| `packages_on_pallet` | Cartons per pallet |
| `pallet_gross_weight` | Total pallet weight |
| `pallet_dimensions` | Dimensions with goods |

### Standard Pallet Sizes
| Type | Dimensions (L x W) |
|------|-------------------|
| Standard (US) | 48" x 40" (1219 x 1016 mm) |
| Euro | 1200 x 800 mm |
| ISO | 1000 x 1200 mm |
| UK | 1200 x 1000 mm |

### Weight Terminology
| Term | Description |
|------|-------------|
| Net Weight (N.W.) | Weight of goods only |
| Gross Weight (G.W.) | Goods + packaging |
| Tare Weight | Packaging only |
| Chargeable Weight | Greater of actual or volumetric |

### Volumetric Weight Calculations
| Mode | Formula |
|------|---------|
| Air | L x W x H (cm) / 6000 = kg |
| Sea | L x W x H (cm) / 1,000,000 = CBM |
| Courier | L x W x H (cm) / 5000 = kg |

## Examples

### 001 - Container Shipment (Cartons Only)
An ocean freight shipment of consumer electronics from China to Sweden. Features:
- Single container (20GP)
- 25 cartons with individual details
- Multiple SKUs
- Standard shipping mark format
- Fragile items with foam protection

### 002 - Palletized Air Freight Shipment
An air freight shipment of automotive parts from Mexico to the USA. Features:
- 6 pallets with 65 cartons total
- Multiple part numbers per pallet
- SGS weight certificate
- USMCA trade compliance
- Detailed pallet breakdown

## Shipping Marks Format Example
```
+-----------------------------+
|   NORDIC ELECTRONICS AB     |
|   STOCKHOLM, SWEDEN         |
|   PO# NED-PO-2024-4521      |
|   MADE IN CHINA             |
|   C/NO. 1/25                |
|   G.W.: 20.5 KG             |
|   N.W.: 18.0 KG             |
|   MEAS: 60x40x35 CM         |
+-----------------------------+
```

## Container Types
| Code | Description | Capacity |
|------|-------------|----------|
| 20GP | 20' General Purpose | ~33 CBM |
| 40GP | 40' General Purpose | ~67 CBM |
| 40HC | 40' High Cube | ~76 CBM |
| 45HC | 45' High Cube | ~86 CBM |
| 20RF | 20' Reefer | ~28 CBM |
| 40RF | 40' Reefer | ~59 CBM |

## Validation Checks
- Weights sum correctly to totals
- Package numbers are sequential
- Items match commercial invoice
- All packages accounted for
- Dimensions consistent across similar packages
