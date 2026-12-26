# Odds API credit report — 2026-12 (generated 2026-12-26T01:02Z)

Account credits used this month (latest logged counter): **358** of 500
Naive month-end projection at the current rate: 427 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 92 | 146 | 94 | 133 |
| football_shadow_scan | 13 | 13 | 297 | 297 |
| nba_prediction_board | 0 | 51 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 60.7–86.7 | 146 |
| football_settlement | 0.0–17.3 | 0 |
| tennis_prediction_board | 86.7–130.0 | 0 |
| nba_prediction_board | 17.3–52.0 | 51 |

Football: 146 credits over 24 scan days vs 144 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 26)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 146 | 14 | 91.2 | 174.1 | 1466 | 0 | on pace to exceed cap (174.1 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 51 | 4 | 92.7 | 60.8 | 145 | 0 | on pace to exceed cap (60.8 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 47.7 | 93 | 0 | on pace to exceed cap (47.7 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
