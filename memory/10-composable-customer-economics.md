# Composable customer economics — December 2026 design memory

## Status and scope

Sanitized, generic target-design handover from a modelling discussion, not a description of a particular company's production, pricing policy, or contracts. All examples are synthetic. Read alongside 09 and the September resource handover. This is design memory, not authorization to change code or an implementation package.

## Core direction

The commercial product is a composition of reusable product components. The customer economy is the sum of their signed economic contributions. A fixed-price offer is the most aggregated view of standard underlying delivery, fees, services and risk-transfer components; it is not an independent billing engine. Spot and fixed-price products should use the same underlying component vocabulary and hierarchy. A product configuration determines which components apply, which costs are covered by a fixed price, and which remain separately variable.

Every component can produce an economic amount series at 15-minute delivery resolution. Calculation grain, transaction grain and publication grain need not be identical. A monthly calculation or capacity payment can be allocated to quarters with value conservation and a documented allocation rule. A zero-consumption interval can still have an economic amount. Never require division by actual consumption to represent a cash flow.

## Working component catalogue (not final codes)

Physical energy: DayAhead / Spot, Intraday, IndividualImbalance, CollectiveImbalance.
Price and shape: Sys, EPAD, Peak, Profile, Volume, VolumeCap.
Risk-transfer extensions: CollectiveImbalanceHedge, fee hedges, other explicitly contracted fixed-price protection.
Fees and other products: SpotMarkup, system volume fee, imbalance fee (if not included elsewhere), reserve fee, market fee, financing/interest, environmental attributes / guarantees of origin.
Flexibility: FlexCapacity, FlexActivation, Rebound; Optimization where it represents a distinct contractual cash flow.
Currency: CurrencyHedge / currency conversion (different concepts; see below).

Names are conceptual. Do not equate every listed item with an independent market instrument. An explicit premium can be a child price component. A benefit that already lowers measured consumption or another settlement amount is NOT another charge or credit merely because it is useful for performance reporting.

## Aggregation / demo

User wants an adjustable detail slider: most aggregated Fixed Price -> increasingly detailed composition -> individual price components inside each product component. Proposed five levels (exact grouping still open):
0 Commercial Product (Fixed Price, variable, portfolio product).
1 Economic Domain (energy, balancing, fees, financing, environment, flexibility).
2 Economic Component (an exposure and its protection together; e.g. collective balancing including hedge).
3 Product Component (CollectiveImbalance and CollectiveImbalanceHedge separately).
4 Price Component (e.g. risk premium and risk settlement inside the hedge).

Example: CollectiveImbalance 4 EUR/MWh plus CollectiveImbalanceHedge = premium 1.5 minus compensation 4 = -2.5. Combined 1.5. Underlying + hedge adjustment + premium, not two independent full costs. Similarly a system fee can have its own hedge to transfer risk of fee changes without requiring an exchange-traded derivative. Already fixed charges need not be hedged again.

Three independent detail axes: economic component hierarchy; organization (customer/group -> legal entity -> site -> resource); time (year/month/day/quarter). Customer, Actual/cost, risk outcome, premium and GM are measure perspectives, not more hierarchy levels. Reconcile all aggregation levels in amounts; calculate €/MWh only after choosing the correct denominator. Keep billing lines distinct from management views where appropriate.

## Economic measures and signs

Use customer-charge-positive / supplier-cost-positive sign conventions in this note; income or credit is represented by opposite sign in its respective series.
- Actual: attributable actual net cost, including risk mitigation cash flows exactly once.
- Settled: net contractual charge/credit excluding premium.
- Premium: charge for transferring risk (may include explicit expected-cost and risk-margin elements).
- RiskOutcome = Settled - Actual.
- GM = RiskOutcome + Premium.
- Customer amount = Settled + Premium.

These are measures at the same scope/period/currency. If showing separate underlying and hedge components, the hedge's settlement is a signed adjustment, while the combined exposure's Settled is the net amount before premium. Do not count the underlying cost both in the underlying component and again as the hedge component's external cost. If an internal transfer is used for attribution, its counterposting must reconcile and eliminate in totals.

Example of full fixed risk charge: underlying 4, hedge adjustment -4, premium 2. Net customer charge 2, actual cost 4, risk outcome -4, GM -2. Actual can include a negative cost for market payoff. Counterfactual savings are separate diagnostic measures, not additional realized cash flows. See 13 for collective imbalance benchmark and 15 for production costs.

## Currency

Design direction: retain an EUR reference basis, preserve original transaction currency and amount, separate contractual currency/FX exposure and the chosen display currency. The market-access/treasury provider may sell a bundled currency-hedged price; its hedging can remain with that provider. Conceptually unbundle EUR price, actual FX conversion, contractual FX adjustment and any premium or spread; recompose to the original cash flow. Require data sufficient to identify the EUR price and FX terms; do not assume a bundled price uniquely identifies them.

Synthetic example: EUR 50/MWh, contract currency price SEK 560/MWh, implied rate 11.20 SEK/EUR (only if there are no other undisclosed terms). At actual rate 11.50, underlying conversion gives SEK 575 and FX adjustment -15, yielding SEK 560. A change of display currency must never change contractual obligations, FX exposure or stored source transactions. Distinguish reference, transaction, settlement and reporting currency/rate/time. Not every external fee or service is EUR-denominated; check each original contract/fee currency. No current external fee-currency schedule is asserted here. Candidate modern.currency and market.currency are not approved schema names.

## Public-safe consistency guard

Modern and Market remain distinct source legs in the newer target direction (09); Classic is a derived compatibility view. Existing prototype documents and package P0038 instead describe a persisted foundation with Modern and Classic projections. This is an explicit design-to-implementation conflict, not a reason to silently rewrite older specifications. A future package must reconcile cash-flow semantics and schema. Preserve value and history across views and avoid double counting.
