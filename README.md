# MonadVault Skills

Privacy-first Agent Skills for governed AI identity, consent-aware memory, knowledge stewardship, safe publishing, symbolic research, model councils, and transparent route planning.

This repository packages the MonadVault launch Capabilities and portable Steward workflows in the Agent Skills (`SKILL.md`) format for any compatible AI agent harness.

No MonadVault account is required to use the portable workflows. The skills produce plans, reviews, structured knowledge, and copyable specifications; they do not impersonate the hosted MonadVault runtime.

## Install

Install with the Skills CLI:

```bash
npx skills add genezo13/monadvault-skills
```

Preview the available skills:

```bash
npx skills add genezo13/monadvault-skills --list
```

Install the full collection globally for all supported agents:

```bash
npx skills add genezo13/monadvault-skills -g --all
```

Install one skill globally:

```bash
npx skills add genezo13/monadvault-skills -g -s monadvault-privacy-sentinel
```

Start a new agent thread after installation so the updated skill metadata is loaded.

### Manual Install

Clone the repository, then copy the desired skill folders from `monadvault-skills/skills/` into your harness's skills directory. Follow your harness's documentation for discovery and activation.

```bash
git clone https://github.com/genezo13/monadvault-skills.git
```

## What's new in v1.1.0

- **Share Capsule Builder** produces independently copyable visitor and Steward artifacts. Visitor copy uses approved material throughout, including example prompts. Source references, excluded items, approval evidence, and blockers go in the private review record.
- **Found Monad** uses the four memory values selectable in the console. Temporary sessions use `no_retention`. Project scope and retention boundaries have their own place in the Spine, with guidance for revising earlier briefs.
- **Capability Packager** starts with an empty scope list. It ties each additional permission to an operation, identifies all four blocked private-beta scopes, and distinguishes runtime validation from a standalone review.
- **Cost Route Planner** compares a monetary cap with the maximum planned cost, including council members, synthesis, retries, and fees. It reports headroom or overage and identifies any missing input that prevents a budget verdict.

## Choose A Skill

| Skill | Natural requests that should find it |
| --- | --- |
| [`monadvault-found-monad`](skills/monadvault-found-monad) | “Create a Monad,” “design a governed AI assistant,” “define its Soul and Spine,” “choose memory behavior.” |
| [`monadvault-vault-memory-curator`](skills/monadvault-vault-memory-curator) | “Remember this,” “what should I retain?”, “redact these notes,” “scope this memory to a project.” |
| [`monadvault-codex-keeper`](skills/monadvault-codex-keeper) | “Organize these notes,” “make a codex entry,” “turn this into a protocol,” “connect these writings.” |
| [`monadvault-privacy-sentinel`](skills/monadvault-privacy-sentinel) | “Is this safe to share?”, “audit this for privacy,” “what must be redacted?”, “review these permissions.” |
| [`monadvault-ritual-researcher`](skills/monadvault-ritual-researcher) | “Compare these symbols,” “map this practice,” “organize these field notes,” “separate observation from interpretation.” |
| [`monadvault-share-capsule-builder`](skills/monadvault-share-capsule-builder) | “Publish this Monad,” “write a directory listing,” “define visitor terms,” “prepare a public Share Capsule.” |
| [`monadvault-council-convenor`](skills/monadvault-council-convenor) | “Convene a council,” “get independent perspectives,” “add a skeptic,” “synthesize this debate without losing dissent.” |
| [`monadvault-cost-route-planner`](skills/monadvault-cost-route-planner) | “Which model route should I use?”, “set a spend limit,” “use the cheapest responsible option,” “is council mode worth it?” |
| [`monadvault-capability-packager`](skills/monadvault-capability-packager) | “Create a Skill,” “package this workflow,” “improve discoverability,” “decide whether this needs runtime infrastructure.” |

## Use

Use your harness's skill invocation syntax. In harnesses that support `$skill-name`, you can use prompts like these:

```text
Use $monadvault-found-monad to turn this purpose into a complete governed Monad specification.
```

```text
Use $monadvault-vault-memory-curator to decide what in these notes should be retained, redacted, scoped, or excluded.
```

```text
Use $monadvault-privacy-sentinel to audit this material before it is stored, sent, shared, or published.
```

```text
Use $monadvault-council-convenor to design independent council prompts, dissent rules, and a chair synthesis.
```

You can also ask naturally. Each skill description includes concrete phrases and adjacent tasks so the agent can select it implicitly.

## Recommended Steward Flow

1. Found the private Monad with `monadvault-found-monad`.
2. Shape source material with `monadvault-codex-keeper` or `monadvault-ritual-researcher`.
3. Decide what may persist with `monadvault-vault-memory-curator`.
4. Audit sensitive context with `monadvault-privacy-sentinel`.
5. Choose an execution route with `monadvault-cost-route-planner`.
6. Convene multiple perspectives with `monadvault-council-convenor` only when warranted.
7. Prepare a public surface with `monadvault-share-capsule-builder`.
8. Package repeated workflows with `monadvault-capability-packager`.

## Runtime Boundary

These skills can provide procedural knowledge, structured outputs, review checklists, prompts, and reusable templates. They intentionally cannot perform MonadVault runtime operations such as:

- authenticating Stewards or managing sessions
- writing encrypted Vault Memory
- issuing provider keys or calling hosted model routes
- charging credits or changing billing ledgers
- granting visitor access or publication entitlements
- changing moderation state or publishing directly

When a workflow requires those controls, the skill should produce a reviewed specification for the MonadVault runtime rather than claim the action occurred.

## Update

Update installed global skills to their latest versions:

```bash
npx skills update -g
```

For a manual installation, pull the repository and copy the updated skill folders again.

## Repository Structure

```text
skills/
└── monadvault-skill-name/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
```

Each `SKILL.md` contains trigger metadata, routing guidance, a focused workflow, an output contract, and guardrails. Detailed templates stay in `references/` so they are loaded only when needed.

## Validation

Every skill is validated with the current Codex `quick_validate.py` validator. Repository discovery is also checked with:

```bash
npx skills add . --list
```

When changing a skill, keep the frontmatter description specific enough to answer both questions: what does this skill do, and what would a user naturally ask when they need it?

## License

Licensed under Creative Commons Attribution 4.0 International (`CC-BY-4.0`). See `LICENSE`. You may share and adapt these skills, including commercially, as long as you credit Alberto Farinez and MonadVault and indicate if changes were made.
