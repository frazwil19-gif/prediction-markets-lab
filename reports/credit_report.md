# Odds API credit report — 2026-12 (generated 2026-12-24T01:20Z)

Account credits used this month (latest logged counter): **343** of 500
Naive month-end projection at the current rate: 443 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 87 | 136 | 87 | 125 |
| football_shadow_scan | 13 | 13 | 277 | 277 |
| nba_prediction_board | 0 | 47 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 56.0–80.0 | 136 |
| football_settlement | 0.0–16.0 | 0 |
| tennis_prediction_board | 80.0–120.0 | 0 |
| nba_prediction_board | 16.0–48.0 | 47 |

Football: 136 credits over 22 scan days vs 132 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 24)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 136 | 24 | 85.0 | 175.7 | 1302 | 0 | on pace to exceed cap (175.7 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 47 | 8 | 85.5 | 60.7 | 140 | 0 | on pace to exceed cap (60.7 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 51.7 | 93 | 0 | on pace to exceed cap (51.7 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
