# Paper-style writeup

This directory contains the paper-style retrospective prepared during the competition:

**When More Budget Does Not Fix the Bug**  
*Repeated evaluation, budget interventions, and tool-delivery failures in a fixed Gemma 4 software engineering agent*

The writeup covers:

- repeated runs of the same agent on ten tasks;
- 28-vs-40 tool-call budgets;
- 8-vs-12 minute session limits;
- a twelve-task FastAPI delivery audit;
- practical implications for agent evaluation.

The analysis is local and diagnostic. It does not claim an official leaderboard improvement or a universal budget policy.

The original local package included derived records and a reproduction script. Those are intentionally omitted from this public notes repository because the competition rules direct public code sharing to Kaggle. Aggregate results remain in [`data/analysis_summary.json`](data/analysis_summary.json), and the two figures are included with the manuscript.
