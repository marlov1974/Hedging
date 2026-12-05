# Monthly component portfolios and quarterly settlement — target design

## Direction and ownership

Every financial product component owns its own call-offs/transactions, local portfolio and position calculation. One customer/advisor action can create linked component transactions; do not confuse common call-off identity with a single combined position. B2B call-offs and B2C contract events can share the underlying model. User reconsidered the need for synthetic quarter-resolution derivatives: preferred working direction is monthly Modern customer transactions/positions and monthly Market transactions/positions, with 15-minute physical data and economic settlement outputs. No need to persist artificial 15-minute financial trades just to obtain quarterly settlement. Retain original market blocks where required. A delivery month, price dimension, resource, and historical event/parameter version must be explicit.

Modern source is at resource/customer-side granularity; Market aggregates compatible hedging commitments. Classic is a projection. The latest target semantics conflict with P0038's older foundation/projection wording; resolve through a new requirement package before code changes.

Sys and EPAD are independently purchasable at the base level. Working direction: do not split the customer-side Peak/Profile services into Sys and EPAD products; the market execution may still decompose them. Candidate codes: modern.base.sys, modern.base.epad, modern.peak, modern.profile, modern.volume, modern.volume.cap. These are working names, not implementation instructions. If only Sys or only EPAD is protected, define scope of subsequent shape protection explicitly. Do not add two price-dimension MWh quantities as physical energy.

## Dependencies: lower to higher only

User's key architectural requirement: bottom-up dependencies acceptable, top-down dependencies undesirable. A component never changes its own settlement because another component above it exists. Each computes:
- LocalPosition from its own transaction history (signed volume and value, premium/terms, residual).
- AccumulatedPosition / CoveredPosition as appropriate: protected volume, protected booked amount, scope and shape, derived price and other ready-to-use outputs.
- SettlementSeries: its own signed economic contribution, with premium and risk adjustment independently inspectable.

Shared inputs: actual consumption, area/system prices and area differential, time/calendar, period statistics, and relevant forecast versions. Each component copies the required global inputs, own monthly position and upstream outputs into its own input block. Every calculation then uses only its local block. Source component prepares downstream outputs, rather than forcing each consumer to reconstruct them from raw transactions. No reads of other components' raw trades. Cross-row calculations within one block (e.g. monthly sums) are valid. A graph may skip absent components or pass the upstream state through an inactive block. Sys and EPAD independently use global prices. A non-billing Base bridge combines matched price-dimension coverage. Peak builds on Base, Profile on Base or Base+Peak, Volume on accumulated lower coverage, Cap on Volume. A single scalar CoveredPosition does NOT suffice for differing component coverages, currencies, tranches or partially protected price dimensions; coverage scope and potentially multiple subpositions remain open.

## Candidate mathematical model (prototype case, not universal contract law)

For interval t let a = actual MWh, p = area DA price, s = system price, e = p-s. Assume full equal Sys/EPAD coverage where upper protections are active; no intraday or imbalance in this energy-only example. Global time share u = interval hours / period hours. For a component with monthly signed transactions q_j at price k_j:
Q = sum(q_j); L = sum(q_j*k_j); K = L/Q if Q nonzero; residual R = L if Q=0 (price undefined in domain; demo may use guarded zero).
A reversal is a new transaction at agreed current price, not deletion or rewriting. Preserve any nonzero value at zero volume. In the demo residual R is allocated as R*u and excluded from active protected price; exact commercial allocation is open.

DayAhead (simplified customer Spot) = a*p.
Sys settlement = L_sys*u - Q_sys*u*s.
EPAD settlement = L_epad*u - Q_epad*u*e.
For equal positive base coverage: H = Q_sys*u, B = (L_sys+L_epad)*u, inherited P = sum(B)/sum(H). This bridge has no independent settlement.

For active Peak or Profile: choose target protected volume H' = component's own monthly reference volume * target shape share. Inactive: H'=H. Peak uses actual share of energy within each calendar band spread by hours within that band; Profile uses actual quarter's share of monthly consumption. These are deliberately provisional demo rules, not forecasts locked at trade. If monthly consumption is zero, demo falls back to time share. Then:
dH = H'-H
risk settlement = dH*(P-p)
premium = H'*own premium rate if active, else 0
own total = risk settlement + premium + R*u
B' = B + dH*P + premium
P' = sum(B')/sum(H')
Export H', B', P' and normalized covered shape as needed.

For active Volume (full volume-risk transfer before cap), H'=actual monthly volume * inherited normalized covered shape; inactive H'=H. Same dH*(P-p) settlement, plus H'*V-term and separate residual. This is why Volume needs the lower accumulated price (not its own V-term alone). With full Profile the inherited shape is actual share; if Profile absent, Volume follows the inherited shape, not necessarily actual quarter by quarter. Export monthly protected volume, shape and price. Cap must NOT feed back into Volume.

For active VolumeCap with own reference Qcap and tolerance c:
lower=Qcap*(1-c); upper=Qcap*(1+c)
target month = max(lower,min(inherited protected month,upper))
H' = target month * inherited protected shape
cap settlement = (H'-H)*(P-p)
B'=B+(H'-H)*P
No cap premium in the demo; inactive Cap passes through. Cap may undo part of the total price incl. earlier premiums on out-of-band volume. That is a demo commercial assumption; validate premium base, lower-bound/underconsumption and zero actual treatment. Cap is evaluated at contractual aggregate scope, typically month/customer portfolio, then allocated; resource-level detail does not imply a cap per resource. Profile without volume risk conceptually corresponds to 0% volume tolerance (not an instruction to create an active cap row without Volume in the current workbook).

General identity for a single homogeneous covered exposure:
E_i = (B_i - B_(i-1)) - p*(H_i-H_(i-1)) + separate residual_i.
The sum telescopes. With final actual-shape covered volume H_final and booked B_final, total = a*p + B_final - H_final*p + applicable residuals. When full profile & volume protect all actual consumption, H_final=a and booked B_final=a*fixed price. With cap and proportional allocation, covered amount is fixed-priced; uncovered or surplus volume uses spot reference. Distinguish cash-flow preservation from nominal volume/value preservation when projecting Classic. Sys/EPAD have separate reference indices; generalized telescoping requires common scope/price index and must not hide unmatched dimensions. Preserve original monthly market trades; extra profile market hedge may use (Q-factor-1)*reference MWh as base-equivalent volume, not customer shape adjustment MWh.

## Open points to resolve before production

Unequal component coverage and partial unwinds; net short positions; multi-tranche matching; whether Peak protection should use actual band proportions or trade-time forecast; how fixed profile & peak premiums combine or substitute commercially; whether each premium is on reference, actual or cap-protected volume; volume share versus tolerance-band semantics; legal and tax treatment; residual lifetime/allocation; zero denominator; leap/DST calendar; forecast revisions and corrected measurements; separate underlying spot/physical delivery accounting; market-side hedge and cost allocation; Classic projection preserving settlement with different indices. No new code package is authorized by this note.
