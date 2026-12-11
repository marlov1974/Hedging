# One economic model: value-normalised risk accounts

## Authority and change from earlier memory

Latest target-design direction, not a new implementation package. Based on the continued design discussion and latest detailed risk-account document. Earlier 09 uses Modern to mean a source customer leg, but the latest vocabulary makes a crucial distinction:
- **Value Normalised** (earlier working label Ultramodern / Energy & Risk) = economic source of the customer-side obligations.
- **Market Aligned** (earlier working label Modern / Base & Peak / Volume Layered in the comparison of customer views) = a derived customer view.
- **Classic** = derived Peak/Offpeak view.
- **Market leg** = actual independent market-side commitments/executions. Not synonymous with Market Aligned.

When reading older notes, resolve the meaning of Modern by context. Do not rename persisted schema or change older prototype requirements merely because terminology evolved. P0038 and older docs describe canonical rows and Modern/Classic projections; the new target uses Value Normalised customer source + Market source and both historic views as projections. Existing code remains governed by its active package until explicitly changed. No claim is made that the target is implemented.

## Main business rationale

Reconnect B2B portfolio hedging to the earlier B2C idea of event-attributed risk P&L accounts. The objective is a common economic core for owning, pricing, mitigating and following up risks, that ALSO supports customer products, established reports and accurate billing. Do not optimize the source model for a particular customer report or a particular external trade format.

Each component introduces a distinct economic value, risk exposure or risk limitation without duplicating/redefining another component's economic responsibility. This is value normalisation, not a claim that the risks are statistically independent. In particular a Peak component that carries part of the ground energy volume mixes basic price protection with shape protection. Its P&L cannot then be interpreted as the value of the shape service alone without a further decomposition. The desired core makes that decomposition explicit.

Risk accounts are analytical economic responsibility units (may be account/dimension in common event journal), not necessarily statutory GL accounts or organizational units. Product components are customer service/contractual units; risk-account and component concepts align where useful but are not necessarily one-to-one (offer/churn/internal lifecycle risks may not be independently purchasable; detailed performance measures are not additional products). See 16 for strategic rationale.

## Energy and risk chain

| Component | Distinct economic responsibility |
|---|---|
| DayAhead / Spot | Physical energy / customer DA area-price reference. A*area DA for an ordinary spot reference; actual market purchase can include ID and balancing. |
| Sys | System-price variation on agreed volume. |
| EPAD | Geographic price variation: area price minus system price; reflects among other things transfer constraints, but is NOT a grid/transfer fee; differential can be signed. |
| Peak | Price shape risk of the CONTRACTED coarse Peak/Offpeak profile. Does not cover changes in customer peak share. |
| Profile Price | Incremental price shape risk of a defined detailed 15m reference profile beyond Peak. |
| Profile Deviation | Consumption shape change from the original profile, with total protected month volume held constant. Own explicit risk premium. |
| Volume | Change in total consumption volume at the agreed price basis; V-term risk premium. |
| Volume Cap | Limits Volume's risk transfer, returns part of the risk to customer to make lower risk pricing possible. |
| Discounting (Swedish: diskontering) | Exchanges the agreed schedule of monthly hedge prices for one unit price over the contract term on the covered volume. The retailer can source this service and charge its own additional premium. |
| Currency | Separate FX exposure and economic adjustment, with display currency independent. |
| Collective Imbalance | Baseline-based customer service charge and actual balancing performance. Separate hedge of the baseline charge for fixed-price offers. |

Other distinct components/price components (fees, environment, flexibility, intraday etc.) remain as in 10 and 13. Sys and EPAD are independent price dimensions, not two physical volumes. Both may be traded separately; design of subsequent protection for mismatched scope remains open. Peak and detailed profile services are not split into customer Sys/EPAD subproducts merely because market hedges may be decomposed. Peak and Profile Price may themselves retain price-basis/hedge detail for traceability. Names are conceptual, exact storage codes OPEN.

This refines 11–12: Peak in that workbook used actual band share; latest target Peak uses the profile agreed at the time of customer commitment. Earlier Profile is now split into Profile Price and Profile Deviation; old fixture remains a historical experiment, not the new specification. Profile Price building on Peak is the proposed standard chain, so it has a stable residual responsibility. If Peak is absent, whether to prohibit that combination or establish an equivalent underlying reference state remains a product decision; do not silently make Profile Price cover the full earlier risk. Full profile protection may be commercially bundled without the customer seeing separate components or doing several call-offs.

## Virtual baseload derivatives in the risk-appetite demo

The example offers monthly system and area-differential baseload derivatives for January through June. For July through December the available standard delivery contracts are Q3 and Q4. At the System and Area stages the customer can choose virtual monthly derivatives for those last six months. Spot uses no derivative. From Peak through full volume protection the demo requires monthly access, so the virtual-derivative option is selected and locked. Returning to System or Area restores the customer's last voluntary choice. This availability schedule and lock are rules of the demo.

Without virtual monthly access, each quarter is modelled as a flat baseload block sized to the total forecast energy in that quarter. Its monthly allocations are proportional to delivery hours. System and area-differential quotes are separate; for this synthetic example each quarter quote is the delivery-hour-weighted average of the corresponding monthly quotes. An allocation inherits the quarter quote and can differ from the customer's monthly reference volume. With virtual monthly access each month can instead be sized and priced separately. Discounting independently changes the unit price on the selected derivative coverage. It preserves the instrument's volume shape.

## Contract-term price equalisation (diskontering)

The monthly hedges retain their own booked prices. A customer can have full protection against profile and volume changes within each month and still face a different predetermined price in each month. Discounting transfers that remaining month-to-month price difference on a specified volume. It can also be defined on an agreed reference volume if the offer leaves actual usage deviations with the customer.

Discounting is an independent on/off option on the provider's derivative curve. Select it independently of the level of system, area, shape or volume protection. Off uses the booked monthly derivative prices. On uses the provider's quoted level price on the selected derivative coverage and adds the retail premium once on that eligible volume. The level quote plus premium can be slightly higher on the agreed contract profile while lowering the winter unit price and raising the summer unit price. With no derivative coverage the option has no settlement or premium. Spot-priced residual consumption still follows the corresponding interval price. Full volume protection can therefore be monthly fixed or term fixed depending on this option.

Separate the original monthly price schedule, the provider's quoted level price and covered volume terms, and the extra retail premium. The quoted level price is an input at commitment. A forecast-weighted average may be a useful comparison, but does not establish the provider's quote. Keep the quote linked to the contract term and the price components it replaces.

On matched terms, let the monthly booked price be M, the provider's level price F, the retailer's additional unit premium R and the eligible quantity Q. In the customer's monthly charge, add Q × (F − M) and Q × R to the already booked amount. The resulting price on that quantity is F + R. Volume and the existing monthly hedge trades are preserved. Reconcile the provider-side settlement separately. With identical prices, volumes and terms on both legs, the component earns Q × R before other costs. Differences in covered volume, early exit or settlement terms can leave a residual. Allocation of that residual and the provider's actual coverage remain to be specified.

## Three views of the same contractual shape

Generic illustration of a two-band portfolio hedge. Fixed agreed 1 MW offpeak, 2 MW peak (i.e. 1 MW ground plus 1 MW peak increment). This is NOT a customer who has identical 1 MW total in both bands; the latter has no peak uplift. Synthetic month has 1h Peak and 1h Offpeak. 3 MWh total.

- Classic: 1 MWh Offpeak + 2 MWh Peak.
- Market Aligned: flat Base 1 MW for all 2h = 2 MWh; incremental Peak +1 MW for peak hour = 1 MWh.
- Value Normalised: flat Base 1.5 MW for all 2h = 3 MWh; Peak adjustment -0.5 MW in Offpeak and +0.5 MW in Peak = -0.5 and +0.5 MWh, net zero energy. Peak owns only incremental profile economics; a 3 MWh premium reference is not additional energy.

General shape for constant powers x_off, x_peak and hours H_off,H_peak: V=x_off*H_off+x_peak*H_peak; Market Aligned base=x_off, peak_increment=x_peak-x_off (can be negative); Value Normalised base=V/(H_off+H_peak), shape deltas x_band-base, net MWh zero. Retain agreed band allocation/shape and calendar. A price-derived Q-factor alone does not determine physical band allocation. Never count allocation rows or Sys/EPAD price dimensions as additional energy.

Market Aligned is a legitimate market-oriented representation, Classic a familiar customer-oriented representation; neither is dismissed. No unverified assertions about competitors' commercial implementations. Value Normalised is value-oriented. The external market leg can still use actual listed blocks or suitable equivalents.

### Projection proof, not just equal nominal trade value

Same agreed 3 MWh and booked value 180 EUR:
Classic Offpeak 1*50=50, Peak 2*65=130.
Market Aligned Base 2*50=100, Peak 1*80=80.
Value Normalised Sys 3*40=120, EPAD 3*10=30, Peak premium/reference 3*10=30.

For exactly equivalent contract cash flows, preserve covered volume H_t and booked value B_t under the same applicable price reference in each interval: E_customer,t = A_t*p_t + B_t - H_t*p_t (underlying simplified spot). For the illustrative classic contract, allocate the Peak premium 30 across the four peak intervals (7.5 each) and none to offpeak; with base price 50, B_t=50*k_t+premium_t, where k_t is contracted peak/offpeak MWh. Offpeak booked 12.5 and peak booked 32.5 EUR/interval. All three views then reconcile for ANY spot path and even when actual consumption differs, as long as contractual coverage and index are unchanged. Equality of only monthly trade value is insufficient. A different premium allocation or a shift from fixed agreed shape to actual-profile protection is a different cash-flow/time or risk policy, not just presentation. See exact fixture 20. For mixed dimensions/currencies and multiple call-offs use the relevant scope/indices and match tranches; do not apply homogeneous example blindly.

## Source transactions and lifecycle

One call-off can create multiple component transactions, linked by common event/ID. Each component has its own local monthly portfolio, volume, value, terms, reference versions and position. Modern in earlier source discussions corresponds to Value Normalised here. B2B call-off and B2C contract events may share the same underlying transaction/event model. Customer-side state may live per resource; market-side compatible needs are aggregated/netted but retain links to event/risk owner and allocations. Market trades can serve different risk accounts while having identical execution instruments.

Never rewrite previous trades when forecast/parameter changes; new customer changes or internal mitigation generate new facts. Reverse removed component at current price where that rule was agreed for V-term; preserve nonzero economic residual even if net volume is zero. Keep reference volumes distinct from physical energy and execution equivalent volumes. Distinguish original reference from updated forecasts and from hedged state.

## Settlement architecture and P&L

Global data: prices (system, differential, area), actuals, calendar and relevant versioned forecast data. Local: component's own trades, position, premium, terms and residual. Inherited: upstream's computed coverage, shape, booked value, scope. A component copies data into local input contract, performs local calculations only and emits prepared outputs. No downstream component reads upstream raw transactions or recalculates hidden upstream logic; no lower settlement depends on the presence of higher protection.

Canonical working grain: monthly financial positions on both source legs; 15m physical actuals and 15m economic amount series. Source market blocks retained; no need to store synthetic 15m trades just to obtain 15m settlement. Use a matched coverage bridge for Sys+EPAD, then Peak -> Profile Price -> Profile Deviation -> Volume -> Cap. A bridge does not add a separate charge. Settlement outputs are additive signed amounts. Exact per-interval booked value redistribution is explicit in 20, which refines the earlier formula in 11 to permit reallocation while leaving prior outputs unchanged.

Use consistent scope, currency, period and sign: positive Settled = customer charge; positive Actual = supplier cost, hedge receipts negative Actual; Premium = own explicit charge. Customer amount = Settled + Premium; Risk Outcome = Settled - Actual; GM = Risk Outcome + Premium; Contribution = GM - attributable service production cost not already included in Actual. Distinguish gross shape deviation exposure, mitigation, residual risk and risk result. Actual may include market hedge outcomes; if costs are internally reallocated between accounts use balanced entries and eliminate on aggregation. A forecast counterfactual is not a second cash flow.

## Pedagogical proposal and proof goals

Lead with the need for risk ownership and profitable service production, not a new report schema. Show that the same core supports (1) separate risk pricing, mitigation, account P&L and costs, (2) aggregate market execution retaining risk cause, (3) product composition/migration, (4) established customer visualizations, (5) exact settlement and billing. Use Classic/Market Aligned positively as projections, not inferior products. A customer starting with flat base protection already has all base volume; adding Peak does not require rewriting that base. A fixed price is a composition of energy and risk services, not another settlement engine. Customer reports can combine premiums, e.g. one Q-term, and vary their detail. See 20 for the common teaching calendar and 21 for continuation checks.

Open: scope of unequal coverage, new/legacy contract entitlement, explicit quote and buyout semantics, normalization with multiple cohorts, market allocation, exact calendar and currency basis, accounting/tax/regulatory treatment. No implementation authorized by this note.
