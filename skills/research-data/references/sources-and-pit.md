# Sources and point-in-time cutoffs

Discover active sources at runtime with `search_data()`. Do not assume an own-key source is connected unless the server lists it as ready.

## Canonical IDs by domain

### Calendar periods and transforms

Calendar periods sum flows, average annualized rates and daily volumes, and use the last level for stocks. Unclassified measures use the last value, which may differ from a total. Summaries identify open periods and use the last complete period. Check period_status in points and CSV. Changes and standardized comparisons of grouped daily and weekly flows use averages per report. Use change for signed values and published growth rates. Keep growth rates at their native frequency. Check issues for ids omitted from rankings and CSV links.

### Macro, calendars and fiscal (included)

- **U.S. Economic Calendar (`calendar`)**: `calendar:all` returns this Eastern week across BLS, BEA, Census, FOMC, U.S. Treasury, EIA and Department of Labor. Pass `start_date` and optional `end_date` for custom inclusive Eastern windows. A date on the schedule does not confirm publication. After the final Eastern date, unconfirmed means evidence is missing. Released means publication was confirmed or official figures are present. Filter events with `search_data({ kind: "event", query: "CPI", types: ["BLS"] })`.
- **Treasury H.15 (`treasury`)**: `treasury:par_yield_10y`, `treasury:par_yield_2y`, `treasury:real_yield_10y` (16 nominal and real tenors).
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

SEC statement reads default to the unit with the latest eligible period, preferring USD on a tie. Use unit to select a reported currency. Check annual gaps against the filings. Searches for gross margin, EBITDA and total debt may return components. Read the notice before combining them.

- **SEC EDGAR (`sec`)**: `search_data({ source: "sec", symbol: "AAPL", kind: "document", types: ["10-K"], query: "China" })` or reported financials like `sec:AAPL:Revenues`. Also supports `CORRESP`, `UPLOAD`, `SC 13D` and `SC 13D/A`.
  When SEC search reports a partial text search, use read_data with the filing id and query to search the full document.
- **SEC Fails-to-Deliver (`sec-ftd`)**: `sec-ftd:SPY`, `sec-ftd:AAPL` (half-month settlement balances; reused symbols can refer to different securities over time).
- **SEC Ownership (`sec-ownership`)**: `sec-ownership:13f`, `sec-ownership:nport`, `sec-ownership:form4-buys`, `sec-ownership:form4-sales`, `sec-ownership:13d`, `sec-ownership:13g` with `rank_by="value"`. These are stored snapshot disclosure counts, not share counts, stake sizes or flows.
- **SEC Fund Flows (`sec-funds`)**: `sec-funds:S000101292:net_flow` (monthly USD ETF net flows from Form N-PORT Item B.6).
- **France AMF Short Positions (`amf-shorts`)**: `amf-shorts:all` with `rank_by="value"` or `amf-shorts:isin:FR0013176526` (positions at or above 0.5% under Open Licence 2.0).
- **CFTC (`cftc`)**: `cftc:commodities`, `cftc:financial`, `cftc:disaggregated` with `rank_by="absolute_z_score"` and `lookback_years=3`. Read returned contract IDs for dated positions. From Dec 14, 2026, Monday and Wednesday positions normally publish Wednesday and Friday, respectively. Earlier reports were weekly.

### Catalysts and policy (included)

- **ClinicalTrials.gov (`clinicaltrials`)**: `search_data({ source: "clinicaltrials", symbols: ["MRNA","VRTX"], kind: "document" })` and `clinicaltrials:study:NCT04470427`.
- **openFDA (`fda`)**: `types: ["drugsfda", "enforcement"]`; IDs like `fda:drugsfda:021436:ORIG-1` or `fda:enforcement:<recall>`.
- **USAspending (`usaspending`)**: `types: ["award"]`; Defense and Army Corps awards carry a 90-day reporting delay.

### Optional BYOK sources (when enabled and connected on the Data tab)

- **Massive (`massive`)**: `massive:quote:SPY`, `massive:bars:SPY`, `massive:options:SPY`, plus ticker news and financials. Coverage and delay depend on the user's own Massive subscription.
- **FRED (`fred`)**: `fred:UNRATE`, `fred:CPIAUCSL`, `fred:DGS10`. Supports ALFRED `as_of` vintages; third-party copyrighted series require the user's personal-use acknowledgment on the Data tab.
- **Congress.gov (`congress`)** and **Regulations.gov (`regulations`)**: query via `search_data({ source: "<id>" })`.

## Anti-lookahead `as_of` rules

- `as_of` accepts `YYYY-MM-DD` (Eastern calendar day through `23:59:59.999999`) or an ISO timestamp with explicit offset (for example `2026-12-08T09:15:00-05:00`).
- SEC EDGAR enforces verified acceptance timestamps; delayed staff letters use their dissemination date at Eastern day end. Derived fourth-quarter financials carry the later filing date.
- ClinicalTrials.gov excludes records whose latest posted update date is after `as_of`. openFDA uses action/report date at Eastern day end. USAspending excludes undated modifications and applies the 90-day Defense reporting lag.
- `fed-board` and `federalregister` use the end of the Eastern publication day. `govinfo` also excludes packages modified after the cutoff or missing a modification date.
- FRED uses ALFRED vintage history when `as_of` is supplied.
- Any source lacking vintage history returns `as_of_unsupported` for that ID in `issues`. Do not fabricate historical observations or substitute revised data.

## Output views

- `view="summary"` (default): latest value, period changes, population z-score, midrank percentile, sample range and short cited document passages when `query` is provided.
- `view="points"`: up to 120 dated observations per call in compact columns.
- `view="full_text"`: one document page up to 12,000 characters; advance `offset` by the returned text length.
- `view="file"`: private CSV download (attaches an inline CSV resource for compact exports and a short-lived signed download URL).

## Routing and credential boundaries

- Each source supports `enabled` (default broad discovery), `explicit` (direct query by ID or `source` only) and `disabled` (`source_paused`).
- Never ask for, accept, echo or store a provider API key in chat. Direct users to the Data tab in the ENSEMBLE web app to save keys, acknowledge provider terms or adjust routing.

Agency symbol searches use names and known aliases. Check each sponsor or recipient because names can overlap and subsidiaries may be missing. Use symbols for the contractor and query for the program. Search FDA approvals by drug and check the label for indications. Completed trials with results require both conditions. For either condition, say completed or with results. Fed releases announce minutes and economic projections. Follow the announcement citation for the full publication. Retained Federal Register issues may have gaps.
