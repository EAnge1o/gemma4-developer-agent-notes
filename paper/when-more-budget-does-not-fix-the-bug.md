# When More Budget Does Not Fix the Bug

**Subtitle: Repeated evaluation, budget interventions, and tool-delivery failures in a fixed Gemma 4 software engineering agent**

## Abstract

Increasing an agent's budget is an attractive response to failed software engineering tasks, but a stopped trajectory does not establish that additional resources would produce a correct patch. We audit 102 archived local task executions covering 41 distinct task IDs with a fixed Gemma 4 model. Three repeats of an early agent on ten identical tasks resolve 3, 2, and 2 tasks; three task IDs change verdict. In a later task-matched comparison, increasing the tool-call limit from 28 to 40 changes aggregate resolution from 3/10 to 4/10, but rescues neither of two failures targeted by the intervention. Raising the session limit from eight to twelve minutes on twenty Rich tasks preserves exactly the same six successes. A twelve-task FastAPI case study exposes a different attribution problem: repair-tool execution can report success while performing no repair, and the sole recorded pass has an empty patch. These observations support a practical evaluation discipline: repeat fixed configurations, inspect targeted outcome transitions, and verify that an intervention actually reaches its intended execution context. The results are local diagnostic evidence, with small samples and incomplete environment equivalence; they do not establish a leaderboard improvement or a universal budget policy.

## 1. Introduction

Repository-level software engineering combines code localization, editing, execution, and interpretation of test feedback. A failure can arise from an incorrect implementation, repeated ineffective tool use, exhausted resources, or a test environment that never reaches the relevant assertions. An aggregate resolution fraction collapses these mechanisms into one number.

This matters when developing agents around a fixed model. If a trajectory ends at its call limit, increasing that limit appears reasonable. However, a model can spend the additional calls exploring a different path without validating its patch. Similarly, a helper can be invoked successfully without changing the repository it was intended to repair. Counting these interventions as delivered would distort the interpretation of subsequent scores.

We examine archived development runs from the Gemma 4 Developer Agent competition [1]. The underlying model remains fixed; prompts, budgets, and tools differ between explicitly identified experiment families. Our contribution is an empirical case study of three attribution problems: unstable outcomes under repeated evaluation, additional budget without targeted task rescue, and successful tool execution without successful intervention delivery. Aggregate evidence from the original analysis is summarized in the accompanying data file.

## 2. Related work and attribution

SWE-bench established repository-level issue resolution as a test-based evaluation problem [2]. SWE-agent studies the importance of the interface between a language model and its execution environment [3]. Our study examines a narrower operational question: what evidence distinguishes an actual improvement from a changed trajectory or an intervention that never takes effect?

The later budget experiments use verracodeguacas's publicly released **Budget-Fit Single Agent** [4]. We adopt that agent as an experimental baseline and credit its author for its prompt, tool configuration, and sampling settings. We do not claim the baseline architecture, its budgeting ideas, or its published score as our invention. Our contribution is the analysis of our own archived repetitions, controlled configuration changes, task outcomes, and delivery failures. The early repeat experiment uses a different development agent and is analyzed separately.

## 3. Materials and methods

### 3.1 Execution environment and experiment families

All analyzed runs serve `gemma-4-31b-it-qat-w4a16-ct` locally through vLLM on four NVIDIA L4 GPUs. Surviving logs identify Python 3.12.13, `swegemma` 0.2.11, and Google ADK 1.36.1. These are development notebook environments, not a claim of exact equivalence to the hidden competition scorer.

| Experiment family | Task set | Executions | Intervention or comparison |
| --- | --- | ---: | --- |
| Repeat pilot | 10 tasks: 6 FastAPI, 3 Rich, 1 Requests | 30 | Same early agent, three successive repeats |
| Tool-call budget | Same 10 task IDs | 20 | Budget-Fit with 28 versus 40 calls |
| Session budget | 20 Rich tasks | 40 | Budget-Fit with 8 versus 12 minutes |
| Delivery case study | 12 FastAPI tasks | 12 | Environment-repair variant and outcome audit |

There are 102 executions across 41 unique task IDs. Overlap between families is deliberate; these are not 102 independent issues. Task sets were selected for diagnosis during development, rather than sampled to estimate competition-wide accuracy. We therefore do not pool them into an overall performance estimate.

The repeat pilot logs thinking disabled, a 6,144-token output allowance, a 60-call limit, an 80-turn limit, and a five-minute session limit. Its sampling configuration is separate from the later baseline. We report observed repeated-run variability without attributing it exclusively to sampling or assigning independent seeds that were not recorded.

The later Budget-Fit configuration uses temperature 0.2, top-p 0.95, maximum output 8,192 tokens, a thinking budget of 4,096 with thought summaries enabled, 28 calls, 80 turns, an eight-minute session limit, and a 240-second command timeout. The retained baseline archive has SHA-256 `d2280afcb0ee0fc2b506e506b29bc60f7957b631812a499f681db02603958034`. Experimental overrides are applied after extracting this archive and recorded separately: the archive hash alone does not identify the effective run configuration.

### 3.2 Measurements and interpretation

We retain the local harness's `resolved` flag, tool-call count, elapsed duration, and timeout flag. When available, we also retain exit codes and patch sizes. A local `resolved` flag reports an evaluator outcome; an empty patch means that outcome cannot be attributed to a successful agent edit.

For repeated runs, we calculate the sample standard deviation of run-level resolution fractions and identify task IDs whose verdict changes. For budget comparisons, we align task IDs across arms and inspect targeted failures, additional successes, and lost successes. The arms share task IDs and configuration except for the stated override, but are successive stochastic runs without matched random seeds. These comparisons provide diagnostic evidence and cannot isolate a small average treatment effect.

Task metrics are extracted from saved JSONL outputs or raw stdout. Test logs and structured traces support the delivery case study. Narrative experiment notes supply context but do not override observations. Source-file hashes, configuration records, derived tables, and an analysis script accompany the draft. No new model run was performed for this audit.

## 4. Results

### 4.1 Repeating the same agent changes individual task outcomes

The pilot resolves 3/10, 2/10, and 2/10 tasks. The mean run-level fraction is 0.233 and its sample standard deviation is 0.0577, or 5.77 percentage points, based on only three repeats. One task passes in every repeat, six fail in every repeat, and three change verdict: `fastapi_14077`, `rich_3518`, and `rich_3676`.

The important observation is the changed task identity, not just the one-task difference between totals. A later run can preserve an aggregate score while solving a different subset. Figure 1 displays these transitions. This pilot does not provide a calibrated significance threshold for different agents, task sets, or scoring environments, and its variance estimate is imprecise.

### 4.2 More tool calls do not rescue the targeted failures

The call-budget comparison uses Budget-Fit on the same ten task IDs. Only `max_tool_calls` changes from 28 to 40; the prompt and other settings remain fixed.

| Effective call limit | Local resolved | Mean duration | Maximum duration | Total recorded calls |
| --- | ---: | ---: | ---: | ---: |
| 28 | 3/10 | 164.9 s | 278.4 s | 192 |
| 40 | 4/10 | 161.5 s | 390.5 s | 186 |

An aggregate-only reading would treat the change as a ten-percentage-point improvement. The task-level reading is less persuasive. Neither `fastapi_13207` nor `requests_7315`, the two failures targeted by the intervention, becomes resolved. The sole additional success is `rich_3676`, which already changed verdict in the earlier repeat pilot. No baseline success is lost.

For `fastapi_13207`, the 40-call run records 39 calls and remains unresolved. Its trace ends with further code inspection, edits, and submission, without a targeted test command. `requests_7315` remains unresolved after 26 recorded calls, below the expanded limit. Additional allowance was therefore insufficient to rescue either targeted task in this comparison. The evidence does not establish that increasing budgets is generally ineffective, or that the aggregate difference was necessarily caused by noise.

### 4.3 More session time preserves the same six successes

The session-budget comparison holds the twenty Rich task IDs, sampling settings, call limit, and prompt fixed. Only the configured session limit changes from eight to twelve minutes. The prompt continues to state eight minutes, so the experiment tests the external limit alone.

| Session limit | Local resolved | Mean duration | Maximum duration | Recorded timeout flags |
| --- | ---: | ---: | ---: | ---: |
| 8 minutes | 6/20 | 268.3 s | 783.9 s | 3 |
| 12 minutes | 6/20 | 245.4 s | 528.9 s | 0 |

All twenty task verdicts agree across arms. The three previously timeout-flagged failures, `rich_3105`, `rich_3772`, and `rich_4006`, remain unresolved. The longer allowance neither rescues these failures nor loses any earlier success. The lower observed mean duration is a descriptive feature of these two runs, not evidence that increasing the limit speeds up agents.

Recorded duration can exceed the nominal session setting: one eight-minute observation lasts 783.9 seconds. The measurement is therefore not an exact stopwatch for the configured agent limit. Timeout handling, command execution, or evaluation work may contribute; the surviving metrics alone do not isolate the cause. We retain the values and flags rather than silently clamping durations to the configured allowance.

### 4.4 Tool success can conceal delivery failure

A twelve-task FastAPI run adds a repair skill intended to address a missing dependency. Nine retained traces explicitly contain a `run_skill_script` observation with tool status `success` and stdout `NO-OP: no task repository found`. The tool ran, but repository discovery failed. Those observations do not demonstrate that the intended repair was applied.

The local evaluator records one pass in twelve tasks. That task, `fastapi_14851`, has a zero-character captured patch and reports nine passing tests. The run therefore demonstrates no successful non-empty agent repair among these twelve cases. We do not infer that all tasks were solvable under the available environment.

Re-reading the final test logs yields the following categories:

| Observed outcome | Tasks |
| --- | ---: |
| Collection blocked by missing `inline_snapshot` | 5 |
| Collection blocked by missing requested module `scripts.prepare_release` | 1 |
| Tests execute and report assertion failures | 5 |
| Tests pass with an empty captured patch | 1 |

This audit corrects an older narrative summary that counted six missing-`inline_snapshot` cases. The retained final test logs support five. The distinction matters: missing test infrastructure and a requested implementation module that the agent did not create are different failure mechanisms.

The local environment also differs from the hidden scorer. These observations cannot establish a global task-solvability ceiling, show that the official environment lacks the same dependencies, or measure the benefit of a correctly delivered repair.

## 5. Implications for agent evaluation

The experiments motivate a reporting protocol with three levels of evidence.

First, record **outcomes** at task level and repeat unchanged configurations when feasible. Report the complete set of repeated outcomes rather than presenting the best draw as an estimate of expected performance.

Second, verify **intervention delivery**. Log both configuration and effective runtime overrides, whether a helper was invoked, the repository it actually found, and what it changed. Tool status alone is insufficient: successful execution can still be a no-op.

Third, inspect **mechanistic predictions**. A budget intervention intended to rescue two truncated tasks should report those two transitions explicitly. An environment intervention should separate collection errors from executed test failures. Include empty-patch and reference-patch controls when evaluating whether observed passes are attributable to an edit.

This protocol is a recommendation derived from the case study. We have not conducted a separate experiment showing that adopting it improves agent accuracy. Its immediate value is preventing unsupported attribution and directing subsequent experiments toward observable failure mechanisms. For example, explicitly reserving verification steps is a plausible next intervention after observing additional exploration without testing, but remains unvalidated here.

## 6. Limitations and reproducibility

The study has three repeat runs, one run per arm in each budget comparison, selected task sets, and incomplete environment equivalence. Task-matched outcomes do not eliminate sampling variation, changing service state, or other differences between successive runs. The early agent differs from Budget-Fit; its measured variability must not be transferred numerically to later configurations. Local decision notes are not an independently timestamped preregistration. We make no claim about final competition ranking, official scorer defects, or general superiority of a particular prompt.

The original internal analysis package contained 102 derived execution records, thirty task-matched comparison rows, twelve audited outcome categories, configuration metadata, source-file hashes, and an analysis script. This public notes repository intentionally omits the executable analysis code and raw competition data because the competition rules direct public code sharing to Kaggle. The aggregate summary and figures are included here for discussion. Repeating inference additionally requires the original agent configuration, authorized competition data, model weights, and a compatible execution environment. The early pilot's full effective run snapshot is less complete than those of the later budget experiments.

## 7. Conclusion

In this case study, additional calls or session time did not rescue the failures they were intended to address, and a successful helper invocation did not establish successful intervention delivery. Repeated task outcomes and direct execution evidence provide a firmer basis for interpreting agent changes than isolated aggregate scores. Larger repeated comparisons in equivalent environments are needed to estimate whether the proposed evaluation discipline improves development decisions or downstream agent performance.

## References

[1] Google and Kaggle. [The Gemma 4 Developer Agent Competition](https://www.kaggle.com/competitions/gemma-4-developer-agent) and [Paper Track](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper). 2026.

[2] Carlos E. Jimenez et al. [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770). arXiv:2310.06770, 2023.

[3] John Yang et al. [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793). arXiv:2405.15793, 2024.

[4] verracodeguacas. [Gemma 4 Agent: Budget-Fit Single Agent](https://www.kaggle.com/code/verracodeguacas/gemma-4-agent-budget-fit-single-agent). Public Kaggle notebook, 2026. Upstream agent baseline.
