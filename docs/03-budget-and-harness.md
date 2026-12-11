# Budgets, harness behavior, and delivery failures

## Harness model

The competition harness is best understood as a two-stage software-repair pipeline:

1. An agent container explores a repository and produces a patch.
2. A grading container resets protected test files, applies the patch and test patch, and requires the prescribed test command to exit successfully with complete results.

Operational constraints observed during development included:

- local serving of a fixed Gemma 4 model;
- a limited context window and automatic compaction;
- a small fixed tool set;
- per-command, per-turn, per-call, and per-session limits;
- test-file stripping and special handling for untracked files;
- a twelve-hour global evaluation budget shared across many tasks.

These details matter because a prompt-only intervention can be invalidated by the execution layer.

## Experiment 1: more tool calls

The same ten task IDs were evaluated with the same Budget-Fit configuration, changing only the call limit from 28 to 40.

| Call limit | Local resolved | Mean duration | Maximum duration | Recorded calls |
| --- | ---: | ---: | ---: | ---: |
| 28 | 3/10 | 164.9 s | 278.4 s | 192 |
| 40 | 4/10 | 161.5 s | 390.5 s | 186 |

The aggregate improved by one task, but neither of the two targeted failures was rescued. The only additional success was a task that had already changed verdict in an earlier repeat pilot. No baseline success was lost.

The lesson is not that call budgets never matter. It is that a budget increase should be judged against the failures it was intended to address, not only against the total.

## Experiment 2: more session time

Twenty Rich tasks were evaluated at eight versus twelve minutes, holding other settings fixed.

| Session limit | Local resolved | Mean duration | Maximum duration | Timeout flags |
| --- | ---: | ---: | ---: | ---: |
| 8 minutes | 6/20 | 268.3 s | 783.9 s | 3 |
| 12 minutes | 6/20 | 245.4 s | 528.9 s | 0 |

All twenty task verdicts agreed. The longer limit rescued none of the three previously timeout-flagged failures and lost none of the earlier successes. The prompt still described an eight-minute budget, so this experiment isolated the external limit only.

The observed duration could also exceed the nominal session limit. That is a reminder not to treat a configuration value as proof of actual timing behavior.

## Experiment 3: tool success without delivery

A twelve-task FastAPI run added a repair skill for a missing dependency. Nine retained traces contained a tool observation with status `success` and stdout:

```text
NO-OP: no task repository found
```

The tool ran. The repair did not.

The local evaluator recorded one pass in twelve tasks, but that pass had a zero-character captured patch. The final test logs revealed:

| Outcome | Tasks |
| --- | ---: |
| Collection blocked by missing `inline_snapshot` | 5 |
| Collection blocked by a missing requested module | 1 |
| Tests executed with assertion failures | 5 |
| Tests passed with an empty patch | 1 |

This is why reporting only "resolved" is insufficient. The pass was not evidence of a successful edit, and the collection failures were not evidence that the agent's patch logic failed.

## Mechanical traps worth testing explicitly

The following failures recurred in traces and development notes:

- piping a test command into another program can hide the real exit code;
- absolute `/tmp` paths can behave differently after tool-side path handling;
- missing `sys.path` setup can make valid modules unimportable;
- `git stash` can remove the very changes being evaluated;
- a stale or duplicate `agent.yaml` can invalidate a package;
- line-ending changes can create needless diffs;
- long tool arguments can be truncated or lose boundaries;
- an empty patch can still pass tests because of the task's baseline state.

The general rule: validate the full delivery path, not just the model's text or the tool's status.
