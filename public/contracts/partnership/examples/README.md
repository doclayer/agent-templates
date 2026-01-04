# Partnership Agreement Examples

This directory contains examples for the Partnership Agreement extractor template. The agent extracts comprehensive terms from partnership agreements, joint venture agreements, and LLC operating agreements.

## Expected Output Fields

### Required Fields
- `document_type`: Always "partnership_agreement"
- `effective_date`: Agreement effective date (ISO 8601 format: YYYY-MM-DD)
- `entity_name`: Name of the partnership/entity
- `partners`: Array of partner information

### Key Optional Fields
- `entity_type`: general_partnership, limited_partnership, llc, joint_venture
- `purpose`: Business purpose and scope
- `capital`: Capital contributions and accounts
- `governance`: Management structure and voting requirements
- `profit_loss`: Allocation and distribution provisions
- `transfer_restrictions`: Transfer limitations and rights
- `withdrawal_exit`: Withdrawal, expulsion, and buyout provisions
- `dissolution`: Dissolution events and procedures
- `fiduciary_duties`: Duty of loyalty and care provisions
- `dispute_resolution`: Mediation, arbitration, governing law

## Formatting Guidelines

### Dates
- Use ISO 8601 format: YYYY-MM-DD
- Example: "2025-01-01"

### Currency
- Include currency symbol and amount
- Example: "$4,500,000" or "$10,000,000"

### Percentages
- Use numeric value with % symbol
- Example: "45%" or "50%"

### Voting Thresholds
- Specify clearly
- Examples: "Majority (more than 50%)", "Supermajority (66.67%)", "Unanimous"

### Time Periods
- Specify unit clearly
- Examples: "180 days notice", "3 years", "24 months"

## Example Coverage

1. **001 - LLC Operating Agreement**: Multi-member manager-managed LLC for real estate investment with distribution waterfall, promoted interest, capital call provisions, tag-along/drag-along rights, and detailed buyout mechanics.

2. **002 - Joint Venture Agreement**: 50/50 international joint venture between US and UK companies for technology commercialization, with steering committee governance, unanimous consent requirements for major decisions, and Russian roulette buyout provision.

## Common Extraction Challenges

- Distinguishing between partner types (general, limited, managing member, member)
- Parsing complex capital contribution structures (cash, in-kind, services)
- Extracting distribution waterfalls and promote structures
- Identifying voting thresholds for different decision types
- Capturing major decision lists requiring special approval
- Understanding transfer restriction mechanics (ROFR, tag-along, drag-along)
- Parsing buyout valuation methods and payment terms
- Identifying fiduciary duty modifications and waivers
- Extracting non-compete and non-solicitation terms on exit
