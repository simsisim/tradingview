# s-RS New High — Pine Screener plan

Inspiration: @1ChartMaster on X (status 2126127685927661960), built with the TradingView
AI copilot. Post text + screenshot supplied by user 2026-12-07:
> scans an entire watch list and organizes the list top down with tickers printing new
> RS 🔵 highs at the top and also showing how many days since printing a new high and
> how far away from the 1 year high RS high.

### What his screenshot shows (reference build)
- Pine Screener, script name **"RS New High Scanner"**, timeframe **1D**, run on
  **NASDAQ Composite** (3393 symbols).
- Exactly 4 columns:
  | His column | Values seen | Meaning |
  |---|---|---|
  | `RS Line` | 0.01–0.08 | `close / benchmark close`. Magnitudes (ROP ≈ 0.07, ADP ≈ 0.04) fit **SPX (~6800)**, not SPY → benchmark is the S&P 500 index |
  | `Days Since RS New High` | 0.00 | sorted **ascending** → fresh highs on top |
  | `RS New High` | 1.00 | 1 = RS line at a 250-bar high today |
  | `RS vs 250d High %` | 0.00 | % below the 250-bar RS high (0 on a new high) |
- Lookback is **250 days**, not 252.
- Weak spots to improve on: (a) RS Line at 2 decimals is unreadable (0.00/0.01 for
  cheap stocks) → scale ×100 or show more decimals; (b) all the "0 days" rows tie, so
  their order is arbitrary → add a tie-breaker; (c) no "before price" or price filter,
  so in a falling market defensive names flood the top.

## 0. Scope

- Pure screener: ranks a **watchlist** (not the whole NASDAQ) by fresh RS-line
  strength. Output = what to look at, never a buy signal.

## 1. What "RS 🔵 high" means

- **RS line** = `close / close(benchmark)`, benchmark default `SPY`. This is the
  IBD / MarketSmith / Deepvue RS line, not RSI and not an RS Rating.
- **🔵 blue dot** (the IBD/Deepvue convention) = the RS line closes at a new
  52-week (252-bar) high.
- **Blue dot before price** (the stronger, classic variant) = RS line at a new
  52-week high while price is not at its 52-week high. Built as a separate column.

## 2. Screener columns (all `plot(..., display=display.none)` so they show in Manage columns)

| # | Column | Formula | Use |
|---|--------|---------|-----|
| 1 | `RS NH` | 1 if `rs >= ta.highest(rs, len)` today, else 0 | filter `= 1` |
| 2 | `RS NH b4 Price` | RS NH and `close < ta.highest(close, len)` | filter `= 1` |
| 3 | `Days Since RS NH` | `ta.barssince(rsNH)`, 0 = today | **sort ascending → new highs on top** |
| 4 | `% From RS 1Y High` | `(rs / ta.highest(rs, len) - 1) * 100` (≤ 0) | sort descending / filter `> -5` |
| 5 | `RS NH Count 20d` | `math.sum(rsNH ? 1 : 0, 20)` | persistence of leadership |
| 6 | `% From Price 1Y High` | `(close / ta.highest(high, len) - 1) * 100` | RS-leads-price check |
| 7 | `RS Chg 21d %` | `(rs / rs[21] - 1) * 100` | short-term RS slope |
| 8 | `RS Score` (composite sort key) | `-DaysSince*100 + %FromHigh` (higher = better) | one-click "top-down" sort |

Column 8 gives the post's ordering in a single sort: today's new highs first
(ties broken by closeness to the high), then 1 day ago, etc. Columns 3 and 4 stay
visible so you can read them.

## 3. Chart side (same script, works as an indicator)

- Own pane (`overlay=false`): RS line, 1Y RS-high step line, 🔵 `plotshape` on RS NH
  bars, a different colour dot for "before price".
- Small table on the last bar: Days since / % from high / Count 20d.
- `alertcondition`s for `RS New High` and `RS NH Before Price` (they also become
  filter chips in the screener). Budget stays far below the 64-plot limit.

## 4. Inputs

- Benchmark symbol (default `SP:SPX` (his choice); also SPY, QQQ, IWM, a sector ETF).
- Lookback bars (default 250 as in his scanner; 126 for 6M).
- NH test: `close` RS (default) or allow a tolerance (e.g. within 0.5% counts as NH).
- Days-since cap when no NH in the lookback (`na` vs `len`, default `len` so sort still works).

## 5. Technical notes / edge cases

- Benchmark via `request.security(bench, timeframe.period, close, gaps=barmerge.gaps_off,
  lookahead=barmerge.lookahead_off)` — the existing `s-Perf_vs_SPY` screener already
  uses `request.security` successfully in the Pine Screener.
- Fewer than 252 bars (recent IPOs): use `math.min(len, bar_index+1)` via a `var` running
  max so new listings still get a value instead of `na`.
- Timeframe follows the screener's TF selector: Daily = 52-week RS highs; Weekly
  works too with lookback 52.
- Screener caches compiled scripts: after any edit remove the indicator from the
  screener, re-add it, then Scan.
- Title `s-RS New High` (s- prefix convention for the screener list).

## 6. Build steps

1. `s-RSNewHigh.pine` — v6 core math + 8 screener plots. Compile, test on 3–4 tickers
   against the RS line in TV / Deepvue to confirm blue-dot days line up.
2. Add chart visuals (RS line, dots, table) + alertconditions.
3. Run on a watchlist, sort by `RS Score`, check top rows by eye.
4. README with screening recipes (e.g. "RS NH b4 Price = 1 AND % From Price 1Y High > -15").

## 7. Decisions after seeing the screenshot

- Columns 1, 3, 4 + `RS Line` reproduce his scanner exactly (defaults: benchmark
  `SP:SPX`, lookback 250). Columns 2, 5–8 are our additions.
- `RS Line` column: plot ratio ×100 (or keep raw with format precision 4) — pick at build.
- Open: keep the extras, or ship a lean 4-column clone first?
