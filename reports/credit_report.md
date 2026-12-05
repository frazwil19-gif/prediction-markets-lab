# Odds API credit report — 2026-12 (generated 2026-12-05T02:52Z)

Account credits used this month (latest logged counter): **76** of 500
Naive month-end projection at the current rate: 471 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 17 | 28 | 13 | 17 |
| football_shadow_scan | 9 | 9 | 41 | 41 |
| nba_prediction_board | 0 | 8 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 11.7–16.7 | 28 |
| football_settlement | 0.0–3.3 | 0 |
| tennis_prediction_board | 16.7–25.0 | 0 |
| nba_prediction_board | 3.3–10.0 | 8 |

Football: 28 credits over 4 scan days vs 24 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 5)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 28 | 132 | 17.5 | 173.6 | 387 | 0 | on pace to exceed cap (173.6 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 8 | 47 | 14.5 | 49.6 | 18 | 0 | on plan |
| us_sports_board | 40 | 14 | 26 | 35.0 | 86.8 | 29 | 0 | on pace to exceed cap (86.8 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
