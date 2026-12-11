# References and public sources

## Competition and paper track

- [Google - The Gemma 4 Developer Agent Competition](https://www.kaggle.com/competitions/gemma-4-developer-agent)
- [Gemma 4 Developer Agent Paper Track](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper)
- [Official main leaderboard](https://www.kaggle.com/competitions/gemma-4-developer-agent/leaderboard)
- [Official Paper Track winners](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/hackathon-winners)
- [Official small-model final leaderboard output](https://www.kaggle.com/code/ryanholbrook/gemma-4-developer-agent-small-model-leaderboard/output)

## Post-competition result writeups

The detailed Chinese synthesis is in [09-winners-postmortems.zh-CN.md](09-winners-postmortems.zh-CN.md).

- [1st place: On the Robustness and Integrity of SWE Benchmarks](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/by-yurnero-alehandreus-conor)
- [What Actually Improves an AI Coding Agent? 61 Experiments with Gemma 4](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/what-actually-improves-an-ai-coding-agent)
- [331st Place (Silver): Offline Evals, Context Tuning & Why I Dropped LoRA](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/331st-place-silver-offline-evals-context-tunin)
- [527th place (bronze): the budget moved the score, the prompt didn't](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/527th-place-bronze-the-budget-moved-the-score)
- [975th: four identical submissions, and why our 0.20s became 0.17s](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/975th-four-identical-submissions-and-why-our-0-2)
- [Small Coding Agents Fail at the Edit, Not the Search](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/writeups/new-writeup-1794341777277)
- [CompactFork: Rerunning Coding Agents from Compaction Boundaries](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/writeups/new-writeup-1794212468838)
- [RT-SWE-Bench: Passing Tests Is Not Enough for Coding Agents on Real-Time Code](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/writeups/new-writeup-1793820997310)

The first-place approach is documented as a benchmark-integrity case study, not as an endorsed coding-agent recipe. Its official standing and the public dispute are described in [09-winners-postmortems.zh-CN.md](09-winners-postmortems.zh-CN.md).

## Public discussions

These discussion IDs are recorded in our internal notes. Titles and interpretations may evolve on Kaggle; use the linked threads as primary sources.

- [Discussion 760924](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/760924): repeated identical submissions and score variance.
- [Discussion 759514](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/759514): variance of an identical public notebook.
- [Discussion 760126](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/760126): host clarification around metric correction and variance.
- [Discussion 761004](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/761004): byte-identical resubmission and backend-error signature.
- [Discussion 761941](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/761941): noise, prompt changes, and small-model edit failures.
- [Discussion 760014](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/760014): large trial report covering thinking budget, LoRA, and sampling.
- [Discussion 760595](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/760595): trace-level diagnosis of failed patches.
- [Discussion 760471](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/760471): submission queue and end-to-end timing.
- [Discussion 750713](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/750713): adapter-scale and repeated-command issues.
- [Discussion 748323](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/748323): harness changes and versioning.

## Public notebooks and baselines

- `verracodeguacas`, [Gemma 4 Agent: Budget-Fit Single Agent](https://www.kaggle.com/code/verracodeguacas/gemma-4-agent-budget-fit-single-agent)
- `honghanhhh`, *Gemma 4 baseline LB 0.24*
- `denpugovkin`, *Gemma 4 Repair Lab: compare before you submit*
- `bliverrigpdoge`, *LB 0.22 3 tweaks, 40 tool calls, no training*
- `flexonafft`, *Gemma 4 budget-aware coding agent v2*
- `dmitriigluzdov`, *Gemma 4: measure before you tune*

The repository does not redistribute these notebooks or their code. Names are included for attribution and follow-up reading on Kaggle.

## Research background

- Carlos E. Jimenez et al., [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770), 2023.
- John Yang et al., [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793), 2024.
