# Comparable measurements

The common period covers dates available in every retained result. A comparison includes intervening returns between shared dates. If there is no overlap, state that a common-period comparison is unavailable.

Compare distinct runs. If a later run opens at zero, compare_runs compounds returns from that inception close through the first shared close and between shared dates. One observation is insufficient to annualize. CAGR, sample volatility and Sharpe display zero. For get_run, dates filter rebalances by decision date and trades by fill date. Fees estimate turnover from target weights versus the prior book. Check price_basis on each trade page. With forward_adjusted, prices and shares use an adjusted scale.

Use `compare_runs` for common-period metrics and differing inputs, including recorded Optimizer hashes on your own runs. A standalone window may include a return earned before the first shared close. Continue with `include=["returns"]` and `next_offset` for aligned rows alone. For shortened ending weights, request `get_run` with `include=["latest"]` and the same date bounds. Never present full-period summary metrics as common-period results.

A shared display window is not a shared execution start. A strategy initialized years earlier enters a later window with prior state. Check each run's `assumptions`, which say the day it begins and why, with `inputs.start_date` and `inputs.start_rule`; if runs started on different dates, explain that limitation explicitly. When `limitations` says a result begins before some instruments had prices, its whole-period figures include a different portfolio: say so before comparing them. Starting a new run requires the user's request and available usage.

Check dates, rebalance cadence, unmodeled trading costs, Sharpe convention (`CAGR / volatility`, `rf = 0`) and Backfill usage before comparing results. Synthetic pre-inception returns are assumptions, not observed performance.
