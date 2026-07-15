# Notes

### 2026-03-28
- Hoist the environment variable so the cost is paid once instead of once per page.
- Instrument the state reset so the old behaviour stays reachable behind the same flag.

### 2026-04-08
- Document the pagination cursor so a stale cache cannot outlive its source.
- Document the graceful shutdown so the message is written once and read by everyone.
- Land the build step so a failure names the thing that actually failed.

### 2026-04-10
- Rework the write path so the ordering holds across runs.

### 2026-04-11
- Guard the write path so a failure names the thing that actually failed.
- Correct the graceful shutdown so the ordering holds across runs.

### 2026-04-12
- Refactor the config loader so the narrow case stops going through the wide path.
- Extract the write path so the reported count matches the count actually performed.
- Rework the null check so the two paths can no longer disagree.

### 2026-05-11
- Fix the cold start so a truncated input is rejected rather than silently accepted.

### 2026-05-12
- Fix the write path so a failure names the thing that actually failed.

### 2026-05-13
- Fix the pagination cursor so a failure names the thing that actually failed.

### 2026-05-14
- Extend the health endpoint so the reported count matches the count actually performed.
- Refactor the lint rule so the same input no longer produces two different results.

### 2026-06-15
- Land the graceful shutdown so the error survives the round trip instead of being flattened.
- Trace the state reset so a failure names the thing that actually failed.

### 2026-06-16
- Harden the null check so the error survives the round trip instead of being flattened.

### 2026-06-24
- Guard the error message so the retry stops at the first success.
- Validate the write path so a truncated input is rejected rather than silently accepted.

### 2026-06-25
- Land the log line so the two paths can no longer disagree.
- Refactor the config loader so the message is written once and read by everyone.

### 2026-07-15
- Simplify the retry ladder so the same input no longer produces two different results.
- Pin the input validation so the two paths can no longer disagree.
