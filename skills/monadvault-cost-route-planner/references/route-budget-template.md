# Route Budget Template

## Task

## Recommended Route

Thrifty, balanced, frontier, or council.

## Rationale

## Estimated Token Posture

- Input scope:
- Expected output:
- Context to exclude:
- Summarization step needed:

## Budget Guardrails

- Spend cap and currency:
- Price source, units, date, and fee terms:

| Call or stage | Max input tokens | Max output tokens | Input/output rates per million | Provider/platform fee rates | Max billable attempts including first | Maximum stage cost |
| --- | ---: | ---: | --- | --- | ---: | ---: |

Include synthesis input from all member outputs. For each call, compute the token cost as (input tokens x input rate + output tokens x output rate) / 1,000,000. Apply the provider fee to token cost, then the platform fee to their subtotal. For MonadVault USD estimates, round each component half-up to six decimals as the runtime does. Multiply each per-call total by the maximum billable attempts. Add stages on the most expensive permitted execution path, including fallback calls where applicable.

- Maximum planned total:
- Headroom (cap minus total) or overage:
- Verdict (fits, over cap, or undetermined) and any missing inputs:

- Max output tokens:
- Max attempts:
- Stop condition:
- Human confirmation threshold:

## Escalation Trigger

Escalate to frontier or council only when:

## Privacy Exclusions

Do not route:

## Price Data Needed

Exact provider prices required:

Source for current prices:

Price snapshot timestamp:

Unknown or stale price behavior: block, warn, or require confirmation

## Post-Run Review

- Actual route:
- Actual tokens or usage:
- Estimate variance:
- Retry or escalation reason:
