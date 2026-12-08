# Odds API credit report — 2026-12 (generated 2026-12-08T07:04Z)

Account credits used this month (latest logged counter): **148** of 500
Naive month-end projection at the current rate: 574 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 30 | 49 | 24 | 32 |
| football_shadow_scan | 12 | 12 | 78 | 78 |
| nba_prediction_board | 0 | 16 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 18.7–26.7 | 49 |
| football_settlement | 0.0–5.3 | 0 |
| tennis_prediction_board | 26.7–40.0 | 0 |
| nba_prediction_board | 5.3–16.0 | 16 |

Football: 49 credits over 7 scan days vs 42 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 8)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 49 | 111 | 30.6 | 189.9 | 636 | 0 | on pace to exceed cap (189.9 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 16 | 39 | 29.1 | 62.0 | 31 | 0 | on pace to exceed cap (62.0 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 29 | 11 | 72.5 | 112.4 | 74 | 0 | on pace to exceed cap (112.4 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
