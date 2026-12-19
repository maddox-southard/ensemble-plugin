# Comparable measurements

The common period runs from the latest start date to the earliest end date across the compared runs. If there is no overlap, state that a common-period comparison is unavailable.

Use `compare_runs` for common-period metrics and differing inputs, or call `get_run` separately with identical `start_date` and `end_date` parameters. Never present full-period summary metrics as common-period results.

A shared display window is not a shared execution start. A strategy initialized years earlier enters a later window with prior state. Check each run's `assumptions`, which say the day it begins and why, with `inputs.start_date` and `inputs.start_rule`; if runs started on different dates, explain that limitation explicitly. When `limitations` says a result begins before some instruments had prices, its whole-period figures include a different portfolio: say so before comparing them. Starting a new run requires the user's request and available usage.

Check dates, rebalance cadence, unmodeled trading costs, Sharpe convention (`CAGR / volatility`, `rf = 0`) and Backfill usage before comparing results. Synthetic pre-inception returns are assumptions, not observed performance.
