# Wearable Decision-Logic Reference

This example translates a product concept into candidate support rules. It is not a diagnostic model, a validated classifier, or a complete Boolean truth table. Thresholds, time windows, baselines, and effectiveness require evaluation before deployment.

## Audiences

1. Urban workers with sustained demands or insufficient recovery: consider short-term physiological changes and multi-day recovery trends separately.
2. Learners with low activity or task-start difficulty: combine movement patterns with explicit task intent and recovery context.
3. People with sensory sensitivity: compare environmental exposure and physiological changes with individual tolerance and user feedback.

## Hardware features

| Source | Candidate features | Candidate support |
|---|---|---|
| PPG | Heart rate relative to baseline, HRV change, recovery time, daily patterns | Breathing guidance, a short break, lower task demands, recovery trend review |
| EDA | Level, peak count and amplitude, recovery after a stimulus | Gentle vibration, a short reduction in demands, an option to leave a stimulus |
| Skin temperature | Baseline deviation and daily curve | Contextual review of comfort and bedtime recovery; ambient comparison only with an ambient source |
| IMU | Activity, sitting/standing transitions, sedentary duration, movement speed, tremor-related features, motion artifacts | Stretching or walking suggestions and movement-aware physiological interpretation |
| Sound | Sound level, spectral energy, sudden events, exposure duration | Quiet mode, hearing-protection options, or leaving a noisy setting; do not retain raw audio |

## Variables

All numerical thresholds and durations below are unspecified calibration parameters. A value of 0 means a valid observation did not meet the rule, not that the person is necessarily well.

| Variable | Meaning of 1 | Meaning of 0 |
|---|---|---|
| P | PPG features meet a configured elevated-heart-rate, reduced-HRV, or slow-recovery rule | Valid PPG features do not meet it |
| E | EDA level, peaks, or recovery time meet a configured change rule | Valid EDA features do not meet it |
| T | Skin temperature deviates from the personal baseline or daily pattern | No qualifying deviation |
| I | Low activity, sedentary duration, or delayed movement initiation meets a configured rule | No qualifying low-activity pattern |
| M | Active movement or a configured post-exercise observation period | Neither applies |
| N | Sound level, sudden events, or exposure duration meets a configured rule | No qualifying sound exposure |
| R | Multi-day recovery-related features meet a configured deviation rule | Valid longitudinal data do not meet it |
| C | The user has set or confirmed an intention to start a task now | No current task intention is confirmed |
| Q | The inputs needed for the current rule are available and reliable | One or more required inputs are missing or unreliable |

Define which PPG and EDA features participate and how they combine before implementation. Do not assume every feature must change. R needs a separate longitudinal definition and cannot be inferred from one acute event. I and M use explicit windows; resolve any overlapping historical inactivity and current movement using current movement context.

## Compressed decision table

`-` means the input does not affect this rule. It does not mean missing. Q is evaluated separately for each rule. Multiple rules may match.

| ID | Q | M | P | E | T | I | N | R | C | Candidate interpretation | Response |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | - | - | - | - | - | - | - | - | Insufficient data for this rule | Defer this inference; check fit or await valid data |
| 2 | 1 | 1 | - | - | - | - | - | - | - | Movement or post-exercise context | Defer pressure attribution; observe recovery |
| 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | - | No listed trigger | No prompt |
| 4 | 1 | 0 | 1 | 0 | - | - | 0 | - | - | PPG-only change | Observe persistence; ask about experience if useful |
| 5 | 1 | 0 | 0 | 1 | - | - | 0 | - | - | EDA-only change | Observe; do not label pressure automatically |
| 6 | 1 | 0 | 1 | 1 | - | - | 0 | - | - | Concurrent physiological changes | Offer a break, breathing guidance, or reduced demands |
| 7 | 1 | - | - | - | - | - | 1 | - | - | Environmental sound trigger | Offer an optional environmental notice, including during exercise |
| 8 | 1 | 0 | 1 | 0 | - | - | 1 | - | - | Sound exposure with PPG change | Ask about discomfort; offer a quieter setting |
| 9 | 1 | 0 | 0 | 1 | - | - | 1 | - | - | Sound exposure with EDA change | Offer quiet mode, earplugs, or leaving the stimulus |
| 10 | 1 | 0 | 1 | 1 | - | - | 1 | - | - | Sound exposure with multiple physiological changes | Prioritize a short reduction in stimulation; reassess afterward |
| 11 | 1 | 0 | 0 | 0 | - | 1 | 0 | - | 0 | Low activity without confirmed task intent | Offer movement only if the sedentary rule warrants it |
| 12 | 1 | 0 | 0 | 0 | - | 1 | 0 | - | 1 | Intended task has not started | Offer one small first step |
| 13 | 1 | 0 | 1 | 1 | - | 1 | - | - | 1 | Delayed start with concurrent physiological changes | Prefer rest or reduced task demands over repeated start nudges |
| 14 | 1 | - | - | - | - | - | - | 1 | - | Multi-day recovery trend | Display a trend review; suggest reviewing workload and rest |
| 15 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | - | Temperature-only deviation | Record context and ask about comfort; do not infer pressure alone |

For valid combinations not covered by a specific interpretation, retain observations and avoid assigning a state. A temperature change accompanying inactivity, for example, does not establish a new condition. This fallback makes the compressed policy defined without claiming exhaustive classification.

## Audience-level expressions

Here `AND`, `OR`, and `NOT` have their ordinary Boolean meanings. Q refers to the required inputs for the expression.

- Acute physiological-load candidate: `Q AND NOT M AND P AND E`.
- Multi-day recovery review: `Q AND R`.
- Task-start support eligibility: `Q AND NOT M AND I AND C`. This is eligibility, not an unconditional nudge; concurrent load or environmental triggers can change the action.
- Sound-associated overload candidate: `Q AND NOT M AND N AND (P OR E)`.
- Independent sound notification: `Q AND N`, regardless of M.

These expressions describe candidate support opportunities, not membership in one of the three audiences. The same person may match several.

## Action arbitration and timing

1. Reject only inferences whose required data fail quality checks.
2. Apply movement context to physiological attribution. Keep valid sound notifications and historical trend review available.
3. Consolidate environmental and physiological triggers into one low-demand prompt. When both task-start support and load reduction apply, prefer load reduction.
4. Keep long-term trend review separate from immediate prompting.
5. Require configurable persistence, cooldown, dismissal, and quiet-mode behavior. A dismissed prompt must not immediately retrigger from the same unchanged event.
6. Reassess after an intervention using a defined observation window; record whether the user found it useful without claiming causality from a subsequent signal change.

## Hardware and inference gaps

| Desired feature | Additional requirement |
|---|---|
| Sudden light changes | A light sensor or another explicit light-data source |
| Skin-to-environment temperature difference | An ambient temperature source |
| Working hours or work/activity imbalance | Work logs, application context, or user input |
| Slower interaction responses | Timestamped interaction events and a comparable task baseline |
| Inactivity after waking | A supported wake-time estimate or user confirmation |
| Fragmented sleep or sleep regularity | Validated sleep estimation or user records; low movement alone is insufficient |
| Shallow breathing | A suitable validated measurement or derivation; do not assume it follows from PPG |
| Repeatedly leaving a stimulus | Environmental context or user confirmation in addition to movement |

## Review scenarios

- Poor PPG quality with reliable high noise: defer PPG inference but retain the sound rule.
- Exercise with elevated PPG and EDA features: do not automatically attribute the change to pressure.
- High noise during exercise: retain the independent environmental option.
- Low activity without task intent: do not label task-start difficulty.
- Task intent, inactivity, and PPG/EDA changes: consolidate into a rest or reduced-demand option.
- Acute load plus a multi-day trend: use one immediate prompt and a separate historical review.
- Temperature deviation alone: record context without declaring pressure or overload.
- Unmatched valid combination: observe without inventing a classification.
- Unchanged signals after dismissal: respect the cooldown and user preference.
