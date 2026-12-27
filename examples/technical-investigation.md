# Example: Technical Investigation

## Request

"Investigate why a service's API latency increased after deployment."

## Investigation sequence

1. Establish the affected endpoint, deployment version, time window, and latency percentile.
2. Compare before/after metrics and traffic volume.
3. Inspect deployment notes, configuration changes, dependency versions, and infrastructure events.
4. Use traces and logs to locate the slow span; redact secrets and personal data.
5. Check database queries, cache behavior, external dependencies, retries, and connection pools.
6. Form hypotheses and test them one at a time.
7. Reproduce in a safe environment when possible.
8. Recommend a mitigation and a verification/rollback plan.

## Evidence log

| Hypothesis | Supporting evidence | Counterevidence | Test | Result |
|---|---|---|---|---|
| [Cause] | [Trace or metric] | [Observation] | [Reproducible test] | [Outcome] |

## Final report

Include impact, timeline, confirmed root cause or remaining hypotheses, supporting traces/metrics, remediation, and follow-up monitoring. Do not present correlation as root cause without a discriminating test.
