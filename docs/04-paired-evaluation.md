# Paired evaluation and agent design

## Why paired tests

Public leaderboard scores are noisy, task sets can differ, and local environments are not identical to the hidden scorer. The least ambiguous comparison we could make was a **same-task paired run**:

- identical task IDs;
- identical evaluation rules;
- identical model and serving environment;
- one candidate package per arm;
- per-task outcome comparison.

This does not eliminate stochastic variation, but it makes the comparison interpretable.

## The final three-package comparison

| Package | Local resolved | Public draw | Interpretation |
| --- | ---: | ---: | --- |
| `v23_bli` | 14/50 | 0.18 | Best paired result; identical to `v18_exact` |
| `v24_patchsmith` | 11/50 | 0.17 | Independent second candidate |
| `v24_replica` | 10/50 | 0.12 | Reproduction control |

`v24_replica` solved a strict subset of the other two packages in this panel, which made it easy to reject as a final candidate. `v24_patchsmith` solved some tasks not solved by the leader, so it remained a plausible complementary ticket.

The paired local ranking did not perfectly predict leaderboard draws, but it was much more stable than a single public score.

## The baseline

The later budget experiments used `verracodeguacas`'s publicly released **Budget-Fit Single Agent** as the baseline. Its useful properties were:

- a single agent rather than a fragile multi-agent stack;
- conservative per-task time and call budgets;
- a relatively short system prompt;
- a strong fixed model;
- explicit tool-use constraints.

The lesson was not that this particular prompt is universally optimal. It was that **a simple, bounded agent is easier to evaluate and less likely to fail in the orchestration layer**.

## Prompt design observations

- Prompt-only statements about time and call budgets were often ignored. Code-level configuration was more reliable.
- Adding more instructions did not consistently improve results; several later additions were below the original configuration in local comparisons.
- Long prompts increased the risk of conflicting rules and lost tool-argument boundaries.
- A prompt that tells the agent to "verify" is not equivalent to reserving enough budget for a verification step.
- Spec-change tasks are a trap: making visible tests green can reject a correct implementation when the old tests assert buggy behavior.

## Public forks are not independent evidence

Popular public packages are attractive starting points, but:

- several public configurations are near-duplicates;
- public scores are noisy;
- a high score can come from one lucky draw;
- copying a package with minor prompt edits does not create an independent mechanism;
- local behavior can change when the package is run under a different environment.

The practical rule is to fork only when there is a specific testable hypothesis. Otherwise, spend the same resources on repeated evaluation of a smaller set.

## Evaluation checklist

- Freeze the task list before comparing arms.
- Record package hashes.
- Store per-task outcomes, not just totals.
- Include a baseline arm in every comparison.
- Run a smoke test before a full panel.
- Log missing dependencies and collection failures separately from assertion failures.
- Flag empty-patch passes.
- Treat local/lb disagreement as a reason to inspect mechanisms, not to average incompatible numbers.
