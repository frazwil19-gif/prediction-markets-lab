# Odds API credit report — 2026-12 (generated 2026-12-13T09:03Z)

Account credits used this month (latest logged counter): **248** of 500
Naive month-end projection at the current rate: 591 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 68 | 106 | 40 | 56 |
| football_shadow_scan | 12 | 12 | 168 | 168 |
| nba_prediction_board | 0 | 25 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 30.3–43.3 | 106 |
| football_settlement | 0.0–8.7 | 0 |
| tennis_prediction_board | 43.3–65.0 | 0 |
| nba_prediction_board | 8.7–26.0 | 25 |

Football: 106 credits over 12 scan days vs 72 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 13)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 106 | 54 | 66.2 | 252.8 | 971 | 0 | on pace to exceed cap (252.8 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 25 | 30 | 45.5 | 59.6 | 59 | 0 | on pace to exceed cap (59.6 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 95.4 | 93 | 0 | on pace to exceed cap (95.4 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
