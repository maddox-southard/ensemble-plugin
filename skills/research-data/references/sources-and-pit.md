# Sources and point-in-time cutoffs

Discover active sources at runtime with `search_data()`. Do not assume an own-key source is connected unless the server lists it as ready.

## Canonical IDs by domain

### Calendar periods and transforms

Calendar periods sum flows, average annualized rates and daily volumes, and use the last level for stocks. Unclassified measures use the last value, which may differ from a total. Summaries identify open periods and use the last complete period. Check period_status in points and CSV. Changes and standardized comparisons of grouped daily and weekly flows use averages per report. Use change for signed values and published growth rates. Keep growth rates at their native frequency. Check issues for ids omitted from rankings and CSV links.

### Macro, calendars and fiscal (included)

- **U.S. Economic Calendar (`calendar`)**: `calendar:all` returns this Eastern week across BLS, BEA, Census, FOMC, U.S. Treasury, EIA and Department of Labor. One `query` can name several releases, separated by commas: `CPI, jobs report, FOMC`. Pass `start_date` and optional `end_date` for custom inclusive Eastern windows. A date on the schedule does not confirm publication. After the final Eastern date, unconfirmed means evidence is missing. Released means publication was confirmed or official figures are present. Filter economic events with `search_data({ kind: "event", query: "CPI", types: ["BLS"] })`. Use `kind="event"` with symbols for next earnings dates and past releases. Cite issuer confirmation when shown and identify quote estimates.
- **Treasury yields (`treasury`)**: `treasury:par_yield_10y`, `treasury:par_yield_2m`, `treasury:real_yield_10y` (19 nominal and real tenors, posted the same afternoon), and `treasury:spread_10y_2y` and `treasury:spread_10y_3m` (ENSEMBLE calculations, percentage points).
- **NBER recessions (`nber`)**: `nber:recession` (monthly 0/1 with peak and trough dates). The dates were announced months later, so the monthly values are hindsight. `load_data` returns what had been announced by each date.
- **Treasury Fiscal Data (`treasury-fiscal`)**: `treasury-fiscal:debt_total`, `treasury-fiscal:tga_closing_balance`, `treasury-fiscal:auction_10y_bid_to_cover`, `treasury-fiscal:avg_rate_bills`.
- **New York Fed (`nyfed`)**: `nyfed:sofr`, `nyfed:effr`, `nyfed:tgcr`. Retain required reference-rate and non-affiliation notices.
- **BIS (`bis`)**: `bis:WS_CBPOL:D.US`, `bis:WS_CBPOL:M.US` (search via `search_data({ source: "bis", query: "policy rate" })`).
- **Federal Reserve Board (`fed-board`)**: `search_data({ source: "fed-board" })` (monetary-policy press releases and FOMC statements).
- **Department of Labor (`dol`)**: `dol:initial_sa`, `dol:continued_sa`, `dol:insured_unemployment`.
- **OFR (`ofr`)**: `ofr:fsi`, `ofr:fsi_credit`, `ofr:fsi_equity_valuation` (two-business-day lag).
- **ECB (`ecb`)**: `ecb:exr:d.usd.eur.sp00.a`, `ecb:exr:d.jpy.eur.sp00.a` (21 daily euro FX reference rates).
- **OECD (`oecd`)**: `oecd:cli_usa`, `oecd:cli_g7`, `oecd:cli_deu` (monthly composite leading indicators).
- **BLS (`bls`)** and **BEA (`bea`)**: `bls:CUSR0000SA0`, `bls:CUSR0000SA0L1E`, `bls:CES0000000001`, `bls:LNS14000000`, `bea:NIPA:T10101:1:Q`, `bea:NIPA:T20804:1:M`.
- **Census Bureau (`census`)**, **EIA (`eia`)**, **GovInfo (`govinfo`)**, **USDA Export Sales (`usda-fas`)**, **Japan e-Stat (`estat`)** and **Federal Register (`federalregister`)**: query via `search_data({ source: "<id>" })` (for example `census:MARTS:44X72:SM:SA`, `eia:PET.RWTC.D`, `usda-fas:corn:exports`, `estat:JP_CPI`).

### SEC filings, ownership, flows and positioning (included)

Use symbols to filter SEC filings and series. Sources without issuer filters cannot match those requests. For sec-ftd and sec-ownership, verify the identity of any suggested share class. A global rank limit applies across groups. Read each group separately for its own leaders.

SEC statement reads default to the unit with the latest eligible period, preferring USD on a tie. Financial tables prefer the currency with the most reported facts. Use unit to select a reported currency. Check annual gaps against the filings. Searches for gross margin, EBITDA and total debt may return components. Read the notice before combining them.

- **SEC EDGAR (`sec`)**: `search_data({ source: "sec", symbol: "AAPL", kind: "document", types: ["10-K"], query: "China" })` or fiscal tables like `sec:AAPL:financials`, or one line of them as a series, such as `sec:AAPL:free_cash_flow`. Read several issuers in one call and set `frequency="quarterly"` for quarters. Read `sec:AAPL:insiders` for 90 days of Form 4 trades by default or export them with `view="file"`. Also supports `CORRESP`, `UPLOAD`, `SC 13D` and `SC 13D/A`.
  Use `read_data` with a filing ID and `query` for passages or `section` for an item, statement or note. A table’s filing index is at its `metadata.filing_base` plus the unhyphenated accession, then `/<accession>-index.html`.
- **SEC Fails-to-Deliver (`sec-ftd`)**: `sec-ftd:SPY`, `sec-ftd:AAPL` (half-month settlement balances; reused symbols can refer to different securities over time).
- **SEC Ownership (`sec-ownership`)**: `sec-ownership:13f`, `sec-ownership:nport`, `sec-ownership:form4-buys`, `sec-ownership:form4-sales`, `sec-ownership:13d`, `sec-ownership:13g` with `rank_by="value"`. The rankable groups count disclosures. Search `source="sec-ownership"` with symbols for the largest 13F holders. The summary gives three holders. Use `view="points"` or `view="file"` for the stored 25. The reports describe quarter-end positions, generally filed within 45 days, and cover eligible SEC filers. For each holder use `previous_quarter_end`, `previous_shares` (as filed), `shares_change` (in current share units), `shares_change_status`, and `shares_change_reason`. For aggregate movement use `comparable_shares_change`, `comparable_filers`, and `excluded_filers`, with `excluded_reasons` for why comparisons were omitted. `new_positions`, `closed_positions`, and `not_reported_filers` count distinct outcomes. `reported_shares_total`, `previous_reported_shares_total`, and `previous_reporting_managers` describe each quarter independently. Changes can reflect transfers and corporate actions. `split_factor` converts prior share units to current units. `security_change_source` cites a verified one-for-one replacement.
- **SEC Fund Flows (`sec-funds`)**: `sec-funds:S000101292:net_flow` (monthly USD ETF net flows from Form N-PORT Item B.6).
- **France AMF Short Positions (`amf-shorts`)**: `amf-shorts:all` with `rank_by="value"` or `amf-shorts:isin:FR0013176526` (positions at or above 0.5% under Open Licence 2.0).
- **CFTC (`cftc`)**: `cftc:commodities`, `cftc:financial`, `cftc:disaggregated` with `rank_by="absolute_z_score"` and `lookback_years=3`. Read returned contract IDs for dated positions. From Dec 14, 2026, Monday and Wednesday positions normally publish Wednesday and Friday, respectively. Earlier reports were weekly.

### Catalysts and policy (included)

- **ClinicalTrials.gov (`clinicaltrials`)**: `search_data({ source: "clinicaltrials", symbols: ["MRNA","VRTX"], kind: "document" })` and `clinicaltrials:study:NCT04470427`.
- **openFDA (`fda`)**: `types: ["drugsfda", "enforcement"]`; IDs like `fda:drugsfda:NDA021436:ORIG-1` or `fda:enforcement:<recall>`. Keep the NDA or BLA prefix on the application number.
- **USAspending (`usaspending`)**: `types: ["award"]`; Defense and Army Corps awards carry a 90-day reporting delay.

### Optional BYOK sources (when enabled and connected on the Data tab)

- **Massive (`massive`)**: `massive:quote:SPY`, `massive:bars:SPY`, `massive:options:SPY`, plus ticker news and financials. Coverage and delay depend on the user's own Massive subscription.
- **FRED (`fred`)**: `fred:UNRATE`, `fred:CPIAUCSL`, `fred:DGS10`. Supports ALFRED `as_of` vintages; third-party copyrighted series require the user's personal-use acknowledgment on the Data tab.
- **FINRA (`finra`)**: search short interest by ticker. A free individual credential supports non-commercial use. The short-interest read includes shares short, days to cover and change history.
- **Congress.gov (`congress`)** and **Regulations.gov (`regulations`)**: query via `search_data({ source: "<id>" })`.

## Anti-lookahead `as_of` rules

- For read_data, use as_of=YYYY-MM-DD through the end of the Eastern day for series. An ISO timestamp with a UTC offset is valid only when every ID is for SEC data, earnings releases, transcripts, news or equity catalyst documents. For example, use `2026-12-08T09:15:00-05:00` for an SEC filing.
- SEC EDGAR enforces verified acceptance timestamps; delayed staff letters use their dissemination date at Eastern day end. Derived fourth-quarter financials carry the later filing date. In a Backtest, `load_data` gives each SEC value as first filed, never as restated later, from the first US close after EDGAR accepted the filing.
- ClinicalTrials.gov excludes records whose latest posted update date is after `as_of`. openFDA uses action/report date at Eastern day end. USAspending excludes undated modifications and applies the 90-day Defense reporting lag.
- `fed-board` and `federalregister` use the end of the Eastern publication day. `govinfo` also excludes packages modified after the cutoff or missing a modification date.
- FRED uses ALFRED vintage history when `as_of` is supplied.
- Any source lacking vintage history returns `as_of_unsupported` for that ID in `issues`. Do not fabricate historical observations or substitute revised data.

## Output views

- `view="summary"` (default): latest value, period changes, population z-score, midrank percentile, sample range and short cited document passages when `query` is provided.
- `view="points"`: up to 120 dated observations per call in compact columns.
- `view="full_text"`: one document page up to 12,000 characters; advance `offset` by the returned text length.
- `view="file"`: private CSV download (attaches an inline CSV resource for compact exports and a short-lived signed download URL).
- Fund N-PORT reports: `full_text` returns a condensed summary, not paged text. Use `points` (advance `offset` by positions) or `file` without `limit` for every position (one signed link per report). Reading 2-8 reports returns their overlap, matched on ISIN or CUSIP. A summary without `as_of` uses today's catalog classifications. It shows long-stock `sector_weights` as a share of net assets when at least half of long-stock value is classified. `equity_classified_pct` is the share of long-stock value classified. Historical reads omit today's sectors. `rate_sensitivity.filed_dv100` preserves the filed 100 bp value changes by currency and maturity. Plain long USD bond exposure also supports a signed rise scenario as a percent of net assets. Points and CSV rows carry `maturity_date` and `coupon_pct` where filed.

## Routing and credential boundaries

- Each source supports `enabled` (default broad discovery), `explicit` (direct query by ID or `source` only) and `disabled` (`source_paused`).
- Never ask for, accept, echo or store a provider API key in chat. Direct users to the Data tab in the ENSEMBLE web app to save keys, acknowledge provider terms or adjust routing.

Agency symbol searches use names and known aliases. Check each sponsor or recipient because names can overlap and subsidiaries may be missing. Use symbols for the contractor and query for the program. Search FDA approvals by drug and check the label for indications. Completed trials with results require both conditions. For either condition, say completed or with results. Fed releases announce minutes and economic projections. Follow the announcement citation for the full publication. Retained Federal Register issues may have gaps.
