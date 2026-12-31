# Odds API credit report — 2026-12 (generated 2026-12-31T01:37Z)

Account credits used this month (latest logged counter): **408** of 500
Naive month-end projection at the current rate: 408 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 105 | 172 | 117 | 161 |
| football_shadow_scan | 13 | 13 | 357 | 357 |
| nba_prediction_board | 0 | 55 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 72.3–103.3 | 172 |
| football_settlement | 0.0–20.7 | 0 |
| tennis_prediction_board | 103.3–155.0 | 0 |
| nba_prediction_board | 20.7–62.0 | 55 |

Football: 172 credits over 29 scan days vs 174 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 31)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 172 | -12 | 107.5 | 172.0 | 1685 | 0 | on pace to exceed cap (172.0 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 55 | 0 | 100.0 | 55.0 | 165 | 0 | on plan |
| us_sports_board | 40 | 40 | 0 | 100.0 | 40.0 | 93 | 0 | on plan |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
