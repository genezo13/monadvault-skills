---
name: monadvault-share-capsule-builder
description: "Draft a MonadVault Share Capsule, directory listing, or visitor terms. Produce visitor-facing copy and a separate Steward-only record for approvals and publication blockers."
---

# MonadVault Share Capsule Builder

## Overview

Use this skill to prepare the public version of a Monad. A Share Capsule is not the private Monad; it is a curated public package of description, instructions, terms, and explicitly declassified material.

## Routing

- Use this skill to draft the public artifact and visitor-facing terms.
- Use `monadvault-privacy-sentinel` for the final leakage, consent, and provider-exposure audit.
- Use `monadvault-found-monad` when the private Monad's identity or boundaries are not yet defined.

## Workflow

1. Confirm publication intent: private preview, unlisted, public directory, paid access, or collaborator review.
2. Separate private material from public material.
3. Draft or refine public components:
   - public Monad name and summary
   - public instructions
   - intended audience
   - allowed and disallowed use
   - installed capabilities visible to visitors
   - memory policy
   - sample prompts
   - access and pricing language
4. Check every visitor-facing field, including sample prompts, against the approved public material. Omit any item with unclear approval and record the question privately.
5. Remove claims that imply professional authority, guaranteed outcomes, hidden memory access, or private training.
6. Deliver two independently copyable artifacts. In chat, put each in its own labeled block. When writing files, use separate destinations.

## Output Contract

**Visitor-facing capsule.** Use the [public draft template](references/share-capsule-template.md). Describe only approved visitor access and observable memory behavior. Keep private source titles, locators, exclusions, approvals, and unresolved blockers out of every public field.

**Steward-only review record.** Use the [private review template](references/steward-review.md). Track the intended publication mode, decisions and unresolved blockers here. Distinguish a draft awaiting approval from one ready to publish.

## Guardrails

- Never include private Vault Memory unless the Steward explicitly says it is selected and declassified.
- Do not write as if visitors own or can edit the Monad.
- Do not promise clinical, legal, financial, spiritual, or guaranteed outcomes.
- Paid access language should distinguish provider cost, platform fee, and Steward margin when those details are known.
