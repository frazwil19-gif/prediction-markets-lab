# Odds API credit report — 2026-12 (generated 2026-12-10T09:24Z)

Account credits used this month (latest logged counter): **181** of 500
Naive month-end projection at the current rate: 561 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 38 | 61 | 40 | 56 |
| football_shadow_scan | 12 | 12 | 118 | 118 |
| nba_prediction_board | 0 | 20 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 23.3–33.3 | 61 |
| football_settlement | 0.0–6.7 | 0 |
| tennis_prediction_board | 33.3–50.0 | 0 |
| nba_prediction_board | 6.7–20.0 | 20 |

Football: 61 credits over 10 scan days vs 60 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 10)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 61 | 99 | 38.1 | 189.1 | 655 | 0 | on pace to exceed cap (189.1 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 20 | 35 | 36.4 | 62.0 | 44 | 0 | on pace to exceed cap (62.0 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 37 | 3 | 92.5 | 114.7 | 89 | 0 | on pace to exceed cap (114.7 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
