---
description: "DRAFT task list for 002-revenue-schema-drift (not reviewed, not committed)"
---

# Tasks: yfinance income statement no longer has `TotalRevenue`

**Status**: DRAFT written 2026-12-29 from a diagnosis made in the ai_FinAdvisor project. Not reviewed, not committed.
**Format**: same as `specs/001-mcp-server/tasks.md` (`[ID] [P?] [Story] Description`, paths from repo root).

## Problem

`FinRatioAnalysis` reads the income-statement row `TotalRevenue` at 11 places in
`FinRatioAnalysis/FinRatioAnalysis.py` (lines 206, 226, 229, 392-393, 585, 588, 604, 622, 760, 790):
gross margin, operating margin, net profit margin, revenue CAGR, asset and receivable turnover,
FCF margin, DSO, and the Altman Z-score. With yfinance 1.1.0 that row is no longer in
`Ticker.get_income_stmt(freq="yearly")`, so every one of those raises `KeyError('TotalRevenue')`.

## Evidence (probe run 2026-12-29, yfinance 1.1.0, annual statements)

- 18 of 18 tickers lack `TotalRevenue`: AAPL, MSFT, NVDA, JPM, V, BRK-B, JNJ, PFE, XOM, NEE, KO, PG, WMT,
  CAT, BA, PLD, GOOGL, LIN (tech, bank, payments, insurance, healthcare, energy, utilities, staples,
  industrials, real estate, communications, materials). Not sector-specific.
- All 18 have `OperatingRevenue`, `NetIncome`; all except JPM and BRK-B have `GrossProfit` and
  `OperatingIncome` (the known bank/financials gap, a different problem).
- `get_income_stmt(freq="yearly", pretty=True)` has no `Total Revenue` either, so it is not a naming style.
- `Ticker.info["totalRevenue"]` is present for all 18 (a trailing figure, not a per-period series).
- Downstream effect: ai_FinAdvisor's 8 nightly e2e tests in `tests/test_asset_selection_integration.py`
  fail with `Missing accounting data ('TotalRevenue')` (CI since 2026-12-22, reproduced locally).

**Not yet known** (tasks below settle them): whether Yahoo or yfinance made the change; whether
quarterly statements (`freq="quarterly"`) also lack the row; whether `OperatingRevenue` equals total
revenue for every company (it may not for banks, insurers, companies with large non-operating income).

---

## Findings (2026-12-29)

**Cause.** The pinned yfinance version, not missing data. `TotalRevenue` is absent on every version tested
(1.1.0, 1.2.0, 1.2.2, 1.3.0, 1.4.0, 1.4.1, 1.5.1, 1.5.2, 1.6.0, 1.7.0, 1.8.0) and present on 1.9.0
(released 2026-12-17). 1.2.1 was not tested. 1.9.0 reads it from a new Yahoo key (`EQ2CG`), noted in its
`const.py` as matching reported total revenue. Since older versions used to work, Yahoo most likely changed.

**T001 done.** Require `yfinance>=1.9.0`.

**T002 done.** On 1.9.0, 18 tickers (yearly and quarterly) have `TotalRevenue`. Ratio methods still raise
`KeyError` for banks and insurers, and for a few others: PLD capex, XOM depreciation, AAPL quarterly
interest expense, JNJ quarterly retained earnings, NVDA and GOOGL yearly total liabilities, and
`Inventory` for JPM, V, BRK-B, PLD, AIG. These also fail on 1.1.0, so they are older gaps (see 001 T064).

**T003 open, owner to decide.** `OperatingRevenue` is not a safe substitute. Differences from
`TotalRevenue` above 0.5% (largest period): V 30.1%, BRK-B 22.5%, JPM 7.8%, AIG 0.8%.
Recommendation: no fallback. Keep the version floor and raise a clear error. That drops T004(b), T006
and T007.

**T005 done.** Canary added: 8 cases fail on 1.1.0.

**T008** not needed: no new drift beyond `TotalRevenue`.

**ai_FinAdvisor.** Its lock has yfinance 1.1.0. A dry run of `uv lock --upgrade-package yfinance` resolves
1.9.0, so it can upgrade without waiting for a library release.

---

## Phase 1: Diagnose (decides how the fix is shaped)

- [x] **T001** [P] Find out which layer changed: in a scratch environment (not the project env) install an
  older `yfinance` and check whether `get_income_stmt` still has `TotalRevenue`. Record the last good
  and first bad version and the result in this file. Outcome decides whether to also pin or warn
  about a yfinance version range in `pyproject.toml`.
- [x] **T002** [P] Run the same field probe for `freq="quarterly"` on the same 18 tickers (and the cash-flow
  and balance-sheet rows the library reads: find them with `grep -n "self.cash_flow\|self.balance_sheet"`).
  Record which fields are missing. `fcfMarginSlope` in ai_FinAdvisor reads quarterly data.
- [ ] **T003** Decide the substitute for `TotalRevenue`: compare `OperatingRevenue` with reported total
  revenue for a mixed sample (at least one bank, one insurer, one company with large interest or
  other income). **Decision needed from the library owner**: use `OperatingRevenue` as the fallback
  everywhere, only for non-financials, or rebuild total revenue from other rows. Write the
  decision and its caveat in this file and in the docstring of the helper in T006.

**Checkpoint**: T001-T003 answered in writing here.

---

## Phase 2: Tests first (red before green)

- [ ] **T004** [P] Offline unit tests in a new `tests/test_revenue_fallback.py` using small DataFrames in
  `tests/fixtures/`: (a) statement with `TotalRevenue` gives the same ratios as today; (b) statement
  with only `OperatingRevenue` computes `GrossMargin`, `OperatingMargin`, `NetProfit`, turnover
  ratios, `FCF_Margin`, DSO and the Z-score without error; (c) neither row present raises
  `KeyError` whose message names the row and the fallback rows tried. Must fail today for the right
  reason (b: `KeyError: 'TotalRevenue'`, c: message check).
- [x] **T005** [P] Live contract test in `tests/test_integration_real_data.py` (marker `integration`): for a
  small cross-sector sample (e.g. AAPL, JPM, XOM, KO), every income-statement row the library reads
  is present, or has a fallback that is. Banks and insurers may lack `GrossProfit` and
  `OperatingIncome` (allow-list them explicitly, do not skip). A failure message lists missing
  rows per ticker. This is the canary that would have caught this drift on day one.

**Checkpoint**: T004 red for the stated reasons; T005 red below yfinance 1.9.0, green on it.

---

## Phase 3: Fix

- [ ] **T006** Add `_get_total_revenue()` in `FinRatioAnalysis/FinRatioAnalysis.py`, modelled on the existing
  `_get_ebit()` fallback helper: try `TotalRevenue`, then the substitute decided in T003, else raise
  `KeyError` with a message naming the rows tried. Keep the exception type `KeyError`: ai_FinAdvisor
  catches `KeyError` and reports "Missing accounting data (...)" per ticker.
- [ ] **T007** Replace the 11 `self.income_stmt.loc['TotalRevenue', ...]` / `'TotalRevenue' in ...` uses
  (lines listed above) with the helper. No other behavior change. Run `tests/` (offline) and the
  `integration` marker.
- [ ] **T008** (only if T002 shows more drift) fix the other missing rows the same way; otherwise skip and
  say so here.
- [ ] **T009** Make `__init__` fail early and clearly: after loading the statements, check that the rows
  the library needs exist and raise one `ValueError` naming the missing ones, so the error does not
  surface later as a bare `KeyError` inside a ratio method. (Optional; drop it if T006's message is
  enough. Decide after T007.)

**Checkpoint**: T004 and T005 green.

---

## Phase 4: Release and hand back to ai_FinAdvisor

- [ ] **T010** Update `CHANGELOG.md` and bump the version (0.2.5 if no API change, shipped together with 001 T065, the `mcp<2` pin; follow
  `VERSION_MANAGEMENT.md` and `bump_version.py`), publish to PyPI per `PUBLISHING.md`.
- [ ] **T011** In ai_FinAdvisor: raise the pin to `finratioanalysis>=<new version>` in `pyproject.toml`,
  `uv lock`, then run the live check:
  `GOOGLE_API_KEY=dummy-test-key uv run pytest tests/test_asset_selection_integration.py -m e2e -q`
  (8 tests, about 4 minutes, hits Yahoo). Expect 8 passed. That closes the nightly failure.

---

## Out of scope (separate work, see the data-provider notes)

- A provider abstraction (`from_statements(...)`, a canonical schema, other vendors).
- ai_FinAdvisor's own direct yfinance uses (universe, news, insider data, USD/MXN rate, optimizer prices).
- The bank and financials gap (`GrossProfit`, `OperatingIncome` missing): known, already caught per ticker.
