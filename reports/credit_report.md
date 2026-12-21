# Odds API credit report — 2026-12 (generated 2026-12-21T00:21Z)

Account credits used this month (latest logged counter): **327** of 500
Naive month-end projection at the current rate: 483 (shadow football tiers throttle themselves before the reserve; see config/api_budget.json football_shadow_tiers)

| Consumer | Paid calls | Credits charged | Skipped (gate/floor) | Credits saved (est.) |
|---|---|---|---|---|
| football_daily_scan | 86 | 134 | 70 | 100 |
| football_shadow_scan | 13 | 13 | 247 | 247 |
| nba_prediction_board | 0 | 40 | 0 | 0 |

| Consumer | Plan A to date | Actual to date |
|---|---|---|
| football_daily_scan | 49.0–70.0 | 134 |
| football_settlement | 0.0–14.0 | 0 |
| tennis_prediction_board | 70.0–105.0 | 0 |
| nba_prediction_board | 14.0–42.0 | 40 |

Football: 134 credits over 19 scan days vs 114 if ungated (pre-Plan-A 6/day).

credits_saved_estimate = markets x regions of each skipped odds call; settlement scores and research calls are not in the shared ledger yet (account counter covers them).

## Credit utilisation review (2026-12, day 21)

| Consumer | Allocation | Consumed | Unused | Util % | Proj. month-end | Predictions | Qualifying bets | Recommendation |
|---|---|---|---|---|---|---|---|---|
| football_daily_scan | 160 | 134 | 26 | 83.8 | 197.8 | 1302 | 0 | on pace to exceed cap (197.8 > 160); budget guard will stop it — review |
| football_settlement | 20 | 0 | 20 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| tennis_prediction_board | 150 | 0 | 150 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| nba_prediction_board | 55 | 40 | 15 | 72.7 | 59.0 | 112 | 0 | on pace to exceed cap (59.0 > 55); budget guard will stop it — review |
| us_sports_board | 40 | 40 | 0 | 100.0 | 59.0 | 93 | 0 | on pace to exceed cap (59.0 > 40); budget guard will stop it — review |
| pre_close_capture | 25 | 0 | 25 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |
| clv_capture | 100 | 0 | 100 | 0.0 | 0.0 | 0 | 0 | idle so far (fixture gate / season not started / nothing to settle) — not evidence of over-allocation; review at month end |

Early-month projections are noisy; season starts (NBA 20 Oct) change the picture. Recommendations are advisory — any cap change is a versioned config change approved by Fraser.
