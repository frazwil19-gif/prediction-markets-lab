# Odds API credit report — 2026-12 (generated 2026-12-03T20:59Z)

Account credits used this month (latest logged counter): **48** of 500
Naive month-end projection at the current rate: 496 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 11 | 19 | 13 | 17 |
| football_shadow_scan | 6 | 6 | 34 | 34 |
| nba_prediction_board | 0 | 5 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 7.0–10.0 | 19 |
| football_settlement | 0.0–2.0 | 0 |
| tennis_prediction_board | 10.0–15.0 | 0 |
| nba_prediction_board | 2.0–6.0 | 5 |

Football: 19 credits over 3 scan days vs 18 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 3)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 19 | 141 | 11.9 | 196.3 | 90 | 0 | on pace to exceed cap (196.3 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 5 | 50 | 9.1 | 51.7 | 14 | 0 | on plan |
| us_sports_board | 40 | 9 | 31 | 22.5 | 93.0 | 25 | 0 | on pace to exceed cap (93.0 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
