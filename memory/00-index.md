# Memory index

This memory folder stores durable, sanitized project understanding for AI and Codex sessions.

Read order is defined in `memory/bootstrap-manifest.json`.

Current durable memory set:

- `01-project-overview.md` — scope and purpose of the hedging model.
- `02-design-principles.md` — architectural and modeling principles.
- `03-component-model.md` — canonical component vocabulary and boundaries.
- `04-domain-architecture.md` — three representation layers, legacy evolution and product philosophy.
- `05-b2b-product-components.md` — detailed current B2B component design: Sys/EPAD, Profile Risk, Volume Risk, flat pricing and virtual products.
- `06-risk-journal-and-events.md` — event/journal thinking, risk attribution, offer risk and netting.
- `07-settlement-product-migration.md` — settlement, invoicing, PF Flex/PF Andel and component migration behavior.
- `08-open-questions.md` — provisional decisions and unresolved design points.
- `09-modern-classic-market-representations.md` — concrete Modern/Classic/Market naming, canonical-to-projection mapping, Peak/Offpeak projection rules and naming cautions.
- `2026-06-23-canonical-hedging-model-session-summary.md` — older detailed session baseline; useful historical context but newer focused memory files take precedence where they differ.

When bootstrapping a new session, read the focused numbered files before the older historical session summary.

Latest continuation: [2026-09-07-resource-hedging-design-handover.md](2026-09-07-resource-hedging-design-handover.md). Read after the focused files and June baseline. Covers resource-level customer legs, aggregate market legs, rebalancing, ended resources and the next B2C contract-event discussion; no code implementation is implied.

## December 2026 continuation

Read after the earlier snapshots and resource handover. Latest target direction; not a new implementation package.

- [10 — Composable customer economics](10-composable-customer-economics.md): fixed price as an aggregation, component/price hierarchy, economic measures, 15m amounts, currency.
- [11 — Monthly positions and quarterly settlement](11-monthly-positions-quarterly-settlement.md): own transactions, source-leg semantics, bottom-up dependencies and settlement equations.
- [12 — Eight-quarter settlement fixture](12-eight-quarter-settlement-fixture.md): reproducible synthetic workbook v0.2 calendar, trades, formulas, reconciled values and limitations.
- [13 — Physical delivery and imbalance baseline](13-physical-delivery-imbalance-baseline.md): DA/ID/residual accounting, whole-zone reference collective, all-consumption denominator, customer benchmark and performance.
- [14 — Risk premium and portfolio risk appetite](14-risk-premium-and-portfolio-risk-appetite.md): annual downside-frequency target, joint scenarios, risk margin and tail risk.
- [15 — Component profit centers and business model](15-component-profit-centers-and-business-model.md): component contribution after production costs, value creation and customer acquisition as enabling capability.

The December target direction supersedes older conceptual choices where explicitly stated, but does not automatically amend implementation requirements. In particular P0038 and older docs treat Modern as a derived view; 09/11 record the later target of Modern and Market as source legs with Classic as projection. Reconcile with the prototype through an explicit package before changing code.

## Latest continuation: capability graph and value-normalised risk accounts (December 6, 2026)

- [16 — Strategy, value creation and portfolio growth](16-strategy-value-creation-and-portfolio-growth.md): distinguish earning ability from market share, sales attribution from economic origin, and illustrate profit leverage.
- [17 — Core/macro capabilities and synergies](17-core-macro-capabilities-and-synergies.md): stable core identities, macro = group, stakeholder maps, end-to-end flows, value and production relations, forecasting example.
- [18 — Value-normalised risk accounts and customer views](18-value-normalised-risk-accounts-and-customer-views.md): economic responsibility boundaries, latest component chain, Classic / Market Aligned / Value Normalised, source legs and cash-flow equivalence.
- [19 — Profile price, deviation and risk lifecycle](19-profile-price-deviation-and-risk-lifecycle.md): contracted Peak, detailed fixed-reference price shape, separately priced consumption shape risk, original/latest/last hedged/actual, forecast revision and residual, Q-delta attribution.
- [20 — Four-month parallel-universe fixture](20-four-month-parallel-universe-risk-account-fixture.md): eight quarters per month, exact view equivalence, signed settlement and P&L, yearly product evolution and residual reversal. New controlled fixture, not a changed workbook.
- [21 — Integrated design handover and demo](21-integrated-design-handover-and-demo.md): three interconnected workstreams, explicit supersession map, B2C journal connection, demo/test goals and remaining decisions.

Important: the latest target names distinguish Market Aligned (former Modern customer presentation) from the actual Market source leg. Value Normalised is the conceptual customer source; Classic and Market Aligned are projections. Latest Peak means fixed agreed coarse shape, not actual band share; Profile is separated into Price and Deviation. Read 18–21 after 09/11/12; do not silently apply old fixture logic or rename code. Older memories are retained as historical design/implementation context.
