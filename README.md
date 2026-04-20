## Causal ML — DML and Causal Forests for Policy Evaluation

### Objective
Implemented and diagnosed a Double Machine Learning workflow to estimate causal treatment effects with valid cross-fitting, then extended the analysis to individual-level heterogeneity using causal forests.

### Methodology
- Diagnosed and corrected a broken manual DML pipeline by fixing three core issues: in-sample prediction leakage, missing treatment residualization, and an incorrect treatment effect formula.
- Verified the corrected manual cross-fitting procedure on a simulated data-generating process with a known true average treatment effect (ATE = 5.0).
- Estimated the causal effect of 401(k) eligibility on net financial assets using the `DoubleML` package with Random Forest nuisance learners and 5-fold cross-fitting.
- Conducted sensitivity analysis to evaluate how robust the estimated treatment effect is to potential unobserved confounding.
- Fit an `EconML` `CausalForestDML` model to recover individual-level Conditional Average Treatment Effects (CATEs).
- Compared coarse subgroup-based heterogeneity analysis to forest-based CATE estimation to assess the tradeoff between interpretability and granularity.

### Key Findings
- The corrected manual DML pipeline successfully recovered the simulated true treatment effect, confirming that proper cross-fitting and double residualization are necessary for unbiased causal estimation.
- In the 401(k) application, DoubleML produced a statistically meaningful positive ATE of eligibility on household net financial assets, consistent with the view that retirement plan access increases savings accumulation.
- Sensitivity analysis provided a robustness benchmark for how strong omitted confounding would need to be to materially weaken the result.
- The Causal Forest revealed substantially richer treatment-effect heterogeneity than subgroup DML, showing that response to 401(k) eligibility varies meaningfully across households rather than only across broad analyst-defined bins.

### Technical Takeaway
This lab demonstrated how modern causal ML methods combine econometric identification with machine learning flexibility: DML is well suited for disciplined ATE estimation, while Causal Forests are more useful when the goal is targeting, personalization, or discovering heterogeneous policy effects.
