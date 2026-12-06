# Integrated continuation: capabilities, product components and hedging

## Scope / priority

Latest design continuation, after the earlier December notes 10–15. This memory set is for future reasoning and requirements, not an implementation instruction. It deliberately preserves three related workstreams without collapsing them:
1. Capability Model — what the business can do, core/macro compositions, flows, dependencies and value/production synergies (17).
2. Product Component Model — what economic customer value is delivered; distinct contractual exposures, prices, risk accounts and contribution; strategic objectives and shared cost responsibility (16,18).
3. Hedging Model — how that is realized mathematically, via call-offs/contract events, positions, market commitments, profiles and settlement (18–20 plus earlier 06,09,11–14).
Shared principles: stable building blocks, reuse and composition, explicit semantics and dependencies, multiple projections, value conservation, attribution by event cause, no double counting, measurable business value. A core capability is not the same object as a product component or an account; digital realization is another relation. Keep these distinctions even when the objects have similar names.

## Most recent changes versus old memory/prototype

- Market share is a strategic objective distinct from GM/intensity of earning; attractive services, sales/marketing and acquisitions contribute. Sales may be measured on customers' GM but this is not proof of causal creation of all GM. See 16.
- Core capabilities have stable purpose/outcome and identifiable direct or enabling value; Macro Capability and Capability Group are one concept. Hierarchies and end-to-end flows are different views/compositions. A flow connects macros in context. Record both necessary dependencies and opportunities for value/production synergies, as well as competing resource uses. See 17.
- Baseline Calculation is a capability of the Collective Imbalance component; the baseline is its reference production/result, with ALL zone consumption in denominator even if separately handled. Still use 13 for detailed benchmark mechanics. Actual production improves GM by beating the reference, subject to commercial/audit validation.
- Three names: Classic (Peak/Offpeak), Market Aligned (Base/Peak), Value Normalised (separated value/risk dimensions). "Modern" in older memory may mean either source customer leg or former Base/Peak presentation. Do not conflate Market Aligned with actual Market source leg. New conceptual customer source is Value Normalised. Classic and Market Aligned should be derived presentations of equivalent contracts. Preserve exact settlement and cash-flow semantics, not just nominal trade value.
- Entire ground hedge volume belongs to Sys/EPAD. Peak is contracted coarse price shape protection, not actual peak-share risk. Proposed standard chain adds Profile Price (detailed contracted price shape) on Peak, then Profile Deviation (changes in consumption shape, explicit risk premium), then Volume (total-volume change), then Cap (partial return of risk). Profile Deviation includes forecast development and residual actual-vs-forecast internally. Latest forecast and last hedged state differ. See 19.
- Prior 12 Excel v0.2 remains a historical experiment using actual band share, one Profile component and different numeric inputs. New fixture 20 is a different controlled scenario, not an assertion that the workbook/prototype was updated. It includes a correct 15m B/H state transformation with potentially nonuniform prior booked value, exact three-view coarse-shape equivalence and account-level P&L reconciliation.
- Currency, balancing reference and premium/portfolio-risk direction in 10,13,14 remain useful; no final pricing policy or real external market validation claimed.

## Return to B2C event journal

The user recognized that the value-normalised components are the economic risk-management P&L accounts originally sought in B2C. This is the strongest rationale for one common economic core. B2B calls and B2C contract events have different triggers, not necessarily different financial machinery. B2C may also require offer/post-contract price risk, pre-contract hedging-window exposure/volatility management and separate contract uncertainty/churn causes (regret, credit failure, death, move etc. as appropriate). Such internal risks need not be separately customer-purchasable. Earlier exact reserve/account/event semantics are not complete; 06 and September handover retain prior decisions and open issues. Keep pre-contract hedge at window level, avoid double counting transition to actual resource commitment, and do not rewrite old prices on internal rehedging. Need explicit journal posting and risk bearer vs execution/instrument semantics.

## Explain the model / demonstrate, rather than assert

Working narrative: the business wants independent economic risk ownership and profitable service production; risk accounts are the basis, products compositions, customer representations projections, billing a use of the same economic model. Show the common small teaching universe (4 months/year, 2 days/month, 4 quarters/day, Q2/Q3 peak) before introducing complex examples. Present Classic and Market Aligned as useful existing perspectives, not wrong ways for customers to see the world. The benefit of Value Normalised is the distinct economic scope and independence of risk ownership, enabling product changes and transparent GM. Do not claim compatibility without verifying original customer rights/index/cash flows.

Proposed document/demo sequence:
1. Business ambition (customer value, earning ability, market share distinct).
2. Risk/P&L account definition and value normalisation.
3. Parallel universe and a simple customer commitment.
4. Detailed economic component definitions: customer value/scope, pricing, capabilities and risk mitigation, local trades/positions, inherited/global inputs, 15m settlement outputs and P&L.
5. Three perspectives on the same agreement, proof of value and per-quarter cash-flow equality for varied spot paths.
6. Source customer/market legs, event-to-order attribution, compatible aggregation/netting.
7. Price shape vs consumption shape changes, original/latest/last hedged/actual references and residual.
8. Volume and cap, reversals, add a component during a four-month year.
9. Invoice and P&L reconciliation, operational improvement, risk pricing, cost-to-serve.
10. Show capability relationships and shared forecast/optimization enablers, and how investment improves service economics.

Demo detail axes should be independent: product -> economic domain -> combined exposure/protection -> component -> price parts; group/customer/legal entity/site/resource; year/month/day/quarter. Select Customer/Actual/Premium/Risk Outcome/GM/Contribution or relevant reporting currency without changing transactions. Fixed-price energy scope and separate variable fees must be distinguishable. Use actual currency amounts as additive data, derive ratios after aggregation. Product graphs are not capability hierarchies.

## Candidate tests and boundaries

Use the deterministic fixture in 20 first. Preserve 12 as earlier experiment regression where appropriate.
- one call-off ID, independent component portfolios and positions, preserved original references and trade history;
- compare covered physical energy, booked value, and interval/month cash flows for all three coarse-shape views, including changed spot paths and actual volume/profiles without changing contracted entitlement;
- changing forecast or actual shape does not mutate prior reference; distinct rehedging causes attributed to Profile Price/Deviation/Volume as appropriate;
- two forecast-delta diagnostic parts sum to total Deviation without creating extra customer charges; known unhedged change is not automatically forecast error;
- each settlement uses only prepared global, local and upstream inputs; changing a higher component cannot change lower settlements;
- no duplicate physical MWh for Sys/EPAD/shape or premium reference; no lost residual at zero net quantity;
- cap and volume scope agree with contractual aggregate, test surplus/shortage, zero actual, zero cap, partial volume coverage and reversal; do not equate fixed share and tolerance cap;
- reconcile market actuals and signed customer settlement, premiums, cost allocation, GM and contribution; do not count counterfactual value as another cash flow;
- verify reporting projections and aggregation do not change underlying customer obligations, or allocate shared cost twice;
- link core capability requirements, information products, component contribution and end-to-end views without confusing structural membership and runtime dependencies.

Still open: exact canonical schema and names; how to reconcile with active older prototype/package P0038; complete B2C lifecycle/reserves/postings; mixed coverage/cohort/currency and hedge scopes; Q-factor methodology; premium basis, profile and cap contract rules; cost attribution across risk accounts; consistent forecasts; priority and investment decisions. Before implementing, inspect code, docs and latest package, conduct consistency review, and write an explicit new requirements package. No code change or change to a real customer agreement is authorized by these memories.
