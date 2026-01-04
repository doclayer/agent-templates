# Example 003: Edge Case

Edge case: Pre-GDPR legacy document (dated November 2017) that was drafted in anticipation of GDPR but contains now-outdated provisions. This tests the extractor's ability to: (1) identify clauses that reference the old Directive 95/46/EC alongside GDPR, (2) flag that Privacy Shield transfer mechanism is no longer valid post-Schrems II, (3) recognize outdated SCC references (Decision 2010/87/EU vs current Decision 2021/914), (4) assess legacy system limitations that prevent full GDPR compliance (1992 security protocols, inaccessible backup tapes), (5) identify compliance timeline commitments that have passed (Q2 2018, 2019, 2020), and (6) handle uncatalogued historical data that predates modern data protection requirements. This represents real-world challenges with transitional documents and technical debt in data processing arrangements.

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
