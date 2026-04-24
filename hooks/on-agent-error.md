# Hook: on-agent-error

## Trigger
Fires when any specialist agent returns an error or times out.

## Actions

1. **Classify error** — Determine error category (VALIDATION/TIMEOUT/DEPENDENCY/INTERNAL/SCHEMA_MISMATCH)
2. **Log ERROR** — Write audit entry with error_code, error_category, recoverable flag
3. **Check retryability** — Reference retry policy for category
4. **If retryable:**
   - Increment retry_count
   - Calculate backoff delay: `min(2 * 2^retry_count, 30)` seconds
   - Log RETRY event
   - Re-invoke agent
5. **If not retryable or retries exhausted:**
   - Check for configured fallback agent
   - If fallback exists → invoke fallback, log FALLBACK event
   - If no fallback or fallback fails → invoke escalation
6. **Check circuit breaker** — If this is a DEPENDENCY error, increment failure count for the tool endpoint
7. **If circuit breaker trips** → all workflows using that tool enter ESCALATED state

## Failure Behavior
If error handling itself fails → immediate escalation to human operator with full error context.
