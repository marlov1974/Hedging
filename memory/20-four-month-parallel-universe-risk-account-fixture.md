# Four-month parallel universe — value-normalised risk account fixture

## Status

New synthetic teaching fixture from the latest risk-account document. All values are invented. It supplements, rather than overwrites, the older Excel v0.2 eight-quarter fixture in 12. Key differences: fixed contracted Peak instead of realized band share, separate Profile Price and Profile Deviation, explicit exact Classic/Market Aligned cash-flow projection, a complete example P&L including illustrative external hedge payoffs. This is a reproducible mathematical example under stated assumptions; not a tested production implementation or approved tariff. No actual contracts/prices/documents are published.

## Calendar / global inputs

One year M1-M4 has four months. Each month has two days. Each day has four 15-minute intervals; Q2 and Q3 are Peak, Q1 and Q4 Offpeak. Month=8 quarters=2h, Peak=1h, Offpeak=1h; year=32 quarters=8h. Use these synthetic hours, not real calendar month duration. A MW in a quarter means 0.25 MWh.

Example month: day 1 and day 2 repeat the same vectors.
| Per day | Q1 off | Q2 peak | Q3 peak | Q4 off |
|---|---:|---:|---:|---:|
| System s EUR/MWh | 35 | 80 | 65 | 50 |
| Differential e EUR/MWh | 5 | 20 | 15 | 10 |
| Area spot p=s+e | 40 | 100 | 80 | 60 |
| b flat Base MW | 1.5 | 1.5 | 1.5 | 1.5 |
| k contracted Peak MW | 1 | 2 | 2 | 1 |
| f original detailed MW | 0.5 | 2.5 | 1.5 | 1.5 |
| g latest forecast normalized MW | 0.5 | 2.75 | 1.5 | 1.25 |
| h actual shape normalized MW | 0.5 | 3 | 1.5 | 1 |
| a actual consumption MW | 0.75 | 4.5 | 2.25 | 1.5 |

b,k,f,g,h each total 3 MWh in month; a totals 4.5. For formula use MW*0.25 to get MWh per interval, so use b,k,f,g,h,a as MWh below. Time-weighted mean s=57.5, e=12.5, p=70. Spot valuations at 3 MWh: b=210, k=230, f=240, g=245, h=250 EUR. Actual a=375 EUR; consumption-weighted spot=250/3=83.333... EUR/MWh. Raw risks: Peak=20, Profile Price=10, Forecast Development=5, Residual Profile=5; Deviation=10, total shape=40, raw extra volume spot=125. No ID, balancing, FX or other fee in this energy-only calculation.

## Customer-side positions and prices

Synthetic same-month single matched scope:
Sys 3 MWh at 40 EUR/MWh, EPAD 3 MWh at 10 -> 3 MWh total energy base priced at 50. Peak reference 3 MWh and agreed shape k; premium 30 EUR, equivalent to 10 EUR/MWh of reference. Profile Price and Deviation each 3 MWh reference, each premium 4 EUR/MWh = 12 EUR. Volume V-term 4 EUR/MWh, assumed applied to actual protected 4.5 before cap =18 EUR; own reference volume 3. Cap tolerance ±25% -> lower 2.25, upper 3.75, actual 4.5 so covered 3.75. c_t=a_t*(3.75/4.5). No separate cap premium in fixture. Full price after Volume=72 EUR/MWh (50+10+4+4+4). These are synthetic agreed prices, not derived as approved q-factor pricing.

## Three customer views on same original coarse commitment

For THIS subsection stop at Peak. Same k profile 1 MW off and 2 MW peak, total V=3:
| View/component | Volume or basis | Price | Booked EUR |
|---|---:|---:|---:|
| Classic Offpeak | 1 MWh | 50 | 50 |
| Classic Peak | 2 MWh | 65 | 130 |
| Market Aligned Base | 2 MWh | 50 | 100 |
| Market Aligned Peak | 1 MWh | 80 | 80 |
| Value Normalised Sys | 3 MWh | 40 | 120 |
| Value Normalised EPAD | 3 MWh | 10 | 30 |
| Value Normalised Peak | 3 MWh premium reference | 10 | 30 |

Each complete view has booked value 180, same protected energy 3, not sum of rows across price dimensions. Derive Value Normalised Peak booked value from Market Aligned increment: 1*(80-50)=30. Its premium is allocated only to Peak quarters, 7.5 each, to preserve exact legacy settlement. Bpeak_t=50*k_t+premium_t; H=k. Offpeak B=12.5 and peak B=32.5 per quarter, equal to Classic and Market Aligned values. Settlement plus spot yields these amounts if a=k, for any spot prices; otherwise all views give the same additional spot residual. This proof assumes common appropriate area index, same coverage and equal contractual entitlement, not an actual-profile guarantee. Do not allocate Peak premium evenly in an exact legacy projection unless contract/cash-flow requirements permit it.

## Customer settlement functions (per quarter)

Every step exports H (covered MWh) and B (booked economic value EUR) for the next component. Signed incremental customer contribution:
E_i = (B_i - B_previous) - p*(H_i - H_previous).
The local B includes applicable premium. Source calculates required outputs, not consumer rederiving its transactions. For same matched Sys/EPAD scope and price reference:
- DayAhead = a*p.
- Sys = b*(40-s).
- EPAD = b*(10-e).
- Base bridge H=b, B=50*b; not billable again.
- Peak H=k, B=50*k+premium_peak_t, premium_peak_t=7.5 in peak else 0. E=(k-b)*(50-p)+premium_peak_t.
- Profile Price H=f, B=64*f, local monthly premium 12. This redistributes prior booked 180 to f with accumulated price 60, then adds 4*f. The quarter-level E uses actual prior Bpeak (not simply 60*k), so prior peak-specific allocations are preserved and any redistribution belongs to the new component. Month B=192. Price-only raw shape adjustment costs 10; net customer contribution +2.
- Profile Deviation H=h, B=68*h (old accumulated 64, local premium 4*h), month B=204. E uses prior B=64*f. Month compensation -10, premium +12 -> +2.
- Volume H=a, B=72*a, E=(a-h)*(68-p)+4*a. Month B=324; compensation -23, premium +18 -> -5.
- Cap H=c, B=72*c, E=(c-a)*(72-p). Month covered B=270; remaining 0.75 MWh uses spot. Cap reverses both protected price and relevant premium effect on uncovered quantity in this demo, with local cap adjustment retained on Cap account.

This is an explicit value-preserving redistribution of earlier booked values through local adjustments, not mutation of earlier component settlements. Do not assume previous per-quarter B equals scalar average P times previous H for all components. For nonuniform B, use the general B/H difference formula. Sys and EPAD separate price indices aggregate here because full matched volumes. Coverage mismatch and tranches require richer states. Inactive component passes through. Cap must not alter Volume or previous output.

### Exact signed customer amounts (EUR)

Both days repeat.
| Interval | DA | Sys | EPAD | Peak | Profile Price | Profile Deviation | Volume | Cap | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| D1Q1 | 7.5 | 1.875 | 1.875 | -1.25 | 0.5 | 0.5 | 2.5 | -1 | 12.5 |
| D1Q2 | 112.5 | -15 | -3.75 | 1.25 | -5 | -1.5 | -7.5 | 5.25 | 86.25 |
| D1Q3 | 45 | -9.375 | -1.875 | 3.75 | 1.5 | 1.5 | 0 | 0.75 | 41.25 |
| D1Q4 | 22.5 | -3.75 | 0 | 1.25 | 4 | 0.5 | 2.5 | -0.75 | 26.25 |
| D2Q1 | 7.5 | 1.875 | 1.875 | -1.25 | 0.5 | 0.5 | 2.5 | -1 | 12.5 |
| D2Q2 | 112.5 | -15 | -3.75 | 1.25 | -5 | -1.5 | -7.5 | 5.25 | 86.25 |
| D2Q3 | 45 | -9.375 | -1.875 | 3.75 | 1.5 | 1.5 | 0 | 0.75 | 41.25 |
| D2Q4 | 22.5 | -3.75 | 0 | 1.25 | 4 | 0.5 | 2.5 | -0.75 | 26.25 |
| Total | 375 | -52.5 | -7.5 | 10 | 2 | 2 | -5 | 8.5 | 332.5 |

Cumulative monthly customer amount: 375 -> after Sys/EPAD 315 -> Peak 325 -> Profile Price 327 -> Deviation 329 -> Volume 324 -> Cap 332.50. These cumulative amounts are views, not additional charge rows. Independent direct check: 3.75*72 + 0.75*(250/3) = 332.5 EUR. Exact for this synthetic case; no real market/contract inference.

## Illustrative market leg and actual-cost allocation

Independent synthetic month positions (not auto-derived by an optimizer; do not mistake Profile Deviation 0.1 for the 0.15 hypothetical Q-delta):
| Risk owner | Market qty | Price | Settlement reference | Hedge receipt EUR |
|---|---:|---:|---:|---:|
| Sys | 3 MWh system | 39 | 57.5 | 55.5 |
| EPAD | 3 MWh differential | 10 | 12.5 | 7.5 |
| Peak | 0.3 MWh base-equiv | 50 | 70 | 6 |
| Profile Price | 0.3 MWh base-equiv | 60 | 70 | 3 |
| Profile Deviation | 0.1 MWh base-equiv | 55 | 70 | 1.5 |
| Volume | 1.2 MWh base-equiv | 55 | 70 | 18 |
| Total receipts | not physical energy total | - | - | 91.5 |

For this demo payoff = quantity*(reference - trade price). No additional cap hedge. This is not a recommendation to use those market quantities or assume a hedge always has positive payoff. Actual physical purchase assumed 375 EUR in DA account; net Actual = 375-91.5 = 283.5. Real trading requires actual execution, costs, price basis, currency, contract and risk scope. Actual receipts can be allocated to quarters with value conservation and a specified rule. Market-side optimization for a capped customer exposure can consume cap scope while lower CUSTOMER settlement functions remain independent of it.

### Complete account reconciliation

Sign convention positive Actual supplier cost, negative hedge receipt; Settled signed customer amount excluding local premium; local premium separate. A cap adjustment of prior premium remains in Cap. Do not move physical profile cost into a risk account again without a balanced transfer out of physical delivery.

| Account | Actual | Settled | Premium | Risk Outcome | GM | Production cost | Contribution |
|---|---:|---:|---:|---:|---:|---:|---:|
| DayAhead | 375 | 375 | 0 | 0 | 0 | 0.5 | -0.5 |
| Sys | -55.5 | -52.5 | 0 | 3 | 3 | 0 | 3 |
| EPAD | -7.5 | -7.5 | 0 | 0 | 0 | 0 | 0 |
| Peak | -6 | -20 | 30 | -14 | 16 | 1 | 15 |
| Profile Price | -3 | -10 | 12 | -7 | 5 | 1 | 4 |
| Profile Deviation | -1.5 | -10 | 12 | -8.5 | 3.5 | 1.5 | 2 |
| Volume | -18 | -23 | 18 | -5 | 13 | 1.5 | 11.5 |
| Cap | 0 | 8.5 | 0 | 8.5 | 8.5 | 0.5 | 8 |
| Total | 283.5 | 260.5 | 72 | -23 | 49 | 6 | 43 |

Customer invoice=260.5+72=332.5; GM=332.5-283.5=49; contribution=49-6=43. No tax, other fees, overhead/capital. Scope of cost attribution is illustrative; alternate internal cost transfers must reconcile to these totals. Cap's apparent standalone contribution is an accounting allocation in this example, not proof it creates risk-free profit; it changes scope and pricing of the combined Volume service.

## Four-month product evolution and reversal

Start with flat price protection 3 MWh/month at combined base price 50 for all M1-M4 -> 12 MWh physical reference and 600 EUR base booked amount. Add Peak from M3 onward without rewriting existing base: 3 MWh premium reference per M3/M4, 10 EUR/MWh -> 30+30=60 incremental booked amount. These 6 MWh are premium base, NOT added physical energy. New market hedge may be needed. Old months and old prices stay unchanged.

Volume reversal example: +3 MWh V-term at 4, later -3 at current V-term 5 -> net 0 MWh and -3 EUR residual. Retain transactions and residual as settlement discount; no defined average price at zero net volume. Timing/allocation and scope of exit remain open beyond this economic rule. A separate hypothetical Q-change: 3*(1.25-1.20)=0.15 MWh from changed expected consumption shape at fixed price basis, not the market leg's illustrative 0.1 MWh above.

## Limitations and checks for next implementation

Same component coverage, single cohort, exact synthetic calendar, full volume protection before cap, proportional cap allocation and explicit local premium bases. Profile Price and Deviation redistribute booked value as specified; legacy cash-flow equivalence demonstrated at Peak stage only. Cap lower-bound/underconsumption may need signed financial surplus treatment, not automatically identical to physical fixed energy. Zero actual/zero positions, different coverages, PF-share/tolerance distinction, reversal allocation, multiple contracts, currency, offer/churn risk, correlated pricing and actual external market data are not validated by this fixture. Preserve 12 as regression for its older assumptions. Build independent tests of all cases before implementing general rules.
