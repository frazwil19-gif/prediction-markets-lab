# Odds API credit report — 2026-12 (generated 2026-12-18T00:24Z)

Account credits used this month (latest logged counter): **283** of 500
Naive month-end projection at the current rate: 487 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 72 | 112 | 66 | 95 |
| football_shadow_scan | 12 | 12 | 218 | 218 |
| nba_prediction_board | 0 | 35 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 42.0–60.0 | 112 |
| football_settlement | 0.0–12.0 | 0 |
| tennis_prediction_board | 60.0–90.0 | 0 |
| nba_prediction_board | 12.0–36.0 | 35 |

Football: 112 credits over 16 scan days vs 96 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 18)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 112 | 48 | 70.0 | 192.9 | 990 | 0 | on pace to exceed cap (192.9 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 35 | 20 | 63.6 | 60.3 | 86 | 0 | on pace to exceed cap (60.3 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 68.9 | 93 | 0 | on pace to exceed cap (68.9 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
