# ENSEMBLE

Screen stocks, ETFs, mutual funds and crypto, query market data, and backtest strategies your assistant writes.

[ENSEMBLE](https://www.ensemble.markets) is investment research software. This plugin connects your assistant to your ENSEMBLE account, so you can ask it for research and keep every Backtest.

- **Screener:** find stocks, ETFs, mutual funds and crypto by exposure, structure, tax treatment and price history, with filing citations.
- **Data:** query official U.S. release calendars, economic series, SEC filings and futures positioning.
- **Backtests:** describe a strategy. Your assistant writes the code, and ENSEMBLE runs it, saves it and returns the chart and metrics. Change a setting and rerun it, compare runs, or refresh through newer data.

## Install

You sign in to ENSEMBLE in your browser the first time you use it. Start a 7-day free trial with unlimited research on Plus at $33/month or Pro at $99/month. Cancel anytime before renewal. No overage charges.

### Claude Code

```sh
claude plugin marketplace add maddox-southard/ensemble-plugin
claude plugin install ensemble@ensemble
```

Then run `/mcp` inside Claude Code, choose ENSEMBLE and sign in.

### Claude on the web, desktop and mobile

Open [ENSEMBLE in the Claude directory](https://claude.ai/directory/connectors/ensemble) and choose **Connect to Claude**.

### ChatGPT

Open [ENSEMBLE in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6acd668e7f148191a61b97d3d4f7a2d8) and choose **Install plugin**.

### Cursor

Open [the connection page](https://www.ensemble.markets/learn/clients), select Cursor and choose **Add to Cursor**. That adds the connection. To install the skills too, clone this repository into Cursor's local plugin folder and reload the window:

```sh
git clone https://github.com/maddox-southard/ensemble-plugin ~/.cursor/plugins/local/ensemble
```

### Gemini CLI

```sh
gemini extensions install https://github.com/maddox-southard/ensemble-plugin
```

Then run `/mcp auth ensemble` inside Gemini CLI to sign in.

### Antigravity

```sh
agy plugin install https://github.com/maddox-southard/ensemble-plugin
```

### Other clients

Add this address as a remote MCP server (Streamable HTTP, OAuth sign-in):

```text
https://api.ensemble.markets/mcp
```

## Try asking

- Find unlevered U.S. stock ETFs with fees below 0.15% and at least 10 years of price history.
- Compare the 2-year and 10-year U.S. Treasury yields over the past year. Cite the data source.
- Backtest a strategy that holds SPY above its 200-day moving average and BIL otherwise. Compare it with buy-and-hold SPY.

## What the plugin contains

The plugin contains one remote connection and four research skills.

- One remote MCP server, `https://api.ensemble.markets/mcp`. Your assistant sends it the requests it makes on your behalf, such as a screen, a data question or the code of a strategy. ENSEMBLE returns the results. You sign in through your browser, so the plugin holds no key or password.
- Skills, which are written instructions that tell the assistant how to use ENSEMBLE. They are listed below.

- **inspect-compare-research:** Inspect and compare saved ENSEMBLE Backtests and runs using their actual inputs, coverage dates, Backfills and common-period metrics.
- **research-data:** Discover active ENSEMBLE Data sources, check three-state agent routing and source health, query macro, SEC filings and holders, stock events, CFTC positioning and connected data with point-in-time as_of cutoffs, and preserve citations and coverage limits.
- **run-backtests:** Write a strategy as Python and run it as an ENSEMBLE Backtest, change Settings and rerun, Refresh through newer data, delete a saved Backtest on request, and save reusable Optimizers and Backfills within account limits.
- **screen-assets:** Use the ENSEMBLE Screener and Data sources to search stocks, ETFs, mutual funds and crypto, inspect filings and exposures, and query official economic calendars, macro series and SEC filings.

Your assistant can read your ENSEMBLE profile, plan usage and saved research. When you ask, it can create, rerun and refresh Backtests, relabel results, and create, change and delete Optimizers and Backfills. A new Backtest replaces earlier failed attempts with the same name. With your approval, your assistant can send product feedback to ENSEMBLE and check the status of your reports.

When you ask, `delete_backtest` removes a saved Backtest, its code and all its results from your account. Individual runs stay with the Backtest until you delete it. You cannot undo deletion or recover a used strategy slot. ENSEMBLE purges the stored Backtest after 30 days.

The plugin cannot reach a brokerage account, place a trade or buy a subscription. The [privacy policy](https://www.ensemble.markets/privacy) explains what ENSEMBLE keeps.

## Limits

Data coverage varies. Backtests are hypothetical, exclude unmodeled costs and do not predict future returns. ENSEMBLE never trades or moves money.

## Help

- [Documentation](https://www.ensemble.markets/learn/clients)
- [Support](https://www.ensemble.markets/support) or support@ensemble.markets
- [Privacy policy](https://www.ensemble.markets/privacy)
- [Terms of service](https://www.ensemble.markets/terms)

This repository is generated from ENSEMBLE's source, so please send problems and suggestions to support instead of opening a pull request.

## License

The files in this repository are available under the [MIT license](LICENSE). The license does not cover the ENSEMBLE service, name or logo. Use of the service follows the terms of service.
