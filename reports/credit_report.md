# Odds API credit report — 2026-12 (generated 2026-12-27T00:32Z)

Account credits used this month (latest logged counter): **366** of 500
Naive month-end projection at the current rate: 420 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 95 | 152 | 97 | 136 |
| football_shadow_scan | 13 | 13 | 307 | 307 |
| nba_prediction_board | 0 | 52 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 63.0–90.0 | 152 |
| football_settlement | 0.0–18.0 | 0 |
| tennis_prediction_board | 90.0–135.0 | 0 |
| nba_prediction_board | 18.0–54.0 | 52 |

Football: 152 credits over 25 scan days vs 150 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 27)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 152 | 8 | 95.0 | 174.5 | 1493 | 0 | on pace to exceed cap (174.5 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 52 | 3 | 94.5 | 59.7 | 153 | 0 | on pace to exceed cap (59.7 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 45.9 | 93 | 0 | on pace to exceed cap (45.9 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
