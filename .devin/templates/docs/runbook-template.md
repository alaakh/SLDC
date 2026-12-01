# Runbook: <FEAT-ID> <feature title>

## What it does
<1-3 lines; endpoints / jobs / events>

## Configuration
| Property | Default | Description |
|---|---|---|
| `<feature>.enabled` | `false` | Feature flag (dark launch) |

## Observability
- Metrics: `<metric.name>` (timer), `<metric.errors>` (counter)
- Logs: key events (`event=order.created orderId=...`), correlation id `traceId`
- Alerts: <condition -> severity -> who>

## Failure modes
| Symptom | Likely cause | Action |
|---|---|---|

## Rollback
1. Disable `<feature>.enabled`.
2. If needed revert the PR (`git revert`), redeploy.
3. Database: <expand-only - nothing to do | rollback script / procedure>.

## Data
Tables owned: <...>; PII fields and masking: <...>; retention: <...>.
