# Odds API credit report — 2026-12 (generated 2026-12-14T09:28Z)

Account credits used this month (latest logged counter): **259** of 500
Naive month-end projection at the current rate: 574 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 69 | 108 | 45 | 63 |
| football_shadow_scan | 12 | 12 | 178 | 178 |
| nba_prediction_board | 0 | 28 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 32.7–46.7 | 108 |
| football_settlement | 0.0–9.3 | 0 |
| tennis_prediction_board | 46.7–70.0 | 0 |
| nba_prediction_board | 9.3–28.0 | 28 |

Football: 108 credits over 13 scan days vs 78 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 14)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 108 | 52 | 67.5 | 239.1 | 971 | 0 | on pace to exceed cap (239.1 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 28 | 27 | 50.9 | 62.0 | 70 | 0 | on pace to exceed cap (62.0 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 88.6 | 93 | 0 | on pace to exceed cap (88.6 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
