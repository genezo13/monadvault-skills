# MonadVault Skills

Portable Codex Skills for MonadVault Stewards.

This repository converts the MonadVault launch Capabilities and the operator workflows that make sense outside the hosted runtime into installable Skills. These Skills help Stewards design Monads, curate Vault Memory, organize codex material, review privacy risk, synthesize ritual research, prepare Share Capsules, convene councils, plan model routes, and package new capabilities.

They do not replace the MonadVault app. Runtime features such as accounts, sessions, encrypted storage, billing ledgers, provider keys, hosted invocation, moderation state, publication access, and visitor entitlements still belong in MonadVault itself.

## Included Skills

| Skill | Use it for |
| --- | --- |
| `monadvault-found-monad` | Found or tune a Monad identity, purpose, boundaries, memory mode, route posture, and first prompts. |
| `monadvault-vault-memory-curator` | Turn notes, documents, excerpts, and observations into governed Vault Memory candidates. |
| `monadvault-codex-keeper` | Organize scrolls, protocols, symbolic writing, and project lore into living codex structure. |
| `monadvault-privacy-sentinel` | Review memory, prompts, publications, capability scopes, and exports for privacy leakage and consent risk. |
| `monadvault-ritual-researcher` | Synthesize symbols, field notes, documents, and practices into grounded research maps. |
| `monadvault-share-capsule-builder` | Prepare public, unlisted, or paid Share Capsules without leaking private Vault Memory. |
| `monadvault-council-convenor` | Design multi-model, role-based, or engaged-Monad council runs with independent prompts and synthesis rules. |
| `monadvault-cost-route-planner` | Choose route posture, token budget, cost guardrails, and escalation paths before invocation. |
| `monadvault-capability-packager` | Convert repeated Steward workflows into focused Skills or MonadVault capability specs. |

## Install

Clone this repository:

```bash
git clone https://github.com/genezo13/monadvault-skills.git
cd monadvault-skills
```

Copy all skills into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/* ~/.codex/skills/
```

Or install only one skill:

```bash
mkdir -p ~/.codex/skills
cp -R skills/monadvault-privacy-sentinel ~/.codex/skills/
```

Start a new Codex thread after copying so the skills are discoverable from their metadata.

## Use

Invoke a skill explicitly with `$skill-name`, or ask naturally when the installed skill description matches the task.

Examples:

```text
Use $monadvault-found-monad to design a Monad for private codex research.
```

```text
Use $monadvault-vault-memory-curator to convert these notes into memory candidates and flag what should not be retained.
```

```text
Use $monadvault-privacy-sentinel to review this Share Capsule before I publish it.
```

```text
Use $monadvault-council-convenor to design a council run for this product decision with a skeptic, builder, privacy reviewer, and chair.
```

```text
Use $monadvault-capability-packager to turn this repeated workflow into a new Skill spec.
```

## Recommended Steward Flow

1. Use `monadvault-found-monad` to design the Monad.
2. Use `monadvault-vault-memory-curator` to prepare memory candidates.
3. Use `monadvault-codex-keeper` or `monadvault-ritual-researcher` for specialized knowledge work.
4. Use `monadvault-privacy-sentinel` before storing, exporting, routing, or publishing sensitive material.
5. Use `monadvault-share-capsule-builder` when preparing a public or unlisted Monad.
6. Use `monadvault-cost-route-planner` before expensive frontier or council work.
7. Use `monadvault-capability-packager` when a repeated workflow deserves its own Skill.

## Validation

Each skill follows the Codex Skill structure:

```text
skill-name/
├── SKILL.md
├── agents/openai.yaml
└── references/
```

Validate a skill with the Codex skill creator validator:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/monadvault-privacy-sentinel
```

If your system skill path differs, use the `quick_validate.py` path from your Codex installation.

## Scope

These Skills are useful outside MonadVault because they are procedural, advisory, and document-oriented. They intentionally do not attempt to perform runtime actions such as writing to a Vault, charging credits, publishing a Monad, granting access, or calling provider APIs.

