# Odds API credit report — 2026-12 (generated 2026-12-19T23:50Z)

Account credits used this month (latest logged counter): **308** of 500
Naive month-end projection at the current rate: 503 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 82 | 128 | 68 | 97 |
| football_shadow_scan | 13 | 13 | 237 | 237 |
| nba_prediction_board | 0 | 39 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 44.3–63.3 | 128 |
| football_settlement | 0.0–12.7 | 0 |
| tennis_prediction_board | 63.3–95.0 | 0 |
| nba_prediction_board | 12.7–38.0 | 39 |

Football: 128 credits over 18 scan days vs 108 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 19)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 128 | 32 | 80.0 | 208.8 | 1296 | 0 | on pace to exceed cap (208.8 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 39 | 16 | 70.9 | 63.6 | 102 | 0 | on pace to exceed cap (63.6 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 65.3 | 93 | 0 | on pace to exceed cap (65.3 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
