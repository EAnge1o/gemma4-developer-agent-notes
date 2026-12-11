# LoRA, adapters, and quantization

We investigated LoRA and small-model adapters but did not find a route that justified the serving and evaluation cost within this competition.

## What the probes showed

Public discussions and our retained notes raised several red flags:

- a zero-weight adapter reduced throughput by roughly 22–25% in one reported test;
- some adapter loads interfered with thinking/tool-call behavior;
- several LoRA probes produced the same score as the base setup;
- a small-model LoRA result did not beat the raw base model on a local panel;
- the serving path adds enough overhead that a small accuracy gain may not survive the time budget.

These results are environment-specific and should not be generalized to all LoRA use. They do, however, argue for a mandatory preflight:

1. measure base throughput;
2. load a zero-weight adapter and measure again;
3. verify that the adapter changes model outputs;
4. verify that the thinking channel and tool calls still work;
5. run a small paired task panel;
6. only then consider full training.

## Quantization is part of the agent, not a footnote

In a fixed-weight competition, the served quantized model is part of the task definition. A local result from a different precision or serving stack may not transfer.

Our operational conclusions were:

- do not assume a full-precision result predicts the QAT leaderboard;
- benchmark the exact serving stack;
- include model-load time and extra adapter overhead in the time budget;
- keep a base-model control in every adapter comparison.

## Why we stopped short of a large training program

Training was not the only constraint. A successful adapter still had to:

- load through the competition submission format;
- preserve the exact tool interface;
- avoid degrading the thinking channel;
- fit the per-task time budget;
- show a gain larger than submission noise.

Given the observed overhead and weak evidence of live gain, the expected value was poor compared with repeated evaluation of a strong base configuration.

The broader lesson is to treat fine-tuning as a systems experiment, not just a loss-curve exercise.
