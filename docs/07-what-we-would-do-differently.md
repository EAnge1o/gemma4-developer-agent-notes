# What we would do differently

## 1. Build the evidence ledger on day one

A single ledger should contain:

- package hash;
- configuration identifier;
- environment and harness version;
- submission reference;
- score or backend error;
- local task outcomes;
- links to logs and source notes.

Running several agents without a shared ledger creates duplicate work and contradictory conclusions.

## 2. Freeze a 40–50 task paired panel early

The panel should:

- cover more than one repository family;
- include tasks with known environment issues;
- include a stable baseline arm;
- be run twice before trusting a small effect;
- record per-task verdicts.

A paired panel is not a leaderboard predictor. It is a mechanism filter.

## 3. Pre-commit the decision rule

Before spending submissions, write down:

- which package is the primary ticket;
- what qualifies as a real low draw;
- how backend errors are excluded;
- how many final submissions exist;
- which independent hash is the fallback;
- when exploration stops.

Without this, each low draw triggers a new prompt variant.

## 4. Separate exploration from allocation

Use a small budget for:

- new mechanisms;
- public-notebook rechecks;
- adapter probes;
- environment fixes.

Reserve the last part of the competition for:

- repeated draws;
- stable finalists;
- ledger cleanup;
- package hashing and validation.

## 5. Smoke-test every environment path

The minimum preflight should be:

1. start the intended runtime;
2. run one easy task;
3. run one known-failing task;
4. verify patch extraction;
5. verify test execution and exit code;
6. verify logs and output packaging.

Several full runs were wasted by issues that a two-task smoke test would have exposed.

## 6. Prefer fewer, better-understood components

The best results came from bounded single-agent configurations. Multi-agent and nested-tool designs increased failure surface without showing a consistent gain.

## 7. Treat public leaderboard deltas as intervals, not points

Do not say "0.17 to 0.18 is an improvement" unless the task-level change supports it. Say "this is within the observed noise band" and collect more evidence.

## 8. Verify delivery before blaming the model

For every claimed improvement, ask:

- did the tool find the right repository?
- did it modify the intended file?
- did the patch survive extraction?
- did the tests execute the intended assertions?
- was the pass associated with a non-empty patch?

## 9. Archive evidence during the competition

After the deadline, raw workspaces are expensive to consolidate. A weekly archive with hashes, summaries, and removed caches would have made the post-competition review much faster.

## 10. Write the retrospective while the evidence is fresh

The most reusable output is not the final score table. It is a short explanation of:

- what was believed;
- what was tested;
- what failed;
- what changed.
