# Odds API credit report — 2026-12 (generated 2026-12-01T09:50Z)

Account credits used this month (latest logged counter): **7** of 500
Naive month-end projection at the current rate: 217 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 2 | 4 | 4 | 5 |
| football_shadow_scan | 1 | 1 | 9 | 9 |
| nba_prediction_board | 0 | 1 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 2.3–3.3 | 4 |
| football_settlement | 0.0–0.7 | 0 |
| tennis_prediction_board | 3.3–5.0 | 0 |
| nba_prediction_board | 0.7–2.0 | 1 |

Football: 4 credits over 1 scan days vs 6 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 1)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 4 | 156 | 2.5 | 124.0 | 40 | 0 | on plan |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 1 | 54 | 1.8 | 31.0 | 8 | 0 | on plan |
| us_sports_board | 40 | 1 | 39 | 2.5 | 31.0 | 9 | 0 | on plan |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
