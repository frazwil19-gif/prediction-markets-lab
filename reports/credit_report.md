# Odds API credit report — 2026-12 (generated 2026-12-06T02:15Z)

Account credits used this month (latest logged counter): **100** of 500
Naive month-end projection at the current rate: 517 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 23 | 37 | 13 | 17 |
| football_shadow_scan | 12 | 12 | 48 | 48 |
| nba_prediction_board | 0 | 11 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 14.0–20.0 | 37 |
| football_settlement | 0.0–4.0 | 0 |
| tennis_prediction_board | 20.0–30.0 | 0 |
| nba_prediction_board | 4.0–12.0 | 11 |

Football: 37 credits over 5 scan days vs 30 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 6)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 37 | 123 | 23.1 | 191.2 | 545 | 0 | on pace to exceed cap (191.2 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 11 | 44 | 20.0 | 56.8 | 25 | 0 | on pace to exceed cap (56.8 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 20 | 20 | 50.0 | 103.3 | 59 | 0 | on pace to exceed cap (103.3 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
