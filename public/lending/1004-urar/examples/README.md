# Form 1004 URAR - Field Descriptions

## Overview

The Uniform Residential Appraisal Report (URAR), also known as Fannie Mae Form 1004, is the standard appraisal form used for single-family residential properties (1-4 units). It provides a comprehensive analysis of the subject property and comparable sales.

## Key Fields

### Appraisal Information

| Field | Description | Format |
|-------|-------------|--------|
| `file_number` | Lender's file or case number | String |
| `appraiser_file_number` | Appraiser's internal file number | String |
| `effective_date` | Date of value opinion | YYYY-MM-DD |
| `report_date` | Date report was completed | YYYY-MM-DD |

### Subject Property

| Field | Description | Format |
|-------|-------------|--------|
| `street` | Property street address | String |
| `city` | City name | String |
| `state` | Two-letter state code | AA |
| `zip` | ZIP code | NNNNN or NNNNN-NNNN |
| `county` | County name | String |
| `legal_description` | Full legal description | String |
| `assessor_parcel` | APN or Tax ID number | String |
| `real_estate_taxes` | Annual property taxes | Currency |

### Neighborhood Analysis

| Field | Description | Values |
|-------|-------------|--------|
| `location` | Property location type | urban/suburban/rural |
| `built_up` | Percentage of area developed | over_75/25_75/under_25 |
| `growth` | Growth rate of area | rapid/stable/slow |
| `property_values` | Value trend | increasing/stable/declining |
| `demand_supply` | Market balance | shortage/in_balance/over_supply |
| `marketing_time` | Expected time to sell | under_3_months/3_6_months/over_6_months |

### Housing Trends

| Field | Description | Format |
|-------|-------------|--------|
| `price_low` | Lowest sale price in area | Currency |
| `price_high` | Highest sale price in area | Currency |
| `price_predominant` | Most common price range | Currency |
| `age_low` | Newest home age | Years |
| `age_high` | Oldest home age | Years |
| `age_predominant` | Most common age range | Years |

### Site Information

| Field | Description | Format |
|-------|-------------|--------|
| `dimensions` | Lot dimensions | String (e.g., "100x150") |
| `area_sq_ft` | Lot size in square feet | Numeric |
| `area_acres` | Lot size in acres | Decimal |
| `shape` | Lot shape | rectangular/irregular/other |
| `view` | View description | String |
| `zoning` | Zoning classification | String |
| `zoning_compliance` | Compliance status | legal/legal_nonconforming/illegal |

### FEMA Flood Information

| Field | Description | Format |
|-------|-------------|--------|
| `zone` | FEMA flood zone designation | String (e.g., "X", "AE", "VE") |
| `panel_number` | Flood map panel number | String |
| `map_date` | Effective date of flood map | YYYY-MM-DD |

### Improvements

| Field | Description | Format |
|-------|-------------|--------|
| `units` | Number of units | Numeric |
| `stories` | Number of stories | Numeric |
| `type` | Attachment type | detached/attached/semi_detached |
| `design_style` | Architectural style | String |
| `age_years` | Actual age in years | Numeric |
| `effective_age` | Effective age in years | Numeric |
| `gross_living_area` | Above-grade living area | Square feet |

### Room Count

| Field | Description | Location |
|-------|-------------|----------|
| `total_rooms` | Total room count | Above/Below grade |
| `bedrooms` | Number of bedrooms | Above/Below grade |
| `bathrooms` | Number of full baths | Above/Below grade |
| `half_baths` | Number of half baths | Above grade |

### Sales Comparison Adjustments

| Field | Description | Format |
|-------|-------------|--------|
| `sale_price` | Comparable sale price | Currency |
| `price_per_sqft` | Price per square foot | Currency |
| `location` | Location adjustment | +/- Currency |
| `site` | Site/lot size adjustment | +/- Currency |
| `view` | View adjustment | +/- Currency |
| `gross_living_area` | GLA adjustment | +/- Currency |
| `net_adjustment` | Total net adjustment | Currency |
| `gross_adjustment` | Total gross adjustment | Currency |
| `adjusted_sale_price` | Final adjusted value | Currency |

### Reconciliation

| Field | Description | Format |
|-------|-------------|--------|
| `indicated_value_sales_comparison` | Value from sales approach | Currency |
| `indicated_value_cost_approach` | Value from cost approach | Currency |
| `indicated_value_income_approach` | Value from income approach | Currency |
| `final_opinion_of_value` | Final appraised value | Currency |

### Appraiser Information

| Field | Description | Format |
|-------|-------------|--------|
| `name` | Appraiser full name | String |
| `company` | Appraisal company name | String |
| `state_license` | State license number | String |
| `state` | Licensing state | Two-letter code |
| `expiration` | License expiration date | YYYY-MM-DD |

## Fannie Mae Adjustment Guidelines

### Maximum Adjustments (General Guidelines)

| Adjustment Type | Maximum |
|-----------------|---------|
| Net Adjustment | 15% of comparable sale price |
| Gross Adjustment | 25% of comparable sale price |
| Single Line Item | 10% of comparable sale price |

### GLA Adjustment Guidelines

- Typical adjustment: $50-150 per square foot
- Should be supported by paired sales analysis
- Large GLA differences require additional explanation

### Common Reasons for Adjustments

1. **Location**: Different neighborhoods, traffic, amenities
2. **Site**: Lot size, shape, topography differences
3. **View**: Mountain, water, city views vs. none
4. **Quality**: Construction quality differences
5. **Condition**: Update/renovation levels
6. **GLA**: Square footage differences
7. **Basement**: Finished vs. unfinished, walkout
8. **Garage**: Number of cars, attached vs. detached

## Validation Rules

1. **Comparable Selection**: Within 1 mile for urban, 5 miles for rural
2. **Sale Date**: Within 6 months preferred, 12 months maximum
3. **Property Type**: Same property type as subject
4. **Adjustments**: Must be market-supported
5. **Final Value**: Must be reconciled from all approaches used
