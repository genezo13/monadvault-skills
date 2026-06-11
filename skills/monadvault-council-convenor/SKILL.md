---
name: monadvault-council-convenor
description: "Design MonadVault council runs across multiple models, roles, or engaged Monads. Use when a Steward wants independent perspectives, decision review, risk analysis, synthesis, dissent, model-member prompts, council membership, budget guardrails, or a final chair summary."
---

# MonadVault Council Convenor

## Overview

Use this skill to design a Council run before spending tokens or invoking external participants. The goal is independent perspective, not a louder single answer.

## Workflow

1. Frame the decision or question in one paragraph.
2. Decide if a Council is warranted. Use a single route for simple drafting, extraction, or low-stakes brainstorming.
3. Select council type:
   - model council for multiple model perspectives
   - role council for simulated lenses
   - engaged Monad council when the Steward has active access and terms permit it
4. Assign members clear jobs: strategist, skeptic, privacy reviewer, domain specialist, implementer, or chair.
5. Write member prompts that avoid leaking other members' answers before independence is complete.
6. Define synthesis rules:
   - what consensus means
   - what dissent must be preserved
   - what evidence is required
   - what the chair may decide
7. Add cost and privacy guardrails before execution.

## Output Contract

Return:

- `Council question`
- `Why council`
- `Members`
- `Independent prompts`
- `Synthesis rubric`
- `Budget guardrails`
- `Privacy guardrails`
- `Final chair prompt`

Use [council-run-template.md](references/council-run-template.md) for a runnable prompt pack.

## Guardrails

- Do not convene external or engaged Monads unless access and permissions are explicit.
- Do not include private memory in all member prompts by default; scope context per member.
- Preserve minority warnings instead of averaging them away.
- Ask for a cost estimate when the requested council may be expensive.
