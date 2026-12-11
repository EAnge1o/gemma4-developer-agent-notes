# Optional figures for the Kaggle Writeup

Place Figure 1 after Section 4.1 and Figure 2 after Section 4.3. The manuscript remains readable without figures.

**Figure 1. Repeated local task outcomes.** The same early agent is run three times on the same ten task IDs. Three task IDs change verdict. Run-level resolution fractions are 0.30, 0.20, and 0.20. These repetitions use the early configuration, which differs from the later Budget-Fit baseline; their variance does not provide a numerical threshold for the later comparisons.

**Figure 2. Task-matched budget comparisons.** Increasing the tool-call limit changes aggregate resolution from 3/10 to 4/10, while rescuing neither of the two targeted failures. Increasing the session limit preserves all twenty task verdicts, including the six successes, and rescues none of three previously timeout-flagged failures. Each arm is one stochastic run; bars are observed local fractions without an estimated uncertainty interval or a claim of statistical significance.
