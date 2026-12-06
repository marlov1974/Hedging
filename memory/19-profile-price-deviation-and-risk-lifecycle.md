# Profile risks: contracted price shape versus consumption shape change

## Latest clarification

Peak is protection against price variation for the CONTRACTED coarse profile, not a promise to hedge the realized peak/offpeak split. Profile contains two different risks and the current proposed decomposition treats them as separate customer-side economic components:
1. Profile Price: remaining detailed 15m price-shape risk for a fixed original profile, beyond the contracted Peak protection.
2. Profile Deviation: risk of changes in the customer's actual shape relative to that original profile, on constant monthly energy volume. Explicit risk premium is essential.

The second can include both an observed revision of forecast and forecast error at delivery. They are internal risk/performance subdivisions of Profile Deviation, not automatically separate customer products. The same original/revised/actual logic applies to Volume's total-volume risk. This decomposition supersedes the older actual-Peak/profile assumption in 12 for target design.

## Reference lifecycle

The reference profile can be contracted with the customer (coarse profile in a two-band portfolio offer; detailed profile if a detailed price-only offer is defined) or estimated by the provider at contract formation (full fixed-price protection). For a customer commitment preserve the exact reference version, volume, calendar, price basis and contractual terms at call-off/contract event. It can be internal and not shown in the fixed-price contract. Do not assume the standard two-band product already sells 15m price protection.

For each matched protected reference volume V and quarter t, distinguish:
b = flat Base shape (V allocated by time share).
k = agreed or originally estimated coarse Peak shape.
f = original detailed 15m reference shape at commitment.
g = latest applicable forecast shape before defined cutoff.
j = last actually hedged forecast/reference or hedge state (may differ from g).
h = actual measured shape normalized to V.
a = actual energy, whose total may differ from V.

b,k,f,g,h sum to the same V. Construct coarse k from a consistent band allocation; a different k and f band split belongs to the contractual detailed delta unless it is explicitly handled elsewhere. If actual month total is zero, h is undefined without an agreed fallback; do not silently divide by zero. Define forecast vintages/cutoff and keep Last Hedged separate from Latest: choosing not to hedge a known change is a risk/hedge decision, not a forecast miss.

## Gross risk decomposition

Using the SAME realized spot p_t for all comparisons (MWh * EUR/MWh):
Peak price shape = (k-b)*p
Profile price shape = (f-k)*p
Forecast development = (g-f)*p
Residual profile risk = (h-g)*p
Profile Deviation = (h-f)*p = development + residual
Total shape risk = (h-b)*p
Volume difference = (a-h)*p as raw reference value; contractual compensation depends on protected price, see 20.

These are raw incremental price-weighted shape exposures before premiums and market hedge payoffs. They telescope; positive means increased cost relative to previous profile. Do not equate every quarter's gross exposure to a settled amount without preserving/reallocating booked amounts. With equal total volume, any constant underlying price cancels at monthly aggregation but need not cancel each interval. For economic 15m settlement use the H/B difference identity in 20, and distinguish net profile cost from customer charge and actual market cost.

## Risk mitigation

Peak and Profile Price start with a defined exposure at commitment. They can mitigate price-shape risk with appropriate market instruments or approximating monthly base-equivalent hedges. Different hedges may share the same market execution instrument but must retain distinct economic risk causes.
If QPeak and QFull are dimensionless total-month-volume multipliers computed with consistent methodology/price reference:
Base equivalent V.
Peak extra V*(QPeak-1).
Profile Price extra V*(QFull-QPeak).
Total initial V*QFull.
E.g. V=100 MWh, QPeak=1.10, QFull=1.20 -> 100+10+10 =120 MWh equivalents, not physical energy. A monthly equivalent is an approximation, not an exact hedge of an arbitrary quarter-price distribution. Q factors must match the exposure dimension and not be blindly summed across Sys and EPAD. Q-term/prices are currency/MWh, not factors.

Profile Deviation sells risk transfer and collects premium even if no initial external hedge is required. Monitor customer/resource forecasts; detect changes in shape and re-estimate the hedge need. If the full Q factor changes 1.20->1.25 solely due to a forecasted shape change, with V=100 and same price basis, delta=+5 MWh equivalent. Attribute that order and payoff to Profile Deviation (not Profile Price). If Q decreases, a signed reducing trade may result. If no mitigation chosen, retain decision and risk exposure. An initial hedge for systematic known/hedgeable deviation is possible; zero initial position is a simple case, not a rule. New price expectations for a fixed reference shape can justify rehedging of the relevant price-shape account without rewriting customer contract.

The latest-vs-actual residual cannot be completely anticipated. Mitigate with better forecasts, diversification and, where economically/contractually suitable, flexibility/optimization; price remaining uncertainty. In delivery-period shape attribution, distinguish deviations from original shape from deviations after last relevant forecast or hedge decision. Do not mix with physical DA/ID imbalance; shape comparison uses common DA price reference, balancing economics belongs to its own account unless explicit allocation/matching avoids double counting.

## Price/premium semantics

- Peak and Profile Price prices compensate the agreed shape exposure, hedging and residual price-shape risk. A fixed price may bundle their charges into a common Q-term. Not every part of the price is a pure risk margin.
- Profile Deviation has its OWN risk premium for uncertainty/change of consumption profile (user explicit), covering expected net costs, possible future rehedging/spread, residual risk and additional risk margin as appropriate. Customer's original price and entitlement do not change when provider rehedges. Quote based on risk drivers such as shape stability, forecast horizon, customer behavior, price correlation, mitigation performance, transaction cost. Portfolio-calibrated P80/P90 is candidate pricing methodology (14), not adopted policy.
- Volume is a sister change-risk component with explicit V-term. Distinguish original/latest/actual monthly volumes and net cost of mitigation. Forecast revision in total volume may cause base AND profile trades; attribute both to Volume if the volume change caused them. Forecast change in shape at unchanged volume belongs to Deviation. Price-shape updates of the fixed reference belong to the relevant price-risk account. When several inputs change at once, use an explicit attribution order/decomposition holding other inputs fixed, plus defined allocation of interaction effects. Exact policy OPEN.

Commercial packages may combine Peak+Profile Price+Profile Deviation into one visible Q-term when charges have compatible bases; otherwise combine amounts and only then compute displayed unit price. A hypothetical price-only detailed-profile product could protect fixed shape without protecting changes. It is an illustration of composition potential, not an announced product. Full profile with no volume risk must not grant free volume protection; 0% tolerance analogy describes coverage, not necessarily a mandatory extra cap transaction. Premium base/contract rules must be explicit.

## Performance and capabilities

Separate gross consumption-shape deviation, forecast development, residual forecast error, effect of timing/choice of mitigation, market payoff, premium, and cost-to-serve. The reference profile must never be overwritten by a forecast revision or by actuals. Keep traceable event cause, risk bearer, resource, market position and reference/version.

Example in 20: original shape valued 240 EUR, latest 245, normalized actual 250 -> 5 forecast-development + 5 residual, total 10. Illustrative rehedge payoff 1.5 and premium 12 -> net risk outcome -8.5, GM +3.5. This is the account convention where actual cost is negative for hedge receipt and shape compensation is on customer settlement. Equivalent internal transfer attribution must balance.

Production capability candidates for Profile Price: long-term price-shape modelling, original shape estimation/contract capture, Q-factor calculation, initial hedge, price-basis risk mitigation, pricing and settlement. For Profile Deviation: ongoing consumption forecasting, change detection, rehedging, behavior analysis, residual forecast performance, risk premium and settlement. Shared enablers may support both without conflating P&L (17). One component's capabilities can improve another's outcome; distinguish realized profit from counterfactual savings.

Open: exact Q-factor estimation, risk premium models, reference capture per cohort, choice of forecast cutoff, hedge policy/price dimension, conditional rehedging and netting, interaction attribution, separate commercial availability, corrected actuals, zero/negative positions and allocation of shared market outcomes.
