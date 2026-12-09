# FUNNEL — Prediction: Solana's Lowest Price in the Next 24 Hours (v3)

Bismillah. Tier-check 5-jam improvement, 2026-12-09 ~18:40 WIB. Deadline final 2026-12-09 21:10 WIB.

## Status before v3

- v1 "SOL 24h low $55.20" — round 1: rank 811/2,466, judge 544127.
- v2 "SOL 24h low $57.40: $58.54 support failed 3x (Dec 7 $58.94, Dec 8 $58.68), Fear & Greed at 5, so stops sweep 2% under it while BTC stalls under $48,168. Wrong if $61.09 reclaims." (178 chars) — round 2: **rank 130 of 3,178, judge 634588**. Submitted 2026-12-09 11:22 WIB, submission 01a2590a-3e8c-7320-844e-76aaf109d399.
- Top 3 paid ($1 / $0.60 / $0.40). v2 is OUTSIDE any prize position, so a v3 replacement is allowed (Dani's 2026-12-09 18:40 rule: never overwrite a reward position — does not apply here; rank 130 ≠ prize).
- Force_Last: v3 replaces v2. v3 must be genuinely better-grounded, not merely different.

## Antigravity — honest record

**NO Antigravity verdict exists for v3.** Quota exhausted (429 RESOURCE_EXHAUSTED, resets ~14 Dec 2026), verified by the parent this run. `agy` was NOT called. No Gemini/GLM/Dahl used (retired by Dani's order). v3 is judged directly against the brief + `WINNER-PATTERNS.md` and recorded honestly here.

## Fresh market data (fetched this run — CoinGecko + alternative.me)

Checked 2026-12-09 18:40–18:45 WIB (11:40–11:45 UTC), sources + timestamps recorded:

| Datum | Value | Source |
|---|---|---|
| SOL spot | $60.90 | CoinGecko, updated 11:37:52 UTC |
| SOL 24h range | $58.63 – $61.09 | CoinGecko |
| SOL 24h change | +0.75% | CoinGecko |
| SOL 7d / 30d | −15.7% / −29.1% | CoinGecko |
| SOL hourly closes Dec 9 | $59.07 – $60.84, rising then decelerating ($60.22 → $60.51 → $60.84 in 2h) | CoinGecko market_chart |
| SOL lows Dec 7/8/9 | $58.94 / $58.68 / $58.54 / $58.63 | v1+v2 notes + CoinGecko 24h low |
| BTC spot | $48,702, +1.74% 24h | CoinGecko |
| BTC 24h range | $46,205 – $48,974 (+5.4% off its low) | CoinGecko |
| Fear & Greed | 5 (Extreme Fear), 3rd straight day at 5–7 | alternative.me |
| Round-2 board around us | r125 $54.71 (636481), r126 $57.86 (635449), r127 $56.35 (635195), us r130 (634588), r134 $52.10 (632858) | make.fun rounds/board API |

## Diagnosis — why v2 stopped at rank 130 and what is stale in it

1. **v2's BTC anchor is dead.** v2 says BTC "stalls under $48,168". BTC has since broken above $48,168 and trades $48,702, testing $48,974. A judge-facing line carrying a broken level is less convincing.
2. **v2's support anchor is a day old.** $58.54 was Dec 8's low. Today's low is $58.63, tested hours ago — the 4th test of the $58.5–$58.9 zone. The sweep thesis should sit on the level the tape tested TODAY.
3. **The live setup flipped.** At v2's build SOL pressed DOWN on support ($59.60). Now SOL bounced +3.9% off the low to $60.90 and stalls 0.31% under the 24h high $61.09. The level being tested NOW is resistance $61.09, not support. v3 names that.
4. **Fear & Greed 5 is stale as a differentiator.** Third straight day at 5–7; v2 already used it. v3 notes it in comments only.
5. **Depth is not the lever.** Round-2 board: $52.10 scores BELOW $57.40, $54.71 only slightly above. Reason density beats depth. v3 keeps the $57-range depth and spends characters on fresher, checkable reasons.

## Funnel — 10 candidates → 3 → 1

All numbers verified in Python before selection (support × factor = target; % moves from spot).

| # | Target | Anchor / mechanism | Verdict |
|---|---|---|---|
| 1 | $57.46 | $58.63 × 0.98; bounce stalls under $61.09; BTC stalls under $48,974 | **WINNER** |
| 2 | $57.40 | v2 repeat, only BTC anchor refreshed | Rejected — no improvement dimension; violates creativity bar |
| 3 | $56.87 | $58.63 × 0.97; 3% sweep | Rejected — 3% unearned (2% is the standard stop-sweep; no tape reason for the extra 1%) |
| 4 | $55.36 | $56.49 (Dec 6 low) × 0.98 | Rejected — v1's failed depth (rank 811); Dec 6 low held 3 days |
| 5 | $58.05 | $58.63 × 0.99; 1% sweep | Rejected — too shallow, not bold |
| 6 | $57.46 | F&G 5 (3rd day) as catalyst instead of BTC | Rejected — F&G is v2-reheated, stale differentiator |
| 7 | $57.46 | SOL lags BTC (+0.75% vs +1.74%) as catalyst | Runner-up — real and fresh, but a checkable BTC level ($48,974) beats a relative % on specificity (R4) |
| 8 | $54.71 | Round-magnet sweep | Rejected — rank-125 neighbour already calls $54.71; copying a neighbour is not unique |
| 9 | $57.46 | −15.7% weekly slide as catalyst | Rejected — v1's −17% reheated |
| 10 | $56.49 | Exact Dec 6 low retest, no sweep | Rejected — no sweep arithmetic, less bold, v1 territory |

**Final 3:** #1 (166 ch), #7 (172 ch), #3 (166 ch). Pairwise vs the brief (specificity → boldness → reason):
- #1 vs #7: same target/anchor; #1's catalyst is a checkable price level ($48,974), #7's is a relative percentage. Specificity wins → #1.
- #1 vs #3: #3 is bolder (deeper) but the 3% factor has no tape justification; #1's 2% is the standard stop-run and matches the $2.46 daily range. Reason earns it → #1.

## Winner (166 chars)

> SOL 24h low $57.46: the +3.9% bounce off $58.63 stalls under $61.09 while BTC stalls under $48,974, so stops sweep 2% under the 4x-tested low. Wrong if $61.09 breaks.

- Target: $57.46 = $58.63 × 0.98 = $57.4574. −5.6% from spot $60.90; −2.0% under today's low.
- Bounce: ($60.90 − $58.63) / $58.63 = +3.87% ≈ +3.9%.
- "4x-tested low" = the $58.5–$58.9 zone: Dec 7 $58.94, Dec 8 $58.68, Dec 8 $58.54, Dec 9 $58.63 (four daily lows in a $0.40 band). The line never says "failed 4x" — v2's verifier flagged "failed 3x" as loose, so v3 avoids it.
- "Stalls", not "rejected": SOL was still rising into $61.09 at fetch time but decelerating, 0.31% under it. Honest wording.
- Invalidation reuses $61.09 (callback: the level that caps the bounce is the level whose break kills the thesis — R8 loop closure).
- Winning shape per brief: exact target + arithmetic lock (× 0.98) + ONE catalyst with numbers (bounce stalls under $61.09, BTC under $48,974) + ONE exact invalidation ($61.09 breaks).

## Why v3 beats v2 — concrete dimension

**FRESHNESS + TIGHTER ANCHOR.** v2 anchored to yesterday's low ($58.54) and a BTC level BTC has since broken ($48,168). v3 anchors to today's low ($58.63, tested hours ago, 4th test of the zone), today's real BTC high ($48,974), and the live setup at this hour (the +3.9% bounce stalling under $61.09). Same proven 2% sweep mechanism (v1 811 → v2 130), re-grounded on the tape at 18:40 WIB. If fresh data had not justified a better call, v3 would not exist — it does, on these three refreshed anchors.

## L3 pre-screen (prediction category — numbers as evidence)

| # | Check | Winner |
|---|---|---|
| S1 | Named artefact/level | $58.63, $61.09, $48,974 — pass |
| S2 | Time anchor | "24h", today's low, +3.9% bounce — pass |
| S3 | Quote OR ≥2 number groups | 5 number groups ($57.46, +3.9%, $58.63, $61.09, $48,974) — pass |
| S4 | Second twist | Rejection at $61.09 flips the bounce into a sweep — pass |
| S5 | Callback | $61.09 opens the thesis and closes it as invalidation — pass |

**L3: 5/5.**

## L5 pre-submit checklist

1. [x] Length in L1 budget for prediction (fill the gate: 166/180, 14 spare).
2. [x] L3 ≥ 3/5 — 5/5, scored above.
3. [x] R1: who is worse off, and how — SOL longs: stops under the 4x-tested low get swept for $1.17 after the bounce fails at $61.09.
4. [x] One-image test: a bounce arrow hitting a $61.09 ceiling, then a wick down through $58.63 to $57.46.
5. [x] Not a list: remove any clause and the line collapses (target needs anchor; anchor needs bounce; bounce needs $61.09; invalidation needs $61.09).
6. [x] Not meta: the line is a market call, no setup needed.
7. [x] Familiarity: the 2% stop-sweep is v2's own familiar mechanism — kept deliberately (R2: familiar + concrete consequence wins; v2 proved it 811 → 130).
8. [x] No mock judge available (Antigravity quota exhausted; no Gemini/GLM/Dahl) — judged directly vs brief + patterns, recorded honestly.
9. [x] Prediction brief: interlocking arithmetic ($58.63 × 0.98 = $57.46), not a clever demo.
10. [x] N/A — no mock-judge verdict exists to quote clauses from; the consequence clause (stops sweep 2% under the 4x-tested low) and callback ($61.09) are named here instead.

## Build log

- Repo: `~/workspace/make-fun/campaigns/prediction-solana-lowest-price-v3/bot`
- `makefun init` FIRST in the empty repo (anchor drand round 34671036, commit 72e69ff). Kit-level note (kit 166 vs site 176) — same as v2, noted only, kit not re-downloaded.
- main.ts written directly, then genuinely revised 2× (zone-reading clarification + band-calibration note). Starter main.ts never left untouched. No generator output committed. No chmod of /output.
- Grader-sim: see report (parent runs sim; Builder ran it — results in final report).
- Builder does NOT bundle and does NOT submit — parent pipeline.
