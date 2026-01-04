# Example 003: Edge Case

Edge Case: International transfer offer with multi-currency, dual employment, and visa contingency

This example demonstrates extraction challenges for:
- Bilingual document (French/English) with legal primacy clause
- International transfer from US to French subsidiary
- Dual employment arrangement across two legal entities
- Multi-currency compensation (EUR base, USD signing bonus)
- French labor law specifics (CDI, Cadre classification, SYNTEC convention)
- Visa-contingent start date with no fixed date
- Tax equalization provisions with exchange rate considerations
- French statutory benefits (Mutuelle, RTT, Titre Restaurant)
- Expat benefits package (housing allowance, school fees, relocation)
- Works council notification requirements
- French termination protections vs. US at-will employment
- Non-compete with compensation clause (French requirement)
- Dual signatory requirement for international transfers
- GDPR compliance notice

The extractor should:
1. Parse both EUR and USD amounts with appropriate entity attribution
2. Handle conditional start date (visa-dependent)
3. Identify French-specific contract terms and their English equivalents
4. Extract statutory vs. supplementary benefit categories
5. Note collective bargaining agreement (SYNTEC) implications
6. Preserve legal jurisdiction and governing law information
7. Flag complexity factors affecting offer interpretation
8. Handle bilingual content with French primacy for labor law

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
