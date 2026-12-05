# Risk pricing and annual portfolio risk appetite

Generic candidate pricing principle from the December design discussion; no actual pricing policy, risk limits or commercial parameters are asserted.

## User direction

Move beyond a premium set around expected risk cost (sometimes below it), where gains in favorable years offset losses in unfavorable years. Bad years can affect several risk pools simultaneously. In particular, shared weather/prices can create correlated losses; warm conditions may have mixed effects across risks. Want a premium that protects more downside but does not eliminate all risk: e.g. a negative annual result around one year in five or ten rather than roughly every other year. The latter frequency is a motivation, not a mathematical consequence of pricing at the mean.

Candidate P80/P90:
- choose annual probability of negative post-premium result <=20% or <=10%, respectively.
- target is a candidate for validation/decision, NOT an approved percentile or promise of periodic losses. A quantile target does not bound loss magnitude or capital/liquidity needs.
- evaluate across the aggregate relevant risk portfolio, taking correlated risks and diversification into account; do not simply sum individual P90 charges.
- preserve separately defined operating efficiency/mitigation effects.

Let C_s = annual realized net risk cost in scenario s, after relevant normal mitigations and excluding double-counted costs. For fixed annual premium income H, condition Pr(H-C_s < 0)<=alpha; H can be set using the (1-alpha) quantile of C under the chosen distribution. If premium income depends on consumption/sales/product mix, calculate scenario-specific H_s(rates) and evaluate Pr(H_s-C_s<0) directly. Do not calculate quantile of costs alone and divide by average volume when volumes correlate with risk. Preserve the exposure mix, contract coverage, forward market conditions, and time horizon. Consider expected shortfall/tail-loss tolerance, stress tests, capital and liquidity in addition to frequency. No real parameters included.

## Premium decomposition

Candidate pricing components:
ExpectedRiskCostPremium = expected net cost of bearing the risk.
RiskMargin = additional compensation for uncertainty/downside under approved risk appetite.
TotalRiskPremium = sum.
If fixed annual income and quantile exceeds mean, indicative margin = Q_(1-alpha)(C)-E[C]. The target frequency is a floor/constraint, not necessarily the complete price (cost of capital, competition, tail risk and cost-to-serve matter). Be explicit where premium or other markups are charged, avoid undisclosed padding.

Risk pricing has two coordinated levels:
1. Component-level estimates/distributions, with risk drivers and exposures, approved per-unit rates.
2. Portfolio-level scenario aggregation/risk budget, calibrate total income/risk margin and allocate it back to components via a documented consistent attribution rule. Proposed: account for contributions to correlated downside and diversification; method not chosen.

Joint scenario engine uses coherent annual weather, consumption, prices, customer behavior, contract mix, imbalance prices and mitigations across all risk components. Same scenario IDs for all components; retain model/data versions. Calibration and backtesting, out-of-sample/stress performance and independent validation required. A pricing governance allocation is not a top-down dependency between component settlement functions: fix applicable quoted terms in each local portfolio before settlement. Settlement remains lower-to-higher as in 11.

## Follow-up

RiskOutcome = Settled - Actual (before premium, see 10); GM = RiskOutcome + Premium.
Separate favorable/unfavorable realization, mitigation performance versus reference, expected-cost premium and additional risk margin. Do not present modelled savings as realized GM. Track annual distribution of combined and component results. The mini risk center owns its own attributable performance; shared capital and risk correlations remain portfolio-level.

## Open

Choose portfolio scope, alpha, tail appetite, scenario methods/weights and premium allocation. Distinguish individual risk premium quote from cost of delivered service and explicit margin. Validate current products/contractual rights, market competitiveness, regulatory/audit requirements and whether rate constraints are feasible. This note is a proposal, not authority to change prices.
