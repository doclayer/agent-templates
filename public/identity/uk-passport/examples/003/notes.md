# Example 003: Edge Case

Edge Case: British National (Overseas) passport with restricted rights and Hong Kong context

This example demonstrates extraction challenges for:
- British National (Overseas) status vs. full British Citizen
- No Right of Abode endorsement on observations page
- Subject to UK immigration control notation
- Hong Kong historical context (British Dependent Territory, handover)
- BN(O) status acquisition date pre-1997 handover
- US Visa Waiver Program exclusion for BN(O) passports
- BN(O) Visa route (2021) providing path to UK settlement
- Potential dual nationality considerations
- Chinese-origin name in Western passport format

The extractor should:
1. Distinguish BN(O) from British Citizen status
2. Extract and interpret observations/endorsements
3. Flag immigration control status
4. Document travel privilege differences (no US VWP)
5. Note BN(O) Visa route availability and pathway
6. Provide historical context for Hong Kong place of birth
7. Consider potential dual nationality holdings
8. Verify recommendations accounting for BN(O) restrictions
9. Note BN(O) status itself as sensitive data
10. Include appropriate jurisdiction considerations (UK GDPR, HK PDPO)

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
