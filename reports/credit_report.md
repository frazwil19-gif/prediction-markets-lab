# Odds API credit report — 2026-11 (generated 2026-11-29T01:58Z)

Account credits used this month (latest logged counter): **425** of 500
Naive month-end projection at the current rate: 440 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| clv_capture | 0 | 0 | 6 | 6 |
| football_daily_scan | 92 | 142 | 112 | 164 |
| football_shadow_scan | 25 | 24 | 315 | 315 |
| market_probe_c3 | 0 | 0 | 757 | 1514 |
| nba_prediction_board | 0 | 55 | 0 | 0 |
| tennis_prediction_board | 44 | 44 | 3 | 3 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 67.7–96.7 | 142 |
| football_settlement | 0.0–19.3 | 0 |
| tennis_prediction_board | 96.7–145.0 | 44 |
| nba_prediction_board | 19.3–58.0 | 55 |

Football: 142 credits over 28 scan days vs 168 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-11, day 29)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 142 | 18 | 88.8 | 146.9 | 1704 | 0 | on plan |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 44 | 106 | 29.3 | 45.5 | 98 | 1 | under-used (projected 45.5 of 150); candidate to release ~104 credits — review, no auto change |
| nba_prediction_board | 55 | 55 | 0 | 100.0 | 56.9 | 193 | 0 | on pace to exceed cap (56.9 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 41.4 | 102 | 0 | on pace to exceed cap (41.4 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
