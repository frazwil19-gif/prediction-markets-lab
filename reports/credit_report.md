# Odds API credit report — 2026-12 (generated 2026-12-22T02:38Z)

Account credits used this month (latest logged counter): **337** of 500
Naive month-end projection at the current rate: 475 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 87 | 136 | 75 | 107 |
| football_shadow_scan | 13 | 13 | 257 | 257 |
| nba_prediction_board | 0 | 43 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 51.3–73.3 | 136 |
| football_settlement | 0.0–14.7 | 0 |
| tennis_prediction_board | 73.3–110.0 | 0 |
| nba_prediction_board | 14.7–44.0 | 43 |

Football: 136 credits over 20 scan days vs 120 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 22)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 136 | 24 | 85.0 | 191.6 | 1302 | 0 | on pace to exceed cap (191.6 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 43 | 12 | 78.2 | 60.6 | 122 | 0 | on pace to exceed cap (60.6 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 56.4 | 93 | 0 | on pace to exceed cap (56.4 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
