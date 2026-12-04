# Modern / Classic / Market representation memory

This note preserves the concrete naming and mapping discussion around `modern.*`, `classic.*` and market-facing representations. It complements the broader three-layer architecture in `memory/04-domain-architecture.md` and the B2B component rules in `memory/05-b2b-product-components.md`.

Status labels:
- **VERIFIED IN REPOSITORY**: explicitly present in inspected model documentation.
- **CURRENT DESIGN DIRECTION**: established in the design discussion, but not necessarily the final persisted schema.
- **OPEN**: requires an explicit future decision before implementation.

## 1. Three representation layers — CURRENT DESIGN DIRECTION

Always distinguish:

1. **Market representation** — what is sent to market / market-access party.
2. **Internal representation** — the economic/operational truth needed for portfolio management, product changes, follow-up, settlement and invoicing.
3. **Customer representation** — what the customer sees in transactions, reports, offers and invoices.

These layers must be connected by explicit mappings but must not be forced to use the same component names or shapes.

A recurring source of legacy complexity has been treating the customer-facing Peak/Offpeak view as if it were the internal economic truth.

## 2. Modern customer projection — VERIFIED IN REPOSITORY

The inspected projected-model specification defines these exact Modern projected component names:

```text
modern.base.sys
modern.base.epad
modern.peak.sys
modern.peak.epad
```

Modern is a projection/read model from canonical component rows. It is not currently defined as the persisted source-of-truth component vocabulary.

Repository rule:

```text
canonical_value = base_value + peak_value
projected_value = modern_base_value + modern_peak_value
```

Modern base price is carried from the canonical base component by dimension. Modern peak price is residual so total canonical value is preserved after projection.

Negative Modern Peak MW is valid where required to preserve the economics.

## 3. Canonical component rows — VERIFIED IN REPOSITORY

The inspected canonical model currently uses:

```text
allocation.peak.sys
allocation.peak.epad
base.sys
base.epad
peak.sys
peak.epad
```

The canonical base rows represent the flat monthly hedge. The canonical peak rows represent the positive or negative peak component relative to that flat base.

Conceptually:

```text
base_mw = forecast_mwh * hedge_pct / total_h
allocation_peak_mw = forecast_mwh * hedge_pct * peak_pct / peak_h
peak_mw = allocation_peak_mw - base_mw
```

The split `allocation.peak.sys` and `allocation.peak.epad` rows are allocation/helper rows. They use peak-hour basis, normally carry the same MW, have zero price and do not create extra physical customer volume. They must not be double-counted.

Deprecated historical aliases include:

```text
peak.modern.sys -> peak.sys
peak.modern.epad -> peak.epad
peak.premium.sys -> peak.sys
peak.premium.epad -> peak.epad
```

## 4. Classic projection — VERIFIED IN REPOSITORY

Classic is a derived customer view, not a third independent economic obligation.

It presents the canonical economics as Peak and Offpeak rows.

The repository rule anchors Offpeak to canonical base price and gives Peak the residual price required to preserve total value:

```text
ClassicOffpeakPrice = CanonicalBasePrice

ClassicPeakPrice =
  (CanonicalTotalValue
   - ClassicOffpeakMWh * ClassicOffpeakPrice)
  / ClassicPeakMWh
```

Therefore:

```text
ClassicOffpeakValue + ClassicPeakValue
= CanonicalTotalValue
```

Classic projected prices are presentation prices, not original market transaction prices.

## 5. Short-form naming discussed in chat — CURRENT DESIGN DIRECTION

During design discussion we used the shorthand:

```text
modern.base
modern.peak
classic.offpeak
classic.peak
market.base
```

This shorthand is useful for reasoning about the layers, but it must not be mistaken for the exact persisted component schema.

Where Sys/EPAD decomposition matters, the more precise Modern form is:

```text
modern.base.sys
modern.base.epad
modern.peak.sys
modern.peak.epad
```

The shorthand `modern.base` / `modern.peak` can therefore be understood as conceptual groupings over the Sys and EPAD dimensions unless/until a later design explicitly changes the persisted model.

## 6. Market representation — CURRENT DESIGN DIRECTION / OPEN

The market side should be allowed to use the structure needed for executable hedging: base blocks, peak blocks, profile/base-equivalent trades, synthetic products or other market-access forms.

The shorthand `market.base` was used in discussion to emphasize that the market representation is separate from the customer-facing Modern or Classic representations.

However, no inspected repository specification establishes a final exact `market.*` component namespace. Treat `market.base` as a conceptual label until an explicit market component catalog is approved.

Do not infer that every customer component must have a one-to-one market transaction.

Examples:
- Volume Risk / V-term may affect settlement without having a matching external hedge.
- 15m Profile may be shown to the customer as full monthly volume × Q-term while internally/externally the uplift is represented in base-equivalent hedge volume.

## 7. Relationship to the Peak redesign — CURRENT DESIGN DIRECTION

The target business direction discussed later is simpler than the old Peak/Offpeak contract structure:

- store one full monthly forecast volume;
- use a customer-specific Peak Q-factor;
- derive Peak as an uplift relative to the full base volume;
- calculate/recalculate the Peak Q-factor from historical consumption at contract start and periodically thereafter;
- retain Peak/Offpeak only as a legacy/customer projection where needed.

This is consistent with the separation between canonical/internal economics and Classic customer presentation.

The long-term intention is to move away from country-specific Peak/Offpeak semantics toward a more common Nordic peak definition, while preserving legacy projections during transition.

## 8. Relationship to 15m Profile — CURRENT DESIGN DIRECTION

For 15m Profile:

- full monthly volume is covered by the base-price hedge;
- extra profile exposure is `(Q-factor - 1) * monthly volume`, expressed in base-equivalent volume;
- customer representation can remain `monthly volume × Q-term`.

This is a canonical example of why market/internal/customer representations should not be forced to look identical.

If 15m Profile is sold without Volume Risk, settlement can be understood as PF Flex with 0% volume tolerance: the profiled hedge applies to the covered volume, while all volume deviation remains variable/unhedged.

## 9. Naming caution: Baseload vs Sys/EPAD — CURRENT DESIGN DIRECTION / OPEN

The word `Baseload` has been useful but can conflate two different dimensions:

- **temporal shape**: a flat/base block;
- **price decomposition**: Sys versus EPAD.

Current direction is therefore:

- use Sys / EPAD where describing the internal price-hedge decomposition;
- use base/peak/block terminology where describing temporal shape or market execution.

Do not prematurely collapse these dimensions into a single component name.

## 10. Decision discipline for future work

When working from this note:

- treat the canonical component files as authoritative for the current prototype semantics;
- use Modern and Classic as projections unless a later explicit package changes that;
- keep the three representation layers separate;
- preserve value through transformations;
- do not double-count Sys/EPAD or allocation rows as physical energy;
- do not assume shorthand names such as `modern.base` or `market.base` are persisted schema names;
- update this memory if later business decisions intentionally replace the current projection/storage policy.
