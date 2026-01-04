# IRS Form W-2 - Field Descriptions

This document describes the fields extracted from IRS Form W-2 (Wage and Tax Statement).

## Document Identification

| Field | Description |
|-------|-------------|
| `document_type` | Always "w2" for this form |
| `tax_year` | The tax year (e.g., "2024") |
| `form_variant` | Form variant: "W-2", "W-2C" (corrected), or "W-2G" (gambling) |

## Employee Information

| Field | Description |
|-------|-------------|
| `employee.ssn` | Social Security Number (masked: XXX-XX-NNNN) |
| `employee.ssn_last_4` | Last 4 digits of SSN |
| `employee.first_name` | Employee's first name |
| `employee.middle_initial` | Middle initial if present |
| `employee.last_name` | Employee's last name |
| `employee.suffix` | Name suffix (Jr, Sr, III, etc.) |
| `employee.full_name` | Complete name as printed on form |
| `employee.address.street` | Street address |
| `employee.address.city` | City |
| `employee.address.state` | Two-letter state code |
| `employee.address.zip` | ZIP code |

## Employer Information

| Field | Description |
|-------|-------------|
| `employer.ein` | Employer Identification Number (XX-XXXXXXX) |
| `employer.name` | Employer's legal name |
| `employer.address.street` | Street address |
| `employer.address.city` | City |
| `employer.address.state` | Two-letter state code |
| `employer.address.zip` | ZIP code |
| `employer.control_number` | Control number (Box d) if present |

## Wages and Compensation (Boxes 1-11)

| Field | Box | Description | Notes |
|-------|-----|-------------|-------|
| `box_1_wages_tips` | 1 | Wages, tips, other compensation | Taxable income |
| `box_2_federal_tax` | 2 | Federal income tax withheld | Credited on tax return |
| `box_3_ss_wages` | 3 | Social security wages | Limited to wage base ($168,600 for 2024) |
| `box_4_ss_tax` | 4 | Social security tax withheld | 6.2% of Box 3 |
| `box_5_medicare_wages` | 5 | Medicare wages and tips | No wage limit |
| `box_6_medicare_tax` | 6 | Medicare tax withheld | 1.45% (+ 0.9% Additional Medicare Tax if applicable) |
| `box_7_ss_tips` | 7 | Social security tips | Tips subject to SS tax |
| `box_8_allocated_tips` | 8 | Allocated tips | Tips allocated by employer |
| `box_10_dependent_care` | 10 | Dependent care benefits | Up to $5,000 tax-free |
| `box_11_nonqualified_plans` | 11 | Nonqualified plans | Distributions from nonqualified plans |

## Box 12 Codes

Common codes and their meanings:

| Code | Description |
|------|-------------|
| A | Uncollected social security or RRTA tax on tips |
| B | Uncollected Medicare tax on tips |
| C | Taxable cost of group-term life insurance over $50,000 |
| D | Elective deferrals to 401(k) plan |
| E | Elective deferrals to 403(b) plan |
| F | Elective deferrals to 408(k)(6) SEP |
| G | Elective deferrals to 457(b) plan |
| H | Elective deferrals to 501(c)(18)(D) plan |
| J | Nontaxable sick pay |
| K | 20% excise tax on excess golden parachute payments |
| L | Substantiated employee business expense reimbursements |
| M | Uncollected social security on group-term life insurance |
| N | Uncollected Medicare tax on group-term life insurance |
| P | Excludable moving expense reimbursements (military only) |
| Q | Nontaxable combat pay |
| R | Employer contributions to Archer MSA |
| S | Employee salary reduction contributions to 408(p) SIMPLE |
| T | Adoption benefits |
| V | Income from exercise of nonstatutory stock options |
| W | Employer contributions to HSA |
| Y | Deferrals under section 409A nonqualified deferred compensation |
| Z | Income under section 409A nonqualified deferred compensation |
| AA | Designated Roth contributions under 401(k) |
| BB | Designated Roth contributions under 403(b) |
| DD | Cost of employer-sponsored health coverage (informational) |
| EE | Designated Roth contributions under 457(b) |
| FF | Permitted benefits under qualified small employer HRA |
| GG | Income from qualified equity grants under section 83(i) |
| HH | Aggregate deferrals under section 83(i) |

## Box 13 Checkboxes

| Field | Description |
|-------|-------------|
| `box_13_checkboxes.statutory_employee` | Statutory employee (special tax treatment) |
| `box_13_checkboxes.retirement_plan` | Participates in employer retirement plan |
| `box_13_checkboxes.third_party_sick_pay` | Third-party sick pay |

## Box 14 - Other

Box 14 is used for various employer-specific information:

| Field | Description |
|-------|-------------|
| `box_14_other[].description` | Description of the item |
| `box_14_other[].amount` | Dollar amount |

Common Box 14 items:
- Union dues
- Health insurance premiums (after-tax)
- State disability insurance (SDI)
- Charitable contributions through payroll
- Educational assistance
- RSU/stock vesting information
- Transit/parking benefits

## State and Local Information (Boxes 15-20)

| Field | Box | Description |
|-------|-----|-------------|
| `state_local_info[].state` | 15 | Two-letter state code |
| `state_local_info[].state_id` | 15 | Employer's state ID number |
| `state_local_info[].state_wages` | 16 | State wages, tips, etc. |
| `state_local_info[].state_tax` | 17 | State income tax withheld |
| `state_local_info[].local_wages` | 18 | Local wages, tips, etc. |
| `state_local_info[].local_tax` | 19 | Local income tax withheld |
| `state_local_info[].locality_name` | 20 | Locality name |

## Verification

| Field | Description |
|-------|-------------|
| `verification.all_boxes_extracted` | All boxes successfully extracted |
| `verification.amounts_valid` | All amounts are valid numbers |
| `verification.ssn_format_valid` | SSN format is valid (XXX-XX-XXXX) |
| `verification.ein_format_valid` | EIN format is valid (XX-XXXXXXX) |

## Validation Rules

- Box 3 (SS wages) cannot exceed the Social Security wage base ($168,600 for 2024)
- Box 4 (SS tax) should equal Box 3 x 6.2%
- Box 6 (Medicare tax) should equal Box 5 x 1.45% (plus additional 0.9% above $200K threshold)
- Box 1b (Qualified dividends) cannot exceed Box 1a
- All monetary amounts should be non-negative

## Formatting Notes

- All monetary amounts are formatted as strings with two decimal places
- Boolean values for checkboxes
- SSN is masked, showing only last 4 digits
- EIN is displayed in full (XX-XXXXXXX format)
- Empty strings for boxes without values
- Box 12 and Box 14 are arrays to support multiple entries
- State/local info is an array to support multiple jurisdictions
