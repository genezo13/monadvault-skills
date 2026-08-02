# Privacy Review Checklist

## Surface

- Private memory
- Monad configuration
- Capability scope
- Share Capsule
- Directory listing
- Export
- Provider-bound prompt

## Data Classes

Flag any:

- secrets or credentials
- payment data
- legal identifiers
- private contact details
- third-party private data
- medical, legal, financial, or employment details
- sacred, cultural, or initiatory material
- raw location or device data
- private Vault Memory

## Exposure Path

Where can this material go?

- Vault storage
- selected Monad
- external provider
- public Share Capsule
- visitor interaction
- export package
- admin/moderation queue

## Processing Reality

- Is persistent storage encrypted?
- Will selected context still be visible to an inference provider?
- Is the provider and purpose disclosed to the Steward?
- Is the minimum necessary context being sent?
- Is retention by the provider understood?

## Findings

| Severity | Meaning |
| --- | --- |
| Blocker | Do not store, send, or publish until fixed. |
| High | Serious risk requiring explicit confirmation and mitigation. |
| Medium | Fix or disclose before use. |
| Low | Clarity or hygiene improvement. |

## Required Output

- Decision:
- Blockers:
- Required changes:
- Safer rewrite:
- Consent questions:
- Residual risk:
- Re-review trigger:
