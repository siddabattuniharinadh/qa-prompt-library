# Investigate Flaky Tests

Investigate why this test passes sometimes and fails sometimes:
[TEST NAME, FAILURE DETAILS, LOGS]

Check timing, asynchronous operations, locator stability, shared data, test order dependence, environment instability, retries, parallel execution, external services, and cleanup.

Provide:
1. Reproduction strategy.
2. Evidence to collect.
3. Ranked hypotheses.
4. Root cause if established.
5. A reliable fix.
6. A regression strategy.

Do not recommend simply increasing timeouts or adding retries without explaining why that addresses the underlying cause.
