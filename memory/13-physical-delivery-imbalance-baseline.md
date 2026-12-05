# Physical delivery and collective imbalance — December design memory

Generic target concept, not a description of current production or a market-approved tariff. Read with the resource handover and the economic measures in 10. Preserve the separation between external market accounting and contractual customer settlement.

## Physical energy identities

Per quarter, F is executed DA volume (not automatically latest forecast), I is signed net intraday volume, A is actual consumption and R=A-F-I is the residual in the simplified model. For multiple ID trades use individual signed values, not an arbitrary average. Assuming no additional transfers or adjustments:
Market cost = F*p_DA + sum(I_j*p_ID_j) + R*p_IMB.
Equivalently = A*p_DA + sum(I_j*(p_ID_j-p_DA)) + R*(p_IMB-p_DA).
This identity permits a customer-facing spot reference that always means actual energy times area DayAhead price, rather than a volume-weighted mixture of DA, ID and balancing. Intraday spread and residual imbalance spread remain separate.

Synthetic example: F=10, I=2, A=13 MWh; DA=50, ID=60, imbalance=90 EUR/MWh. External costs 500+120+90=710 EUR; equivalent Spot 650 + ID spread 20 + imbalance spread 40=710. Without ID and holding imbalance price constant, counterfactual cost above DA would be 3*(90-50)=120; with ID it is 60. Mitigation benefit 60 is a comparison, not another realized charge. Actual market price/volume might differ in a causal counterfactual. Real settlement must incorporate bilateral transfers, balancing energy adjustments, activation/rebound, applicable fee bases and signed surplus/shortage correctly.

Customer with own imbalance can receive DA contracted/scheduled volume * DA price, own ID trades and residual imbalance at agreed market prices, or an equivalent spot+spreads representation. For collective balancing customers, keep customer Spot = actual * DA price; avoid hiding ID in the spot price. ID trades can serve imbalance mitigation, or have separate commercial attribution for customer-directed trading. Collective balancing absorbs appropriate actual ID spread, netting and remaining balancing costs once. Own imbalance and collective balancing must not both charge the same energy scope. Forecast specialization is not the same as splitting market netting; preserve netting where allowed.

## Two parallel production models — main user direction

Design a continuously calculated virtual Baseline that represents a competent conventional electricity retailer under simple forecasting conditions:
- ONE consumption forecast collective per bidding zone/price area.
- ALL portfolio consumption/resources in that area, INCLUDING individually forecasted / specially treated B2B customers and those with own imbalance.
- A good standard forecast model using aggregated weather information available before DA gate closure.
- No separate customer or special resource forecasting collectives, own detailed weather, price-response forecasting, ID mitigation or active flex mitigation in the reference policy.
- Forecast vintages must use only data available at the time. Recalculate realized hypothetical balancing outcome with actual market reference prices and same-scope metering. Do not use hindsight forecasts.

Actual production can specialize in smaller or attribute-based forecast collectives, individual industrial/load forecasts, detailed or own weather forecasts, price-sensitive response, asset forecasts, intraday trading, internal netting and flexibility/optimization. These are capabilities to measure, not guaranteed improvements.

## Baseline price — specific user clarification

Baseline is one TOTAL reference balancing cost per bidding zone. Divide it by TOTAL actual consumption of the ENTIRE portfolio in that zone, including specially handled and own-imbalance customers. Monthly pricing period is the current proposed convention.

B_(zone,month) = C_baseline_(zone,month) / sum(A_all_resources,zone,month).
CollectiveImbalance customer settlement per quarter = A_customer,t * B_(zone,month), only where that product component is contracted.

Do not shrink the denominator to paying collective customers. Do not adjust the baseline membership because a resource changes actual forecasting/settlement treatment. Baseline cost is incremental to the DA reference, not the full energy purchase. Define which balancing fee(s), signed credits and other charges belong in this cost; never bill the same fee twice. Handle zero consumption denominator explicitly. Use actual price information only for settlement of an already defined reference scenario, not for backfitting forecasts.

Illustration: total zone consumption 1000 GWh, collective ordinary 700, specially forecasted collective 200, own imbalance 100; hypothetical baseline cost 2 M EUR gives 2 EUR/MWh. Collective customer revenue = 900 GWh * 2 = 1.8 M EUR. If attributable actual collective cost = 1.0 M EUR, performance outcome = 0.8 M EUR. Own-imbalance reference share = 0.2 M EUR is not a collective customer charge; if actual own cost 0.15 M EUR, improvement 0.05 M EUR belongs to that customer's economics if passed through. Total portfolio benchmark improvement 0.85 M EUR does not equal supplier GM in all contractual scopes. Attribution/allocation of actual cost and netting benefit is an explicit open decision.

## Risk/GM and customer offering

Baseline provides a transparent candidate reference charge. The provider owns both overperformance and underperformance versus that benchmark, rather than automatically passing actual cost through. The objective is earned operational margin, not hidden markup. This is a proposed benchmark method, not proof of market fair value or automatic acceptance by audit or regulators. Independently validate comparability/representativeness, including external market/peer evidence where obtainable. A good standard reference should not be deliberately degraded; version and approve changes ex ante, preserve inputs/models, test reproducibility, treat both good and bad results symmetrically, define corrections and governance. Forecast improvement savings should not justify arbitrary retroactive index changes. Customer terms should clearly describe reference-based pricing rather than claiming pass-through of actual cost.

For fixed-price configuration add a separate CollectiveImbalanceHedge. The underlying settlement remains baseline-based; hedge compensates the contractual benchmark charge and receives its premium. Example: benchmark 2, actual 1.2, hedge premium 2.2 EUR/MWh. Underlying performance outcome +0.8; hedge contribution +0.2; combined charge 2.2, GM +1.0 (before production costs). No double counting of actual balancing cost.

Attribution: use frozen intermediate scenarios to estimate incremental value of specialized forecasts, weather, price response, ID and flex. Order matters and interactions require agreed attribution (e.g. an ordered waterfall). Account for intervention costs, activation/rebound, opportunity cost, and the fact that controllable consumption can itself differ under no-intervention counterfactual. Same observed consumption is a controlled comparison for forecasting, not necessarily a causal measure of physical flexibility. Keep diagnostic savings separate from settled amounts and reported GM.
