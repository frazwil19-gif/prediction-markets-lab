# Odds API credit report — 2026-12 (generated 2026-12-25T01:13Z)

Account credits used this month (latest logged counter): **348** of 500
Naive month-end projection at the current rate: 432 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 89 | 140 | 91 | 130 |
| football_shadow_scan | 13 | 13 | 287 | 287 |
| nba_prediction_board | 0 | 48 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 58.3–83.3 | 140 |
| football_settlement | 0.0–16.7 | 0 |
| tennis_prediction_board | 83.3–125.0 | 0 |
| nba_prediction_board | 16.7–50.0 | 48 |

Football: 140 credits over 23 scan days vs 138 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 25)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 140 | 20 | 87.5 | 173.6 | 1323 | 0 | on pace to exceed cap (173.6 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 48 | 7 | 87.3 | 59.5 | 141 | 0 | on pace to exceed cap (59.5 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 49.6 | 93 | 0 | on pace to exceed cap (49.6 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
