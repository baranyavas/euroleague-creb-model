# Match notes — 3 December 2026 (R15, updated fixture)

Seven games, three sessions of 2 / 2 / 3. Model is v0.7.1; expected line =
model + 6.0 (39 recorded decisions, mean 6.01); **A threshold** = model + 5.

`h2h` is last season's two meetings, total c-reb. It is only two games, so it
is used as a veto only when it is far off the model: a **B leg** (history
against the under) needs **model + 7.5** instead of +5.

## Reliability

| game | model | h2h | grade | needs |
|---|---:|---:|---|---:|
| EFE-VAL | 68.0 | 58.5 | **A** | +5.0 |
| FEN-CZV | 65.2 | 74.0 | **B** — h2h +8.8 | +7.5 |
| HAP-MIL | 62.0 | 59.5 | **A** | +5.0 |
| BAY-PRS | 64.8 | 74.0 | **B** — h2h +9.2 | +7.5 |
| RMA-BAR | 66.2 | 54.5 | **A** | +5.0 |
| VIR-PRT | 67.1 | 63.5 | **A** | +5.0 |
| BAS-MAC | 66.6 | 65.5 | **A** | +5.0 |

## Per match

**20:30 EFE-VAL — model 68.0, expected line 74.0, A**
Efes's offensive rebound rate is 0.237, among the lowest in the league, and
Valencia misses 39.1 field goals a game — maximum volume, minimum conversion.
Last season's pair was 58.5, so both readings sit under the line by a wide
margin. The one risk is Valencia's own 0.305 offensive rate.

**20:45 FEN-CZV — model 65.2, expected line 71.2, B**
The two profiles are near-identical (34-35 misses, 46.5% shooting), so the
65.2 is well built. But last season's two meetings totalled 74, eight above
the model, and that is the one thing a 71.2 line does not protect against.
Take it only at 72.7 or above.

**21:45 HAP-MIL — model 62.0, expected line 68.0, A**
Hapoel shoots 49.5% and has the lowest offensive rebound rate on the slate
(0.221): few misses, and few of them converted. Milano's 35 misses a game is
the only thing pushing the total up. Cleanest single leg of the night.

**22:00 BAY-PRS — model 64.8, expected line 70.8, B**
Paris is the fastest team in the league (79 possessions, 38 misses), so the
volume argument runs against the under, and h2h says 74. Bayern's 49.4%
shooting is the counterweight. Needs 72.3 before it counts.

**22:45 RMA-BAR — model 66.2, expected line 72.2, A**
Madrid plays the fastest game (78 possessions) but shoots 48.3%, and Barça's
0.322 offensive rate is the highest on the slate — that is the risk. Against
it: h2h 54.5, so the line is above both readings, and the under has room even
if the model is 4-5 too high.

**23:00 VIR-PRT — model 67.1, expected line 73.1, A**
Virtus generates volume (37.5 misses) but Partizan on the road rebounds at
0.245 and plays the slowest game on the slate (73 possessions). Model 67.1
against h2h 63.5 — the two agree.

**23:00 BAS-MAC — model 66.6, expected line 72.6, A**
Baskonia 35.8 misses, Maccabi 34.3, both shooting 45-47%. Model 66.6 against
h2h 65.5: the most consistent leg of the three in the 3-fold.

## What the alarms are for

- **19:45 — T1.** Both legs must clear. EFE-VAL at 73.0+ and FEN-CZV at 72.7+.
  At the expected 74.0 / 71.2 the second one is short, so no ticket.
- **21:00 — T2.** HAP-MIL at 67.0+ and BAY-PRS at 72.3+. Expected 68.0 / 70.8,
  so no ticket.
- **22:00 — T3.** RMA-BAR 71.2+, VIR-PRT 72.1+, BAS-MAC 71.6+. Expected
  72.2 / 73.1 / 72.6, all three clear: **3-fold, about 5.6-5.8.**

Any session where only one leg clears is a pass — no singles, and no topping
up from another session.

## Friday 4 December

Three games at 20:00 / 21:00 / 22:15, no two inside one window, all expected at
+6. With no singles allowed, Friday is a no-action night.

## Line thresholds by confidence band

Empirical, from the 139-game backtest, split by forecast tercile (low < 63.24,
mid < 66.04, high above). `c` is the cushion the line gives over the model.

Global hit rate: +4 72.7%, +5 77.7%, +6 80.6%, +7 83.5%, +8 86.3%.

| game | model | band | orta 70% | yüksek 78% | çok yüksek 85% | expected |
|---|---|---:|---:|---:|---:|---:|
| EFE-VAL | 68.0 | high | 70.0 | 71.5 | **74.0** | 74.0 |
| FEN-CZV | 65.2 | mid | 70.7 | 71.7 | 75.2 | 71.2 |
| HAP-MIL | 62.0 | low | 66.0 | **67.0** | 70.5 | 68.0 |
| BAY-PRS | 64.8 | mid | 70.3 | 71.3 | 74.8 | 70.8 |
| RMA-BAR | 66.2 | high | 68.2 | 69.7 | **72.2** | 72.2 |
| VIR-PRT | 67.1 | high | 69.1 | 70.6 | **73.1** | 73.1 |
| BAS-MAC | 66.6 | high | 68.6 | 70.1 | **72.6** | 72.6 |

A leg with last season's h2h far against the under (FEN-CZV 74.0, BAY-PRS 74.0)
is moved **one band up**: it needs the 85% line, not the 78% one.

At the expected opening that gives:

- **T1** EFE-VAL at 74.0 is 85%; FEN-CZV at 71.2 is only 70% and needs 75.2 —
  **no ticket**.
- **T2** HAP-MIL at 68.0 is 78%; BAY-PRS at 70.8 is 70% and needs 74.8 —
  **no ticket**.
- **T3** all three land exactly on their 85% line — **3-fold**.

## Offensive rebounds — already in the model

Two places, and neither is a free parameter:

1. **Volume.** The miss estimate is 0.75 × observed missed FG per game, and
   observed misses already include the put-back attempts that an offensive
   rebound creates. The "an ORB is an extra possession is an extra rebound"
   loop therefore sits inside the miss term, not outside it.
2. **Conversion.** Stage 2 prices each team's own `reboppr_o` (ORB / own
   misses) and `reboppr_d` (DRB / opponent misses), player-only.

Tested and rejected: opponent-adjusted ORB (forces ORB+DRB = 1 and re-adds the
team-rebound bucket), shrinking the rates (MAE 6.17-6.23 against 6.08), and a
slope term on pregame ORB share (negative and unstable across the two halves).

What is left is the part that cannot be known pregame: which night a team owns
the glass. High-ORB games come in +1.28 above forecast on average, low-ORB games
−1.82 — a three-point spread that is only visible after the fact. That is the
3.37 of the 6.19 MAE. BAS-EFE on 25 Nov is the clean example: 13 offensive
rebounds on 36 misses (0.361 against a 0.289 season rate) — +6.2 c-reb of pure
realisation, and the ticket lost by 1.5.

## Lines received (19:45 and 21:00 sessions)

| game | line | model | cushion | pooled hit | bucket hit | verdict |
|---|---:|---:|---:|---:|---:|---|
| EFE-VAL | 72.5 | 68.0 | **+4.54** | 75.5% | 78.7% | borderline |
| FEN-CZV | 72.5 | 65.2 | **+7.26** | 85.6% | 80.4% | play |
| HAP-MIL | 67.5 | 62.0 | **+5.46** | 79.1% | 80.4% | play |
| BAY-PRS | 72.5 | 64.8 | **+7.69** | 85.6% | 80.4% | play |

T1 (EFE-VAL + FEN-CZV) ≈ 64% joint, T2 (HAP-MIL + BAY-PRS) ≈ 66%.

### The h2h veto is dead

Tested on the 126 backtest games that have a previous-season meeting:

- `corr(h2h − forecast, residual) = −0.001`
- Games where h2h sits 5+ above the model (n=8): residual mean **−1.13**, i.e.
  they came in *below* forecast, not above.
- Games where h2h sits 5+ below the model (n=48): residual mean −0.92.

So last season's head-to-head carries no information about the residual. The
"one band up for an h2h-against leg" rule was my own invention and it is
withdrawn: FEN-CZV and BAY-PRS are judged on cushion alone.

For the record, removing the model's own 10% h2h anchor is roughly neutral
(MAE 6.13 → 6.11, bias +0.26 → +0.10) — a candidate for the next model pass,
not a change to make on a game day.

## T3 lines and the ticket taken

| leg | line | model | cushion | band | verdict |
|---|---:|---:|---:|---|---|
| VIR-PRT | 74.5 | 67.1 | +7.44 | 86-94% | play |
| RMA-BAR | 71.5 | 66.2 | +5.33 | 78-83% | play |
| BAS-MAC | 69.5 | 66.6 | **+2.91** | 68-75% | below the +3 line |

Recommendation was the 2-fold (VIR-PRT + RMA-BAR, 3.275, ~72%). The user took
the 3-fold anyway at 5.960, 70 total, as an explicit risk on the thin leg. Both
shapes are logged: B67/B68 are the 3-fold, 35 each.

The MAX button showed 75.32 on this ticket, and 75.32 × 0.85 = 64.02 — Duel's
per-match profit limit here is about $64, set by the 1.85 leg, exactly the
"highest price binds" rule.

Night exposure from the slips: T1 55.00 Duel + 23.48 Empire, T2 75.32 Duel +
25.38 Empire, T3 44.65 Duel + 25.00 Empire = **248.83**. The earlier 80/90/70
was the budget, not the stakes.
