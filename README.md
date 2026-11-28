# Decision Logic

A reusable AI skill for turning wearable-product concepts into explicit sensor decision rules and readable truth tables. It connects measured changes, user context, and possible support actions while keeping uncertainty visible.

The included example supports three audiences:

- Urban workers experiencing high demands and insufficient recovery.
- Learners experiencing low activity or difficulty starting intended tasks.
- People who experience sensory sensitivity or overload.

It covers PPG, electrodermal activity (EDA), skin temperature, IMU movement data, and sound features. These are product-design hypotheses, not validated diagnostic algorithms or medical advice. Numerical thresholds and time windows must be established and evaluated for the intended device and population.

## Contents

- [Skill instructions](decision-logic/SKILL.md): a reusable workflow for defining variables, building rules, resolving overlapping triggers, and checking coverage.
- [Wearable reference](decision-logic/references/wearable-decision-table.md): sensor definitions, a compressed decision table, audience-specific logic, hardware limitations, and validation scenarios.

## Use the skill

Copy the `decision-logic` folder into your agent's skills directory. For a standard local Codex setup, this is `~/.codex/skills/decision-logic/`.

Example request:

> Use $decision-logic to create an English decision table for a wearable with PPG, EDA, skin temperature, IMU, and sound sensing. Map combinations to recovery, task-start support, and sensory-load suggestions. Include missing-data behavior, exercise handling, overlapping rules, and hardware gaps.

The output should include a variable dictionary, a truth or decision table, trigger expressions, action priorities, and unresolved calibration requirements. Request an exhaustive Boolean truth table explicitly if you need every combination; the reference uses compressed rules with don't-care values.

## Design principles

- Compare signals against personal baselines and comparable contexts.
- Keep missing or unreliable data distinct from a negative result.
- Separate detected changes from inferred experiences and user-confirmed needs.
- Use movement context to avoid automatically attributing exercise-related changes to pressure or overload.
- Keep environmental notifications independent from physiological attribution.
- Process sound features without retaining raw audio.
- Let users dismiss, pause, or adjust reminders.

All documentation in this repository is in English.
