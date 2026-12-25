# Completion and recovery

`create_backtest`, `run_backtest`, `get_backtest` and `get_run` hold the call open for up to 45 seconds and return the finished result. Most builds and runs finish inside one call. If the work needs longer, the reply has its current status and a `notice` naming the one call that keeps waiting. Make that call. Do not create or run the same thing again, and do not check repeatedly on a timer. If it is still running after three such calls, report its status, ID and `url` so the user can open it later.

A timeout or lost response does not prove nothing ran. Repeat the same request. `create_backtest` returns the first build for ten minutes, and `run_backtest` returns the first run while it is still queued or running, without a second build, run or charge. With the same `request_key` either one returns the first at any time, so send a `request_key` on any run you might have to repeat. A repeated `run_backtest` without a key after the first run finished is a new run. For anything else, check with `list_backtests`, `get_run` or `list_optimizers` before writing again.

Results arrive as a digest. `rows` says how many daily returns, allocations, rebalances, trades and price dates are stored behind it. Read only what the question needs with `get_run(run_id, include=[...], limit, offset)` and continue from `next_offset`. A shortened first page of daily rows may carry `download.url`, a CSV of the daily returns (and weights, for allocation or positions) open for ten minutes without a login; page for anything else or when there is no link. `get_backtest(include=["script"])` adds the code. When a reply was shortened, `notice` names what is missing and the exact call that returns it.

Reconnect on auth errors (`get_account` confirms identity), correct invalid arguments, and surface stored execution errors directly.

If `create_backtest` lacks the required `script` argument, refresh tool discovery before continuing. Put the whole script in `script`. Reserve `prompt` for the user's own words. ENSEMBLE never writes the script for you.

`create_optimizer` checks your class, tries it on sample returns and saves it, all within the call. It is free.
