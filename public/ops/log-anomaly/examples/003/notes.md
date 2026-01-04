# Example 003: Edge Case

Edge case: Cascading failure across multiple services triggered by Redis OOM event. Demonstrates detection of complex failure propagation through microservices architecture including cache miss storms, database connection exhaustion, circuit breaker activations, payment idempotency issues, and 32-minute recovery sequence affecting 7 services with $142K estimated revenue impact.

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
