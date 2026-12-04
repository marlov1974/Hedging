# Modern / Classic / Market representation memory

This note preserves the concrete naming and mapping discussion around `modern.*`, `classic.*` and market-facing representations. It complements the broader three-layer architecture in `memory/04-domain-architecture.md` and the B2B component rules in `memory/05-b2b-product-components.md`.

Status labels:
- **CURRENT DESIGN DECISION**: latest user direction for target design.
- **VERIFIED LEGACY/PROTOTYPE REPOSITORY BEHAVIOR**: present in inspected repository documentation, but may be superseded by newer target-design decisions.
- **OPEN**: requires an explicit future decision before implementation.

## 1. Three representation layers — CURRENT DESIGN DECISION

Always distinguish:

1. **Market representation** — what is sent to market / market-access party.
2. **Modern representation** — the internal/customer-side source representation used for portfolio handling, product changes, follow-up, settlement and invoicing.
3. **Classic representation** — a compatibility/customer projection derived from the source representations where legacy Peak/Offpeak semantics are required.

The latest design direction is therefore:

```text
Modern = source
Market = source
Classic = projection
```

Classic must not become an independent economic truth.

Market and Modern are different source legs because they represent different obligations:
- Market = aggregate/executable market commitment.
- Modern = customer/resource-side economic commitment.

They are linked by the same call-off / business event but must not be forced into the same shape.

## 2. Two-leg source model — CURRENT DESIGN DECISION

The design should be understood as two source legs:

### Modern leg
The customer/resource-side source representation.

It is needed for:
- customer economics;
- product component ownership;
- portfolio follow-up;
- product migration;
- settlement and invoicing;
- resource/legal-entity attribution;
- q-factor / v-term related business state.

### Market leg
The market-facing source representation.

It is needed for:
- external or market-access execution;
- aggregate hedge commitment;
- market blocks / tradable structures;
- portfolio-level market position.

### Classic
Classic is reconstructed/projected from the source legs, primarily from Modern plus the information needed to preserve the same economics.

Do not create a third independently maintained Classic obligation.

## 3. Modern component naming — CURRENT DESIGN DECISION

The working Modern vocabulary discussed is:

```text
modern.base
modern.peak
```

Where Sys/EPAD decomposition matters, the more precise form can be:

```text
modern.base.sys
modern.base.epad
modern.peak.sys
modern.peak.epad
```

The exact final persisted class names remain subject to implementation design, but the important semantic decision is that Modern is a source representation, not merely a read-only projection.

## 4. Classic projection — CURRENT DESIGN DECISION

The shorthand Classic vocabulary is:

```text
classic.offpeak
classic.peak
```

Classic exists to reproduce legacy customer semantics such as Peak/Offpeak while preserving the economics of the source model.

The projection must preserve total value:

```text
ClassicOffpeakValue + ClassicPeakValue
= source economic value
```

A useful legacy projection rule already documented in the repository is:
- Offpeak anchors to base price;
- Peak receives the residual price required to preserve total value.

That rule can remain useful even if the repository's older assumption that Modern itself is a projection is superseded.

Classic projected prices are presentation/compatibility prices, not independent market transaction prices.

## 5. Market representation — CURRENT DESIGN DECISION

The working shorthand includes:

```text
market.base
```

and, where needed, other market-facing shapes such as peak blocks, profile/base-equivalent trades or synthetic structures.

The Market source must be allowed to represent what is actually executable or committed externally.

Do not infer that every Modern component must have a one-to-one Market transaction.

Examples:
- Volume Risk / V-term may affect customer settlement without a matching external hedge.
- 15m Profile may be represented in Modern as a customer profile-risk component while Market uses extra base-equivalent hedge volume.
- A customer-facing or Modern monthly structure may aggregate into different market blocks.

The exact final `market.*` namespace is still OPEN.

## 6. Relationship to the three-layer architecture — CURRENT DESIGN DECISION

The earlier broad architecture used the labels Market / Internal / Customer.

The more concrete hedging model now refines this:

- **Market source leg** = market-facing economic commitment.
- **Modern source leg** = internal/customer-side economic commitment.
- **Classic** = legacy compatibility projection.

Customer reports can still have multiple views of Modern or Classic. Therefore "customer representation" is not necessarily synonymous with Classic.

This distinction is important:
- Modern may be the source even if the customer sees a simplified Modern view.
- Classic is specifically a derived legacy view.

## 7. Relationship to Peak redesign — CURRENT DESIGN DECISION

Target Peak logic should be simpler than the old Peak/Offpeak contract structure:

- one full monthly forecast volume;
- one customer-specific Peak Q-factor;
- Peak represented as uplift relative to the full base volume;
- Peak Q-factor calculated at contract start and refreshed periodically from historical consumption;
- Peak/Offpeak retained only as Classic projection where required.

This strongly supports Modern as source and Classic as projection.

Longer term, contracts should move toward a common Nordic peak definition rather than preserving country-specific Peak/Offpeak semantics as source data.

## 8. Relationship to 15m Profile — CURRENT DESIGN DECISION

For 15m Profile:

- full monthly volume is covered by the base-price hedge;
- extra profile exposure is `(Q-factor - 1) * monthly volume`, expressed in base-equivalent volume on the market/execution side;
- Modern can represent the customer-side profile component using full monthly volume × Q-term;
- Classic, if needed, is derived.

If 15m Profile exists without Volume Risk, settlement can be understood as PF Flex with 0% volume tolerance: the profiled hedge applies to the covered volume, while all volume deviation remains variable/unhedged.

## 9. Naming caution: Baseload vs Sys/EPAD — CURRENT DESIGN DECISION / OPEN

`Baseload` can conflate:

- **temporal shape**: a flat/base block;
- **price decomposition**: Sys versus EPAD.

Current direction:
- use Sys / EPAD where describing price decomposition;
- use base/peak/block terminology where describing temporal shape or market execution.

Therefore `modern.base` may conceptually contain Sys and EPAD dimensions rather than implying one undifferentiated price component.

## 10. Repository conflict with older prototype documentation — VERIFIED LEGACY/PROTOTYPE REPOSITORY BEHAVIOR

The currently inspected repository docs include an older/prototype rule where:
- canonical rows such as `base.sys`, `base.epad`, `peak.sys`, `peak.epad` are source-of-truth;
- `modern.*` and `classic.*` are both read-only projections.

That behavior is documented in:
- `docs/hedging/modern_projected_model.md`;
- `docs/hedging/canonical_component_model.md`;
- `docs/hedging/classic_projection_price_rules.md`.

The latest user design correction supersedes that assumption for the TARGET MODEL:

```text
TARGET:
Modern = source
Market = source
Classic = projection
```

Do not silently rewrite prototype code or documentation merely from this memory note. When implementation is requested, create an explicit requirement/package to migrate the prototype from the older canonical/projection policy to the new two-source-leg policy.

## 11. Decision discipline for future work

When working from this note:

- treat Modern and Market as the two source representations in target design;
- treat Classic as a projection only;
- keep Modern and Market linked but structurally independent;
- preserve value through all Classic transformations;
- do not double-count Sys/EPAD or allocation/helper rows as physical energy;
- do not assume shorthand names are the final persisted schema names;
- distinguish target design from current prototype behavior;
- update implementation docs/code only through an explicit requirement/change package.
