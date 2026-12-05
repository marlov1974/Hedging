# Synthetic eight-quarter settlement fixture — Excel v0.2 reference

This is a neutral, reproducible transcription of the synthetic Excel workbook inspected during the December design session. It preserves the calculation model without storing a workbook/export in this public repository. All values are invented, not actual market or commercial data. It is an experiment for design discussion, not a binding contract specification or evidence of current application implementation.

## Calendar and global inputs

Parallel-universe month M01 has exactly two days with four quarters per day. Each interval is 0.25 hours; quarter 2 and 3 of EACH day are Peak. Total 2 hours, 1 peak hour, 1 offpeak hour.

| Day | Quarter | Peak | Actual MWh | System EUR/MWh | Area differential EUR/MWh | Area spot EUR/MWh |
|---|---|---:|---:|---:|---:|---:|
| 1 | 1 | 0 | 1 | 36 | 4 | 40 |
| 1 | 2 | 1 | 4 | 82 | 18 | 100 |
| 1 | 3 | 1 | 3 | 68 | 12 | 80 |
| 1 | 4 | 0 | 2 | 52 | 8 | 60 |
| 2 | 1 | 0 | 2 | 44 | 6 | 50 |
| 2 | 2 | 1 | 5 | 100 | 20 | 120 |
| 2 | 3 | 1 | 4 | 84 | 16 | 100 |
| 2 | 4 | 0 | 3 | 60 | 10 | 70 |

Total actual 24 MWh; peak 16, offpeak 8. Time weighted Sys 65.75, EPAD 11.75, area spot 77.5. Consumption weighted area spot 87.9166666667. Area spot is sum of Sys and differential. Time share each 1/8. Peak target share per quarter = actual band volume / total actual * quarter hours / band hours. Actual shape = interval actual / total actual.

## Modern monthly input transactions

Every component has its own entries; CO-001 and CO-002 link across components. Signed volume buy positive, sell negative.

| Component | CO-001 MWh | Buy EUR/MWh | CO-002 MWh | Sell EUR/MWh | Net MWh | Value EUR | Price EUR/MWh |
|---|---:|---:|---:|---:|---:|---:|---:|
| Sys | 20 | 47 | -4 | 43 | 16 | 768 | 48 |
| EPAD | 20 | 11.5 | -4 | 9.5 | 16 | 192 | 12 |
| Peak | 20 | 3.8 | -4 | 3 | 16 | 64 | 4 |
| Profile | 20 | 4.2 | -4 | 5 | 16 | 64 | 4 |
| Volume | 20 | 4.1 | -4 | 4.5 | 16 | 64 | 4 |

CO-003: VolumeCap, 16 MWh reference, tolerance 25%, no premium. Only one active cap row supported. Weighted cap tolerance = sum(signed volume*tolerance)/net reference volume. Position calculations use SUMIFS by component and month, SUM of signed transaction value, guarded division for price, and residual = value when net volume zero.

## Horizontal worksheet design (user requested)

Seven sheets: Overview, Global, ModernTrades, Positions, Settlement15m, Market, Checks.
Settlement15m: rows 7-14 are quarters, row 15 aggregate; left to right columns:
- A:P Global (calendar, actuals, price and common statistics).
- Q:S DayAhead.
- T:AA Sys.
- AB:AI EPAD.
- AJ:AS Base bridge (non-billing).
- AT:BK Peak.
- BL:CD Profile.
- CE:CY Volume.
- CZ:DP VolumeCap, rightmost group.
Alternating background colors by component group. Input, Calculation, Output subheaders. External references only in inputs (simple copy/reference, not hidden calculations), all math inside the group. Source computes and exposes all derived data needed downstream. Output columns S, AA, AI, BH, BZ, CT, DM are the seven billable settlement contributions. Total outside blocks on Overview/Checks, not a new rightmost component.

The actual spreadsheet uses explicit formulas. Selected first-quarter formulas (copy down with fixed monthly ranges), provided as an implementation-independent reference to the existing workbook:
- Global I7 = G7+H7; J7 = SUM($E$7:$E$14); K7 = SUM($F$7:$F$14); L7 = IF(J7=0,0,E7/J7); M7 = SUMIF($D$7:$D$14,D7,$F$7:$F$14); N7 = SUMIF($D$7:$D$14,D7,$E$7:$E$14); O7 = IF(K7=0,L7,IF(N7=0,0,M7/K7*E7/N7)); P7 = IF(K7=0,L7,F7/K7).
- DayAhead S7 = Q7*R7 (actual, area spot).
- Sys X7 = V7*T7; Y7 = W7*T7; AA7 = Y7-X7*U7 (time share T, sys price U, monthly qty V, value W). EPAD analogous AF7 = AD7*AB7; AG7 = AE7*AB7; AI7 = AG7-AF7*AC7.
- Base AQ7 = IF(AP7=1,AK7,0); AR7 = IF(AQ7>0,AL7+AO7,0); AS7 = IF(SUM($AQ$7:$AQ$14)=0,0,SUM($AR$7:$AR$14)/SUM($AQ$7:$AQ$14)). AP tests equal positive monthly coverage.
- Peak target BC7 = IF(AW7>0,AW7*AV7,AZ7); change BD7=BC7-AZ7; BE7=BD7*(BB7-AT7); BF7=IF(AW7>0,BC7*AX7,0); BG7=AY7*AU7; BH7=SUM(BE7:BG7); BI7=BC7; BJ7=BA7+BD7*BB7+BF7; BK7=IF(SUM($BI$7:$BI$14)=0,0,SUM($BJ$7:$BJ$14)/SUM($BI$7:$BI$14)).
- Profile target BU7=IF(BO7>0,BO7*BN7,BR7); BV7=BU7-BR7; BW7=BV7*(BT7-BL7); BX7=IF(BO7>0,BU7*BP7,0); BY7=BQ7*BM7; BZ7=SUM(BW7:BY7); CA7=BU7; CB7=BS7+BV7*BT7+BX7; CC7=IF(SUM($CA$7:$CA$14)=0,0,SUM($CB$7:$CB$14)/SUM($CA$7:$CA$14)); CD7=IF(SUM($CA$7:$CA$14)=0,BM7,CA7/SUM($CA$7:$CA$14)).
- Volume CO7=IF(CH7>0,CK7*CG7,CL7); CP7=CO7-CL7; CQ7=CP7*(CN7-CE7); CR7=IF(CH7>0,CO7*CI7,0); CS7=CJ7*CF7; CT7=SUM(CQ7:CS7); CU7=CO7; CV7=CM7+CP7*CN7+CR7; CW7=CN7+IF(CH7>0,CI7,0); CX7=SUM($CU$7:$CU$14); CY7=CK7.
- Cap DH7=DA7*(1-DB7); DI7=DA7*(1+DB7); DJ7=IF(DA7>0,MAX(DH7,MIN(DD7,DI7)),DD7); DK7=IF(DA7>0,DC7*DJ7,DE7); DL7=DK7-DE7; DM7=DL7*(DG7-CZ7); DN7=DK7; DO7=DF7+DL7*DG7; DP7=DG7.

Inputs for each block follow the symbolic definitions in 11; formulas reference only local inputs or local computed values. Do not use the literal column coordinates as production data model.

## Reconciled results

EUR, rounded here only for presentation. Actual cached values from the workbook were inspected (not newly recalculated in this archival operation).

| Component | D1Q1 | D1Q2 | D1Q3 | D1Q4 | D2Q1 | D2Q2 | D2Q3 | D2Q4 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| DayAhead | 40 | 400 | 240 | 120 | 100 | 600 | 400 | 210 | 2110 |
| Sys | 24 | -68 | -40 | -8 | 8 | -104 | -72 | -24 | -284 |
| EPAD | 16 | -12 | 0 | 8 | 12 | -16 | -8 | 4 | 4 |
| Peak | -8 | -16 | -2.666667 | 5.333333 | -1.333333 | -29.333333 | -16 | 12 | -56 |
| Profile | -13.333333 | 10.666667 | 18.666667 | 5.333333 | 5.333333 | -24 | 10.666667 | 4 | 17.333333 |
| Volume | 13.333333 | -26.666667 | 0 | 13.333333 | 20 | -66.666667 | -26.666667 | 10 | -63.333333 |
| VolumeCap | -5.333333 | 18.666667 | 4 | -4 | -7.333333 | 40 | 18.666667 | -1 | 63.666667 |
| Total | 66.666667 | 306.666667 | 220 | 140 | 136.666667 | 400 | 306.666667 | 215 | 1791.666667 |

Base price 60; after Peak 64; Profile 68; Volume 72. Peak risk settlement -120 plus premium 64. Profile risk settlement -46.666667 plus Q-term 64. Volume risk settlement -159.333333 plus V-term 96 (actual-volume premium before cap). Cap lower 12, upper 20, protected 20. Direct check: 20*72 + 4*(2110/24) = 1791.6666667. The earlier rough chat example is superseded by this consistent workbook fixture. These prices exclude any other fees, ID, balancing, taxes, and FX.

## Validation and limitations

Workbook Checks cached status PASS for all 11 checks: calendar, nonnegative actual/positions, equal coverage of active Peak/Profile/Volume, Cap matches active Volume and one tolerance row, shape changes sum zero, quarter-by-quarter reconciliation and period direct reconciliation. Workbook records separate scenario tests (not rerun during archival): change cap 25% -> 0% leaves lower settlements unchanged; reverse 16 MWh Volume at 5 EUR/MWh and remove cap -> residual -16 EUR (64-80). Original trades retained. These tests are valuable requirements for a future demo, not proof of all edge cases.

The separate Market sheet contains synthetic monthly trades, NOT a derived hedging engine: Sys +20 at 46 and -4 at 44; EPAD +20 at 11 and -4 at 10; Peak +2 base-equivalent at 59; Profile +1 base-equivalent at 60. No customer settlement formulas depend on that sheet. Market payoff/cost and risk GM not yet implemented. No real data or proprietary source needed to reconstruct the fixture.
