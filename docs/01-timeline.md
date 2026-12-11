# Timeline: how the work evolved

## September–October 2026: build the first agent and local harness

The first stage focused on a custom competition agent, local validation, and pushing evaluation kernels. The useful outcome was not a strong leaderboard score; it was discovering how many failures sit outside the model:

- environment setup and missing dependencies;
- kernel-push failures;
- task repositories that were not found at runtime;
- local harness behavior that differed from the final scorer;
- test files that had to be stripped or protected.

This phase produced the project's most important evaluation lesson: a tool can execute successfully while the intended intervention never reaches the repository.

## Early November: the first real leaderboard evidence

The historical `v20_exact_58022168` package reached **0.20** on the public leaderboard. Later repeats of the same bytes reached only **0.13**, which made it clear that a single draw could not be treated as an expected score.

That observation changed the project from "find a better prompt" to "estimate a distribution and avoid duplicate tickets."

## 12 November: paper track

The paper-track package, *When More Budget Does Not Fix the Bug*, consolidated 102 local task executions across four experiment families:

- a three-repeat pilot on ten tasks;
- a 28-vs-40 tool-call comparison;
- an 8-vs-12 minute session comparison;
- a twelve-task delivery-failure audit.

The paper's central point was attribution: an aggregate score can hide changed task outcomes, undelivered interventions, and empty-patch passes.

## 14–16 November: public-notebook recheck and paired evaluation

Multiple public notebooks were re-run and compared. The useful part was not the exact public score of each notebook, but the construction of a **same-task paired evaluation set**:

- freeze the task list;
- freeze evaluation rules;
- evaluate candidate packages on identical task IDs;
- compare per-task transitions rather than only totals.

This stage also showed that public writeups often overstate stability. A package reported at a high score can sit below the median when the same author evaluates several configurations locally.

## 17–22 November: late main-competition attack

The late work narrowed to three independent package families and one 50-task paired run:

| Package | Local resolved |
| --- | ---: |
| `v23_bli` | 14/50 |
| `v24_patchsmith` | 11/50 |
| `v24_replica` | 10/50 |

`v23_bli` was later found to be byte-identical to the historical `v18_exact_58568878` package. This was the clearest example of why package hashing matters: two agent histories had converged on the same submission.

## 23 November–2 December: final lottery and ledger

The final phase treated submissions as a portfolio:

- submit one credible package per allowed day;
- record the reference number, score, bytes, and errors;
- distinguish real low draws from backend failures;
- keep two final tickets;
- avoid switching configurations after every low draw.

The competition ended on 2 December 2026. This repository was assembled afterward from the consolidated archive.

## What survived

What survived the competition was not a single winning prompt. It was a repeatable process:

1. hash candidates;
2. freeze tasks and evaluation rules;
3. run paired tests;
4. repeat identical packages;
5. inspect task-level transitions;
6. keep a shared ledger;
7. make the final decision rule before the last few submissions.
