# Risk, journal and event model

This file preserves the broader risk/accounting design explored before the current B2B component work. It is relevant because product components, execution and settlement must eventually coexist with durable attribution of economic outcomes.

## Core journal idea

A useful mental model is ERP-like:

- **Event** = what happened;
- **Dimensions** = what the event belongs to;
- **Accounts / economic roles** = what type of value or risk movement it represents.

The aim is not necessarily to force the entire implementation into a literal accounting journal, but to preserve the discipline of explicit events, immutable economic facts and multi-dimensional attribution.

Important dimensions discussed:

- Contract;
- Hedging Window;
- Portfolio;
- Delivery Month.

Potential event types include:

- OfferAccepted;
- RegretPassed / cooling-off completed;
- Churn-related events;
- AnnualVolumeForecastChanged;
- QFactorChanged;
- ActualVolumeDeviation;
- contract-start and contract-change events.

## Attribution principle

Risk attribution should follow the **causing event**, not the execution shape.

Example: an `AnnualVolumeForecastChanged` event may require both a base hedge and an additional profile hedge. Even though execution is split into two market components, both economic effects belong to Volume Risk if the volume-forecast change caused them.

Likewise, a `QFactorChanged` event should be attributed to Profile Risk even if execution uses base-equivalent blocks.

This avoids the common error of equating "what instrument was traded" with "what business risk caused the trade".

## Offer risk — earlier baseline

The updated contract purchase and short-cover rules appear under [B2C Offer Risk](#offer-risk) below. The earlier baseline described price risk between the accepted customer price and the actual post-contract hedge.

Baseline mitigation:

- hedge as soon as possible after accepted contract / relevant commitment point.

A pre-contract hedge may be used at Hedging Window level based on expected sales. Its purpose is primarily **volatility reduction**, not increasing expected gross margin.

Pre-contract contribution can be measured against a post-contract-only baseline at aggregate hedging-window level. It should not be artificially allocated to individual contracts unless a robust method exists.

Profile exposure contributes to offer risk when the full hedge requirement includes both base and profile uplift. Example: 100 MWh with Q-factor 1.10 implies 100 MWh base plus 10 MWh profile-equivalent exposure. A price movement therefore affects the full equivalent hedge requirement.

Volume Risk itself does **not** create offer risk; volume-related later adjustments belong to Volume Risk or another explicitly caused risk category.

## Churn and contract-event risk

Earlier work distinguished several churn/event families such as regret/cooling-off, death, insolvency and move. These are useful examples of why business events should remain explicit even if several events ultimately cause similar market actions.

The long-term model should be able to calculate economic outcome by:

- customer/contract;
- risk family;
- event type;
- delivery period;
- portfolio/hedging window;
- market execution component.

Those views should be derivable from the same event/economic facts rather than maintained as parallel bespoke calculations.

## Netting and market execution

Internal component needs should be aggregatable/nettable before orders are sent to market or a market-access party. This reduces unnecessary spread and prevents customer-level transaction structure from forcing inefficient market execution.

Therefore:

- customer transaction != market order;
- internal risk attribution != market instrument;
- market execution can be netted while attribution remains detailed internally.

## B2C continuation, 2026-12-08 to 2026-12-09

### Early Churn Risk

Decision, 2026-12-11. Use two churn risk components with one risk account and portfolio per family. The single-portfolio alternative is superseded. The measures used to assess each component and the allocation of joint hedge results remain open.

| Risk family in the working model | Causes to retain on each event | Exposure window |
|---|---|---|
| Initial contract risk | Withdrawal, failed credit check | First two weeks in this scenario |
| Contract-lifetime risk | Death, relocation, insolvency | Throughout the contract |

The two-week limit concerns eligibility for a new initial-family event. A realised exit within that window can transfer open positions for later delivery months. The two families can be active concurrently. Each realised exit is counted once, with its cause and the remaining affected positions.

Retain each component's expected and realised exits, signed exposures and attributed transactions. The two books can contribute to one hedge decision for compatible delivery periods and price exposures. Applying thresholds or rounding separately before netting may change the external trade.

**Proposed follow-up for discussion**

- Forecast quality by family and cause: compare the forecast recorded at the decision time with realised exits in counts and remaining MWh by delivery period. Include the eligible population and observe multiple completed cohorts. For lifetime risk, compare forecasts and observed exits over the same elapsed horizon.
- Joint portfolio effect: show each signed residual position and their sum at the same time, for the same delivery and price exposure. Opposing residuals reduce the combined open volume. This offset is neither booked profit nor proof that a particular hedge was beneficial.
- Contribution of a component's hedge: replay the same exits and prices with and without that hedge, retaining the family's underlying exits and holding the other hedge fixed. Compare the consolidated residual exposure over time, the result and execution costs. This benchmark answers a different question from whether the exit forecast was accurate.

Directly attribute each exit and its transferred position to its risk family. A rule for assigning internal hedge volumes, prices and joint execution costs to the two books is still to be agreed. Booked results across the two accounts should reconcile to the consolidated result.

Synthetic illustration: 100 equal-volume contracts, each with a 0.5% exit probability over its initial window, have expected exits of 0.5 contract-equivalents. Outcomes of zero or one exit differ from this expectation by half a contract in opposite directions. A sequence of alternating outcomes is an example, not an assumption about the process. Real volume forecasts need the individual exit probabilities and remaining MWh by delivery period. The two books retain separate histories even when their hedge needs result in a single net order.

On a realised early exit, transfer the affected **remaining open positions** from the customer contract to the churn account that owns the exit cause at their open acquisition cost. Keep the original trades and the transfer event traceable. The standalone December experiment distinguished open acquisition cost from cumulative signed transaction value so the transfer carries the open position's cost basis and the previously realised result stays with its original owner. The exact cost-basis calculation and event-to-posting rules still need reconciliation with the canonical journal.

### Offer Risk

The sales forecast's Offer Risk portfolio buys in advance for expected sales in the Hedging Window. At the contract purchase event, the contract buys its entire required quantity internally from that portfolio at the applicable acquisition price. The price here is the contract's internal hedge cost. The rule applies even when the remaining pre-hedged quantity is zero or covers only part of the purchase.

The internal sale reduces the portfolio position by the full quantity. A resulting short position is covered by an additional market purchase for the portfolio. Keep this purchase distinct from the original contract event and preserve the contract's booked quantity and price. The portfolio owns the residual offer risk while short and the price difference on cover. For a matched short quantity, its result on that cover equals the covered MWh multiplied by (internal sale price − market cover price), both prices in currency/MWh.

Example for one delivery month: the portfolio pre-buys 80 MWh at 50 EUR/MWh. Contracts buy 100 MWh internally at 50, leaving the portfolio short 20 MWh. Buying 20 MWh in the market at 55 closes the position. The cover contributes −100 EUR to Offer Risk. The contracts retain an internal acquisition cost of 50 EUR/MWh for all 100 MWh. A cover at 45 would instead contribute +100 EUR.

This 2026-12-11 clarification resolves who buys the shortfall and who owns its price effect. For implementation, the applicable acquisition-price reference must remain available when inventory is exhausted. The costing convention across different purchase prices, the contract event that locks the reference and the treatment of a window with no prior purchases are still open.

This continuation records the design direction recovered from the December discussion and the behaviour reported for a standalone experiment. The full lifecycle, reserve and posting model remains open, as described in [the integrated handover](21-integrated-design-handover-and-demo.md).
