# One capability model, multiple business perspectives

## Scope

Sanitized target metamodel for business architecture. This captures the capability discussion and architecture-proposal document developed alongside the hedging work. It is not a mandated enterprise standard. Names, groups and relationship examples are working vocabulary, not a finalized capability catalogue.

## Core Capability

A core capability is the smallest meaningful unit of business development at which we can identify:
- an independently understandable business purpose;
- an identifiable outcome (often information or a decision);
- customer or business value that it creates OR enables;
- specific business requirements and potential to improve or assess maturity;
- relevant inputs, outputs, dependencies and synergies.

Value may be direct or indirect: customer value, GM, lower risk or cost, enabled revenue, another capability, quality or compliance. Do not require a separate monetary result for every core capability; artificial attribution would double count joint value.

A calculation step, API operation, algorithm, application or team is not automatically a capability. Profile Risk Settlement is a business capability; multiplying volume by price is a calculation used to realize it. A broader capability to deliver profitable profile protection may be a macro capability. Core granularity is roughly L3–L4 in many conventional maps, but depth is NOT an intrinsic property. The same capability can occur at L2, L3 or L4 in different views.

Keep stable identity and semantic definition independent of hierarchy, organization and product. Potential metadata: ID, name, purpose, outcome, value contribution, input/output information products, scope, dependencies, requirements, maturity, ownership, realization, cost. Owner and maturity may be contextual (different implementations/geographies); decide the metamodel rather than duplicating identities solely for an organizational change.

## Macro Capability = Capability Group

The user explicitly simplified the model: a macro capability and a capability grouping are the same concept. A macro capability is a purpose-specific, reusable composition of core capabilities and/or other macro capabilities. A core capability may belong to multiple macros simultaneously; macros can be nested and reused. Composition should not contain itself recursively.

Do NOT invent a mandatory additional Capability Group layer between Core and Macro. A stage in a flow is a contextual occurrence of a macro/group, not a third kind of core business capability.

Illustrative example: Profile Risk Settlement / calculation of the economic invoice basis for profile risk contributes to three macros:
- Profile Risk service delivery (product/component perspective).
- Billing / creation of invoice basis (functional perspective).
- Business Performance / economic follow-up (management perspective).

Same core identity and calculation result, not three separate calculations. Distinguish membership/contribution from a downstream capability consuming a produced information product. Customer Invoice Generation still has its own purpose and can consume settlement. Do not assume one capability's output alone covers all market costs and risk reporting.

## Multiple stakeholder views

Standardize stable core identities, definitions, terminology and semantic relationships where genuinely shared; do not require one universal hierarchy that is detached from the needs of the actual business. Allow business-specific core capabilities and local specializations where justified. Align or map equivalences rather than generalizing away a distinctive business need.

A global capability map, product-component map, functional map, risk-management map, investment map, organizational map and digital architecture can all be projections/compositions of the same underlying graph. Macro groups and their view-specific nesting are not the sole source of truth. L1/L2/L3 labels belong to the view. Multiple parents are valid. Avoid duplicating requirements, investment, costs or realized value when a capability appears in several views.

Example: Consumption Forecasting can appear in a physical-delivery macro, the Collective Imbalance production view, an enterprise forecasting grouping and a risk-mitigation view. Whether forecasting needs are identical or separate is an explicit design question, not decided by matching names.

## End-to-end flows

First group core capabilities into macros by business context (asset/resource, site, customer-facing portfolio, market-facing portfolio, market access, etc.). Then connect the macros into ordered, context-specific flows. A higher-level Product/Service Delivery macro can be described through several named flows, e.g. Asset2Market, Meter2Cash, Contract2Hedge.

Asset2Market illustrative sequence:
Asset -> Site -> Customer Portfolio -> Market Portfolio -> Market Access.
- Asset: asset-level forecasting, flexibility envelope/cost calculation, control.
- Site: site optimization, grid/site constraints, local aggregation.
- Customer portfolio: mandate management, aggregation and customer-portfolio optimization.
- Market portfolio: netting, market optimization and bid preparation.
- Market access: bid submission, activation and market commitments.

Meter2Cash may reuse Asset and Site contexts but select different relevant capabilities, including metering and billing. A group can be reused where membership really matches; if scope differs, use an explicit contextual selection or different macro rather than pretending the compositions are identical. A named flow can have branching, joins, feedback, data handoffs and order. Membership alone does not define the flow. A transition in one flow does not imply the same order in every flow.

A simple explanatory example: a legacy spot delivery may have separate Meter2Cash and aggregate-metering-to-market settlement paths, while a future resource/site model can share early data preparation and branch into customer billing and market settlement. Same catalogue where business purposes are equivalent, but different realizations and paths. This is illustrative, not a statement of a particular company's architecture.

Possible demo detail control: flow name -> macro stages -> core capabilities -> information products/handoffs. The wider aim is a business graph from which business descriptions can be generated, not manually maintaining independent diagrams with conflicting facts.

## Relations: distinguish composition, production and synergies

Working relationship types (names/directions to be finalized):
| Relation | Semantics |
|---|---|
| Contains / ComposedOf | Macro includes a core or another macro; not a runtime dependency. |
| DescribedBy | A macro or business area is explained by a named flow or view. |
| FlowsTo / ParticipatesIn | Contextual ordered link or participation in a particular flow. |
| Uses | Product component uses a capability; many-to-many. |
| Produces / Consumes | Capability produces/consumes an information product. |
| RealizedBy | Capability is realized by people, process, information, algorithms or digital components. |
| DependsOn | A cannot fulfill its defined business purpose without B (direction A needs B). |
| Enhances / EnhancedBy | B improves A's quality, output or value; A can still fulfill its basic purpose without B. Define direction explicitly. |
| Complements | A and B together create additional value beyond the separate alternatives (testable hypothesis, not a guaranteed effect). |
| SharesEnablersWith | Distinct capabilities may share data, models, technology, infrastructure or skills, reducing development/operating costs. |
| EquivalentTo | Candidate same underlying capability/semantic identity; validate before merging. |
| CompetesWith | Capabilities compete for a scarce resource or opportunity; coordinate allocation. |

These relations can coexist and need contextual scope, evidence, direction and lifecycle. Do not mistake a flow order for a necessary business dependency, or a proposed technical reuse for proven equivalence. Dependencies in an economic calculation should still be acyclic/lower-to-higher; business feedback processes can be cyclic across time with explicit state/versioning.

## Forecasting example: three design alternatives

Consider DA consumption forecasting and profile-risk forecasting.
1. Same core capability: a reconciled/common forecast basis supports different projections/aggregations. Useful if definitions, overlapping horizons, constraints and quality requirements really permit sharing one canonical information product.
2. Distinct capabilities, related realization: share measurement/weather inputs, modelling libraries, ML platform, skills and infrastructure, while keeping different output semantics. Short-term DA quarter forecasts and long-term statistical shape/risk forecasts may require different models/horizons even with common source data. Reconcile overlapping quantities where meaningful; don't force identical forecasts.
3. Distinct capabilities and realizations: no relevant production synergy identified. Other functional/value relationships might still exist.

Value synergies improve customer value, earning potential, mitigation or attractiveness; production synergies reduce development/cost-to-serve. Example of competition: a battery's available flexibility can mitigate imbalance or serve ancillary markets, and both cannot claim the same scarce capacity without a valid joint plan. Joint optimization can improve overall value.

Synthetic annualized comparison: independently created GM 20, costs 9 -> contribution 11; coordinated GM 23, costs 7 -> contribution 16. Incremental value 3, production savings 2, total contribution uplift 5 (~45.45%). Illustrative only. Use consistent scopes, constraints and counterfactual, account for shared costs and interaction effects once.

## Collective Imbalance as concrete component

Baseline Calculation is itself a core production/pricing capability within the component's macro view: it produces the reproducible baseline used as customer settlement reference. Distinguish Baseline Calculation (ability) from Baseline (reference production configuration and/or resulting information product).
Other capability candidates: segmentation, consumption forecasting, weather forecasting, price-response forecasting, netting, ID optimization, flex optimization, settlement, performance analysis. Baseline uses competent standard forecasting; actual production may use more sophisticated capabilities. See 13 for the whole-zone benchmark.

Useful illustrative grouping within any product component: Pricing (incl. reference calculation), Production/mitigation, Settlement, Performance management. These are macros/perspectives, not necessarily exclusive departments. One forecasting capability may support imbalance, volume and flexibility; shared cost needs a transparent allocation or separate reporting.

## Architecture principle

Standardise the building blocks, not necessarily the way they are organised.
The capability model should support (1) composition — what we can do, (2) flow — how capabilities produce an outcome, and (3) synergy — how combinations can increase total value or reduce costs. Requirements and investments can reference stable core identities; product components own economic results; digital components realize capabilities. This is a proposed shared metamodel, with precise catalogue and governance still open.
