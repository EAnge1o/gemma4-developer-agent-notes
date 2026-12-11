# Gemma 4 Developer Agent — Field Notes

Post-competition field notes from the Kaggle **Google - The Gemma 4 Developer Agent Competition**. This repository records what we learned while building and evaluating coding agents across several separate agent-assisted workstreams.

> **Unofficial.** This is not a Google, Kaggle, or competition-organizer publication. It contains no competition source code, raw task data, leaderboard dumps, credentials, or submission ZIPs. See [NOTICE.md](NOTICE.md).

## Why this repository exists

The competition looked like a prompt-tuning problem but behaved more like an evaluation problem. Small score differences were often indistinguishable from run-to-run noise, public packages converged on the same bytes under different names, and several apparently reasonable interventions never reached the code they were meant to repair.

These notes preserve the useful part of that experience:

- what we measured;
- what changed when we repeated the same configuration;
- which interventions did not rescue the failures they targeted;
- how we separated package identity from package presentation;
- what we would change in the next agent competition.

## Ten practical lessons

1. **Treat each submission as a stochastic draw until proven otherwise.** The same package produced materially different public scores. Repeat fixed packages before interpreting small deltas.
2. **Hash every candidate package.** Two differently named agents were byte-identical. Without SHA-256, we would have counted one package twice.
3. **Do not infer improvement from one draw.** A one- or two-task move is inside the noise band observed in public discussions and our own repeats.
4. **Evaluate on the same task IDs.** Paired task-level outcomes were more informative than unrelated aggregate scores.
5. **Verify that an intervention was delivered.** A repair tool can return `success` while reporting `NO-OP: no task repository found`.
6. **More budget is not automatically better.** Raising the tool-call limit changed 3/10 to 4/10 locally but rescued neither targeted failure. Raising the time limit preserved exactly the same six successes on twenty tasks.
7. **Count empty-patch passes as evaluation artifacts, not agent wins.** One local pass had a zero-character captured patch.
8. **Prefer code-level budget enforcement to prompt-only instructions.** Prompt-level budget rules were frequently ignored by smaller agents.
9. **Probe LoRA before investing in it.** Adapter overhead, broken tool-call behavior, and no measurable live gain made the route unattractive in this setup.
10. **Stop the variant zoo.** Once a small set of credible packages exists, repeated evaluation and disciplined selection beat endless prompt rewrites.

## Result snapshot

These are historical public-leaderboard draws and local paired-evaluation results. They are not stable expected scores.

| Candidate | SHA-256 prefix | Best public draw | 50-task local paired run | Note |
| --- | --- | ---: | ---: | --- |
| `v20_exact_58022168` | `9DB5BC4D648621E8` | 0.20 | not evaluated in the final paired set | Best historical single draw; a later repeat scored 0.13 |
| `v18_exact_58568878` / `v23_bli` | `AC676AA609FE2C93` | 0.18 | 14/50 | Byte-identical packages with two names |
| `v24_patchsmith` | `DA0D6A28842E538C` | 0.17 | 11/50 | Independent late candidate |
| `v21_variant` | `44666108CB64CB34` | 0.17 | not in the final three-package comparison | Modern prompt control |
| `v24_replica` | `F616BF9A243774CF` | 0.12 | 10/50 | Reproduction of a public 0.24 package |
| `v01_0p22_recipe` | `E5247EDE02A730EF` | not the historical 0.20 package | not selected | Rejected after hash comparison |

## Repository map

- [Timeline](docs/01-timeline.md)
- [Evaluation noise and submission variance](docs/02-evaluation-noise.md)
- [Budgets, harness behavior, and delivery failures](docs/03-budget-and-harness.md)
- [Paired evaluation and agent design](docs/04-paired-evaluation.md)
- [LoRA, adapters, and quantization](docs/05-lora-and-quantization.md)
- [Submission package deduplication](docs/06-submission-deduplication.md)
- [A better process next time](docs/07-what-we-would-do-differently.md)
- [References and public sources](docs/08-references.md)
- [Winners' postmortems, external-source audit and official results, 2026-12-12 (Chinese)](docs/09-winners-postmortems.zh-CN.md)
- [Paper-style writeup: *When More Budget Does Not Fix the Bug*](paper/when-more-budget-does-not-fix-the-bug.md)

## What is deliberately absent

- No submission ZIPs.
- No competition tasks, hidden data, reference patches, or test files.
- No executable competition agent code or prompt packages.
- No Kaggle credentials or API tokens.
- No raw leaderboard exports or participant-level data.

The competition rules required public sharing of competition code to happen on Kaggle. This repository therefore focuses on research findings and operational lessons rather than redistributing code.

## Attribution

The later budget experiments used the publicly released **Budget-Fit Single Agent** by `verracodeguacas` as a baseline. Public notebooks and forum discussions that informed the work are listed in [docs/08-references.md](docs/08-references.md). Any mistakes in interpretation are ours.

中文摘要见 [README.zh-CN.md](README.zh-CN.md).
