---
name: decision-logic
description: Convert wearable sensor requirements and user scenarios into Boolean variables, truth tables, and actionable decision rules. Use for recovery, task initiation, and sensory-load product logic, including data quality, movement confounds, and overlapping triggers.
---

# Decision Logic

Turn the user's product requirements into reviewable decision logic. Preserve the requested hardware, audiences, output language, and scope. Distinguish observed features, inferred states, and suggested actions.

## Define the inputs

For each variable, specify its source, meaning of 1 and 0, baseline context, observation window, and required data quality. Mark unspecified thresholds and windows as calibration requirements; do not invent validated cutoffs.

Use personal baselines at comparable times and activity states where appropriate. Separate short-term changes from multi-day trends. Keep missing or unreliable data unknown rather than assigning 0. Define quality per rule so an unavailable sensor does not disable unrelated rules.

Separate low activity from active movement: a person can satisfy neither condition. Task-start difficulty requires evidence of task intent, not inactivity alone.

## Build the table

Choose an exhaustive Boolean table when requested or when the number of inputs is small. Otherwise provide a compressed decision table and explain that `-` means a don't-care input, not an unknown reading.

Include rule IDs, relevant input values, a tentative interpretation, and an action. State whether multiple rows can match. Specify the fallback for unmatched combinations; do not silently treat them as normal.

For wearable recovery and sensory-load tasks, consult [the wearable reference](references/wearable-decision-table.md). Adapt its illustrative rules to the user's requirements rather than treating them as validated or universal.

## Resolve actions

Evaluate quality before interpreting a rule. Use movement and post-exercise context to defer physiological pressure attribution when appropriate, while preserving independent environmental notifications. Treat temperature as contextual evidence unless a validated rule supports a stronger role.

When rules overlap, combine compatible suggestions into one prompt. Prefer a rest or reduced-demand suggestion over a competing task-start nudge when both are triggered. Store long-term trends for review rather than sending duplicate immediate alerts.

Specify persistence requirements, cooldowns, dismissal behavior, and reassessment after an action. Leave their numerical values configurable until supported by requirements or validation. Do not imply that a sensor proves stress, low energy, or sensory overload; invite user confirmation where it changes the action.

## Check the result

Verify that every proposed feature can be measured or derived from the available hardware and context. Identify additional sources needed for light exposure, ambient temperature, work duration, interaction speed, sleep interpretation, or breathing depth.

Review missing-data, exercise, noise-only, inactivity-without-intent, simultaneous-trigger, and post-intervention scenarios. Check contradictions and uncovered combinations. For an exhaustive table, verify that all 2^n valid Boolean combinations are represented; keep unknown states in a separate quality policy.

Deliver the variable dictionary, table, audience-specific expressions where useful, action priority, hardware gaps, and calibration needs. Label speculative mappings as product-design hypotheses. Do not publish, deploy, or collect data unless the user's task authorizes it.
