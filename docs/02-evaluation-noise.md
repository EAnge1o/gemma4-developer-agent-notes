# Evaluation noise and submission variance

## The central problem

In this competition, the same submission package could produce different public scores. The variation was large enough that a small prompt or configuration change could look helpful in one draw and harmful in the next.

Examples observed in our archive and in public discussions:

- identical package draws around 0.15 and 0.20;
- a byte-identical resubmission moving 0.20 → 0.18 → a backend-error 0.00;
- public notebooks reported across roughly 0.13–0.20;
- a community summary of repeated draws around a mean near 0.15 with a standard deviation near 0.02.

These numbers are memory aids, not a calibrated noise model. They are enough to establish the operational point: **one draw is weak evidence for a small effect**.

## What the host clarified

Public host statements summarized in our notes said:

- deterministic inference settings do not remove submission variance;
- a very high early score had been affected by a metric bug and was later corrected;
- final ranking uses the private leaderboard, with submission time as a tie-break;
- participants could select two final submissions.

The practical consequence was that repeated real draws of the same credible package were more valuable than endlessly producing new variants with no repeated evidence.

## Score deltas versus task deltas

Public leaderboard fractions are coarse. With roughly sixty public tasks, one task is about 0.017. A move from 0.17 to 0.18 is one task; a move from 0.18 to 0.20 is roughly one to two tasks. That is inside the observed noise band.

A more informative evaluation records:

- which task IDs resolved;
- which failures were the intervention intended to rescue;
- which task verdicts changed;
- whether an earlier success was lost;
- whether the run ended in a backend error or an empty patch.

An aggregate can improve while the intended mechanism still failed.

## A practical reporting protocol

For each package or configuration:

1. Record the SHA-256 of the exact submitted bytes.
2. Run the same task set more than once when resources permit.
3. Report every run, not only the maximum.
4. Align task IDs across arms.
5. Name the failures the change is supposed to fix.
6. Treat changes smaller than the noise band as unresolved.
7. Separate backend/queue errors from genuine low scores.
8. Do not compare packages using different task subsets unless task-level overlap is visible.

## Operational implications

- A single 0.20 draw does not imply a stable 0.20 package.
- A one-task difference is not a reason to rewrite the prompt.
- A `0.00` with collapsed submission bytes is a failure signature, not a normal draw.
- Repeated draws of the strongest package are often a better use of quota than testing a new variant every day.
- If the rules allow two final submissions, choose two **independent** hashes, not two names for the same package.

The last point was directly relevant to our work: `v18_exact` and `v23_bli` were the same bytes.
