---
name: monadvault-cost-route-planner
description: "Choose a MonadVault model route, estimate token and monetary budgets, or check whether a council fits a spend cap including synthesis, retries, and fees."
---

# MonadVault Cost Route Planner

## Overview

Use this skill to help a Steward pick the smallest route that can responsibly do the job. It creates cost-aware execution plans, not live billing records.

## Routing

- Use this skill for route selection, budget, token posture, retries, and escalation criteria.
- Use `monadvault-council-convenor` after council mode is selected and member prompts or synthesis rules are needed.
- Use `monadvault-privacy-sentinel` when route selection changes who can see sensitive context.

## Workflow

1. Classify the task:
   - extraction or formatting
   - drafting
   - sensitive review
   - difficult synthesis
   - high-stakes decision
   - council-worthy decision
2. Estimate complexity: input size, output size, ambiguity, risk, and need for verification.
3. Choose route posture:
   - `thrifty`: simple, low-risk, repeatable, or bulk preprocessing.
   - `balanced`: default for most Steward work.
   - `frontier`: complex reasoning, delicate synthesis, or high ambiguity.
   - `council`: consequential decision needing independent perspectives.
4. Set guardrails:
   - max input/context scope
   - max output tokens
   - stop condition
   - retry policy
   - privacy exclusions
   - when to ask for human confirmation
5. For a monetary cap, calculate the maximum planned spend using the [budget worksheet](references/route-budget-template.md). Include every member, synthesis, allowed retries and escalation, with applicable provider and platform fees. Report the cap, maximum, headroom or overage, and a verdict of `fits`, `over cap`, or `undetermined`. For missing rates, fee terms or token bounds, name the missing inputs. Treat a user-supplied rate card as a stated assumption. A planning estimate does not enforce a billing limit.

## Output Contract

Return:

- `Recommended route`
- `Why this route`
- `Estimated token posture`
- `Budget guardrails`
- `Escalation trigger`
- `Privacy exclusions`
- `User confirmation needed`

Use [route-budget-template.md](references/route-budget-template.md) when the user needs a reusable run plan.

## Guardrails

- Do not invent current provider prices.
- Do not recommend council mode for routine tasks.
- Do not route private or regulated context to a provider without explicit disclosure and consent.
- Prefer staged work: summarize locally, narrow context, then spend on the valuable step.
