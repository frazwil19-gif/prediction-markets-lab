# Odds API credit report — 2026-12 (generated 2026-12-30T01:50Z)

Account credits used this month (latest logged counter): **400** of 500
Naive month-end projection at the current rate: 413 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 103 | 168 | 113 | 156 |
| football_shadow_scan | 13 | 13 | 347 | 347 |
| nba_prediction_board | 0 | 55 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 70.0–100.0 | 168 |
| football_settlement | 0.0–20.0 | 0 |
| tennis_prediction_board | 100.0–150.0 | 0 |
| nba_prediction_board | 20.0–60.0 | 55 |

Football: 168 credits over 28 scan days vs 168 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 30)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 168 | -8 | 105.0 | 173.6 | 1685 | 0 | on pace to exceed cap (173.6 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 55 | 0 | 100.0 | 56.8 | 165 | 0 | on pace to exceed cap (56.8 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 41.3 | 93 | 0 | on pace to exceed cap (41.3 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
