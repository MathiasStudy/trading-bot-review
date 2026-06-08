---
name: trading-bot-review
description: Weekly review checklist for an algorithmic paper trading bot. Covers trade outcomes, bug status, log audit, strategy analysis, failed orders, and code health. Use when user asks for a weekly bot review, trading recap, or bot health check.
---

# Trading Bot Weekly Review

## Step 0 — Discover project layout

Before pulling any data, locate the bot's files. Check in this order:

1. Read `CLAUDE.md` or `bot-review.yml` in the current directory for explicit paths
2. Search common locations: `~/trading-bot/`, `./`, `~/bot/`, `~/algo-trading/`
3. Look for anchor files: `bot.log`, `trades.csv`, `main.py`, `config.py`
4. If not found, ask the user: *"Where is your trading bot directory?"*

Once located, confirm:
- **Bot root** — directory containing `main.py` / entry point
- **Trade log** — CSV file logging entries and exits (e.g. `trades.csv`)
- **Config file** — constants and settings (e.g. `config.py`)
- **Strategy spec** — human-readable strategy doc if one exists
- **Bot log** — runtime output file (e.g. `bot.log`)
- **Excel log** — optional spreadsheet log if used

---

## Step 1 — Pull live data (run in parallel)

Use your broker's MCP or API tools to fetch:
- All orders for the review period (`status=all`, sorted ascending)
- Current account info (equity, buying power, cash)
- Open positions (should be empty after hours)

*(Use whatever order/account/position tools your broker's MCP or API exposes.)*

Also read locally:
- Bot log — tail last 200 lines
- Trade log CSV — all rows
- Config file — full read

Default period = Mon–Fri of the current week. Accept optional `args` date range (e.g. "Jun 2–6").

---

## Checklist

Work through each section in order. Use ✅ / ⚠️ / ❌ per item. Flag anything that needs action.

### 1 · Trade Outcomes
- List every filled trade: date, ticker, direction, entry, exit, exit reason, P&L
- Compute: total P&L, win rate, avg winner, avg loser, RR ratio achieved vs configured target
- Flag: see [REFERENCE.md § Outcomes](REFERENCE.md#1-trade-outcomes)

### 2 · Bug & Error Review
- Scan bot log for `[ERROR]`, `[WARN]`, `RETRY`, `FAILED`
- Scan secondary error log if one exists
- For each error found: is it a known fixed bug or a new issue?
- Known bugs to verify: see [REFERENCE.md § Known Bugs](REFERENCE.md#2-known-bugs)

### 3 · Trading Log Audit
- Compare trade log row count + P&L to broker filled orders
- Confirm every filled broker order has a matching log row with exit data
- Confirm Excel/spreadsheet log exists and is writable (if used)
- Flag: any row missing exit data, any mismatch vs broker, any phantom rows

### 4 · Strategy Analysis
- Win rate vs your RR breakeven threshold
- P&L distribution: losses clustered by ticker, time of day, or day of week?
- Force-close frequency: EOD closes = strategy didn't reach TP or SL → flag if > 50% of trades
- Signal quality: note avg opening range per ticker — tight ranges produce poor RR

### 5 · Failed & Blocked Orders
- Find all `order_failed` rows in trade log
- For each: what was the reason? Is it a recurring pattern?
- Flag: same failure reason appearing 2+ days in a row

### 6 · Code Health
- Confirm `config.py` (or equivalent) matches strategy spec for key constants: RR ratio, entry cutoff, force-close time, tickers, risk per trade
- Check state file date matches today (stale = bot didn't restart cleanly)
- Confirm alert/notification system works (check for delivery errors in bot log)
- Check strategy implementation file vs strategy spec for drift — spec is source of truth

### 7 · Action Items
- List concrete next steps, ranked by impact
- Separate: code fixes needed / strategy questions / log cleanup / monitoring gaps

---

## Output format

Present as a report with one section per checklist item. Use a summary table for trades.
Lead with a 2-sentence exec summary before the detail.
End with a prioritized action list.

See [REFERENCE.md](REFERENCE.md) for flag thresholds and bug registry template.
