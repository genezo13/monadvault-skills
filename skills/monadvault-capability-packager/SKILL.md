---
name: monadvault-capability-packager
description: "Package a Steward workflow as a MonadVault capability or Codex Skill. Define triggers, output, install mode, and minimum permissions, or review a package against private-beta scope rules."
---

# MonadVault Capability Packager

## Overview

Use this skill to turn a repeated Steward workflow into a portable capability package. It helps decide what can live as a Skill and what must remain runtime infrastructure.

## Routing

- Use this skill for reusable capability boundaries, packaging, metadata, and validation design.
- Use `monadvault-found-monad` when the requested artifact is a complete governed Monad rather than a reusable workflow.
- Use `monadvault-privacy-sentinel` to audit the proposed scopes and exposure paths.

## Conversion Decision

Convert to a Skill when the workflow is mostly:

- procedural guidance
- domain knowledge
- prompt structure
- review checklist
- repeatable synthesis
- document or memory shaping
- capability packaging

Keep in MonadVault runtime when the workflow requires:

- accounts, sessions, or auth
- persistent encrypted storage
- billing, ledgers, or provider keys
- publication access control
- moderation state
- database writes
- visitor entitlements
- live hosted invocation

## Packaging Workflow

1. Name the capability with lowercase hyphen-case.
2. Write a trigger-rich description that says exactly when to use it.
3. Define the primary output contract.
4. Choose resources:
   - `references/` for templates, checklists, schemas, and domain notes.
   - `scripts/` only for deterministic utilities.
   - `assets/` only for reusable output files.
5. Map required scopes conservatively:
   - Start with `required_scopes: []`. Tasks operating on pasted text or supplied files need no Vault permission.
   - For each added scope, identify the specific operation and data it needs. Use `memory:read_selected` only for reading Steward-selected Vault entries with explicit permission.
   - The private beta rejects `billing:write`, `vault:export`, `publication:publish`, and `lattice:submit` for both install modes. When a task requires one, flag it as unsupported in the beta.
6. Add review gates for privacy, publication, provider exposure, and monetization.
7. For runtime-targeted packages, check the proposed package with MonadVault's `SkillPackage.validate_for_private_beta()` when the runtime is available. For standalone reviews, apply the documented rules and mark runtime validation as pending. A passing check creates no grant.

## Output Contract

Return:

- `Skill name`
- `Description`
- `Use cases`
- `Non-goals`
- `Required scopes`
- `Install mode`
- `SKILL.md outline`
- `References/assets/scripts needed`
- `Safety review`
- `Test prompts`

Use [capability-spec-template.md](references/capability-spec-template.md) for a package spec.

## Guardrails

- Do not pretend a Skill can replace runtime controls.
- Do not request broad scopes because they might be useful later.
- Keep the first version small enough to trigger reliably.
- Prefer one focused skill over a vague mega-skill.
