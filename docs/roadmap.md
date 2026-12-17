# Roadmap

Advance when the evidence supports the next decision. A documented failure to estimate a quantity is a valid research result.

| Milestone | Deliverable | Exit test |
| --- | --- | --- |
| 0 • Foundations | Charter, method, worked example | Review boundaries and agree on the first question |
| 1 • Global baseline | 2025 electricity range, source register, sensitivity table | Independent rerun matches published outputs. Explain differences between methods and quantify coverage gaps |
| 2 • First intervention | Compare immediate and delayed batch execution in one grid region | Hold completed work and deadline fixed. Report emissions, water trade-offs and conditions that reverse the decision |
| 3 • Lifecycle | Hardware cohort inventory from extraction through reuse and disposal, plus buildings | Reconcile stocks and flows. Compare extending GPU life with replacement for equivalent work |
| 4 • Wider effects | Case study of AI-assisted work against a credible alternative | Include induced demand, test attribution and show break-even conditions |
| 5 • Expansion | Reuse the evidence model in a second industry | Independently reproduce one cross-sector result without counting shared infrastructure twice |

## First three issues

1. **Register sources.** Start with the IEA Key Questions on Energy and AI and the [de Vries-Gao study](https://doi.org/10.1016/j.patter.2025.101430). Extract definitions, original tables, rights and dependencies. Document why facility type and workload share differ. Reject unsupported conversions.
2. **Build a local baseline runner.** Implement both formulas with synthetic fixtures. Test unit conversions, missing values, duplicate cohorts, impossible shares and overhead counted twice. Add a single offline reproduction command and continuous integration before using real data.
3. **Challenge the estimate.** Replace fixtures with reviewed evidence, run low and high scenarios, withhold one source at a time and identify which new disclosure would most improve the result. Publish only the geographic scope supported by evidence.

## First mitigation experiment

Choose a region with hourly grid data. Compare a fixed batch job starting on arrival with the same job scheduled within a 24-hour deadline using only information available at scheduling time. Evaluate against realised conditions. Distinguish average grid accounting from marginal avoided emissions. Track cooling changes and failed deadlines. If water data are missing, leave the water outcome unresolved.
