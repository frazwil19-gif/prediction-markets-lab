# Odds API credit report — 2026-12 (generated 2026-12-16T09:30Z)

Account credits used this month (latest logged counter): **273** of 500
Naive month-end projection at the current rate: 529 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 69 | 108 | 57 | 81 |
| football_shadow_scan | 12 | 12 | 198 | 198 |
| nba_prediction_board | 0 | 32 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 37.3–53.3 | 108 |
| football_settlement | 0.0–10.7 | 0 |
| tennis_prediction_board | 53.3–80.0 | 0 |
| nba_prediction_board | 10.7–32.0 | 32 |

Football: 108 credits over 15 scan days vs 90 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 16)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 108 | 52 | 67.5 | 209.2 | 971 | 0 | on pace to exceed cap (209.2 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 32 | 23 | 58.2 | 62.0 | 83 | 0 | on pace to exceed cap (62.0 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 77.5 | 93 | 0 | on pace to exceed cap (77.5 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
