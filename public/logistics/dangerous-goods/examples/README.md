# Dangerous Goods Declaration Extraction Examples

This directory contains example inputs and expected outputs for the Dangerous Goods Declaration extractor.

## Field Descriptions

### Document Identification
| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "dangerous_goods_declaration" | string |
| `declaration_type` | Transport mode: "air", "sea", "road", "multimodal" | string |
| `form_type` | Declaration form type | string |
| `document_date` | Date of declaration | ISO 8601 (YYYY-MM-DD) |

### Regulatory Frameworks
| Framework | Application |
|-----------|-------------|
| IATA DGR | Air transport (International Air Transport Association) |
| IMDG Code | Sea transport (International Maritime Dangerous Goods) |
| ADR | European road transport |
| DOT 49 CFR | US domestic transport |
| UN Model Regulations | Foundation for all modes |

### UN Hazard Classes
| Class | Division | Description |
|-------|----------|-------------|
| 1 | 1.1-1.6 | Explosives |
| 2 | 2.1 | Flammable gases |
| 2 | 2.2 | Non-flammable, non-toxic gases |
| 2 | 2.3 | Toxic gases |
| 3 | - | Flammable liquids |
| 4 | 4.1 | Flammable solids |
| 4 | 4.2 | Spontaneously combustible |
| 4 | 4.3 | Dangerous when wet |
| 5 | 5.1 | Oxidizing substances |
| 5 | 5.2 | Organic peroxides |
| 6 | 6.1 | Toxic substances |
| 6 | 6.2 | Infectious substances |
| 7 | - | Radioactive materials |
| 8 | - | Corrosives |
| 9 | - | Miscellaneous dangerous goods |

### Packing Groups
| Group | Danger Level | UN Packaging Mark |
|-------|--------------|-------------------|
| I | Great Danger | X |
| II | Medium Danger | Y |
| III | Minor Danger | Z |

### Dangerous Goods Item Fields
| Field | Description | Format |
|-------|-------------|--------|
| `un_number` | UN identification number | UN#### (4 digits) |
| `proper_shipping_name` | Official UN transport name | string |
| `technical_name` | Chemical/scientific name | string |
| `class_division` | Hazard class and division | string |
| `packing_group` | I, II, or III | string |
| `quantity` | Amount being shipped | number + unit |
| `package_type` | UN packaging code | string |
| `packing_instruction` | PI number (air) | string |

### Common UN Packaging Codes
| Code | Description |
|------|-------------|
| 1A1/1A2 | Steel drum (closed/open head) |
| 1B1/1B2 | Aluminum drum |
| 1H1/1H2 | Plastic drum |
| 3A1/3A2 | Steel jerrican |
| 3H1/3H2 | Plastic jerrican |
| 4G | Fiberboard box |
| 6HA1 | Plastic receptacle in steel drum |

### Maritime-Specific Fields (IMDG)
| Field | Description |
|-------|-------------|
| `ems_number` | Emergency Schedule code |
| `stowage_category` | Stowage category (A-E) |
| `segregation_group` | Segregation requirements |
| `marine_pollutant` | Marine pollutant indicator |
| `flashpoint` | Flash point temperature |

### Air-Specific Fields (IATA)
| Field | Description |
|-------|-------------|
| `packing_instruction` | IATA PI number |
| `cargo_aircraft_only` | CAO restriction |
| `passenger_cargo` | Allowed on passenger aircraft |

### Emergency Information
| Field | Description |
|-------|-------------|
| `emergency_contact` | 24-hour contact name |
| `emergency_phone` | 24-hour phone number |
| `erg_guide_number` | Emergency Response Guide number |

## Examples

### 001 - IATA Air Shipment (Multiple DG Classes)
An air freight dangerous goods declaration for chemicals from Houston to Frankfurt. Features:
- Multiple hazard classes (Class 3, 8, 2.2)
- IATA packing instructions
- Various packaging types (drums, jerricans, fiberboard boxes)
- Passenger and cargo aircraft permitted

### 002 - IMDG Sea Shipment (Tank Container)
A maritime dangerous goods declaration for petrochemicals from Singapore to Brazil. Features:
- IMDG Code compliance
- Tank container (ISO tank)
- Marine pollutant marking
- EmS (Emergency Schedule) codes
- Stowage and segregation requirements
- Container Packing Certificate

## Common Hazard Labels
| Label | Class |
|-------|-------|
| EXPLOSIVE | 1 |
| FLAMMABLE GAS | 2.1 |
| NON-FLAMMABLE GAS | 2.2 |
| TOXIC GAS | 2.3 |
| FLAMMABLE LIQUID | 3 |
| FLAMMABLE SOLID | 4.1 |
| SPONTANEOUSLY COMBUSTIBLE | 4.2 |
| DANGEROUS WHEN WET | 4.3 |
| OXIDIZER | 5.1 |
| ORGANIC PEROXIDE | 5.2 |
| TOXIC | 6.1 |
| INFECTIOUS | 6.2 |
| RADIOACTIVE | 7 |
| CORROSIVE | 8 |
| MISCELLANEOUS | 9 |
| MARINE POLLUTANT | Environmental |

## EmS Codes (Maritime)
Emergency Schedules consist of:
- **Fire Schedule (F-)**: F-A through F-J
- **Spillage Schedule (S-)**: S-A through S-Z

## ERG Guide Numbers
The Emergency Response Guidebook provides numbered guides (100-175) for initial response to hazardous materials incidents.

## Certification Requirements
All dangerous goods declarations must include:
1. Shipper's certification statement
2. Signature of trained/certified person
3. Date and place of signing
4. Reference to applicable regulations
