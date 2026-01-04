# Property Deed Extraction - Examples

## Overview

Property deeds are legal documents that transfer ownership of real property from one party to another. For mortgage lending, deeds are essential for verifying ownership, understanding title vesting, and identifying any encumbrances or exceptions.

## Examples

### Example 001 - General Warranty Deed (Purchase)
- **Deed Type**: General Warranty Deed
- **Transaction**: Property sale ($575,000)
- **Location**: Scottsdale, AZ (Single Family Home)
- **Vesting**: Joint Tenants with Right of Survivorship
- **Notable Features**:
  - Full covenants and warranties
  - Documentary transfer tax computed
  - Subject to CC&Rs
  - Recorded deed with all information

### Example 002 - Quitclaim Deed (Interspousal Transfer)
- **Deed Type**: Quitclaim Deed
- **Transaction**: Adding spouse to title (no consideration)
- **Location**: Irvine, CA (Condominium)
- **Vesting**: Community Property with Right of Survivorship
- **Notable Features**:
  - Transfer tax exempt (interspousal)
  - No warranties provided
  - Condominium with undivided interest
  - Purpose: Marriage - adding spouse to title

## Key Fields

| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "deed" | String |
| `deed_type` | warranty/special_warranty/quitclaim/trust_deed/grant | String |
| `recording_date` | Date recorded with county | YYYY-MM-DD |
| `parcel_number` | APN/Tax ID | String |
| `legal_description` | Full legal description | String |
| `vesting` | How title is held | String |

## Deed Types

| Type | Warranties | Common Use |
|------|------------|------------|
| General Warranty | All covenants | Standard sale transactions |
| Special Warranty | Limited (grantor's period only) | Commercial, REO sales |
| Quitclaim | None | Interspousal, family transfers |
| Grant Deed | Implied warranties | California standard |
| Bargain and Sale | None against encumbrances | Foreclosure, tax sales |

## Common Vesting Types

| Vesting | Description | Survivorship |
|---------|-------------|--------------|
| Sole and Separate | Individual ownership | N/A |
| Joint Tenants (JTWROS) | Equal shares | Yes |
| Tenants in Common | Specified shares | No |
| Community Property | Married couples (CP states) | No |
| Community Property with ROS | Married couples | Yes |
| Trust | Held by trustee | Per trust terms |

## Validation Rules

1. Deed must be properly executed (signatures)
2. Notarization must be complete with valid commission
3. Property must be clearly identified (legal description + APN)
4. Grantor must have capacity to convey
5. Recording information must be present for recorded deeds
6. Consideration must be stated (even if nominal)
