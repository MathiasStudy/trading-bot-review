# trading-bot-review

**A Claude Code skill that runs a complete weekly health check on your algorithmic trading bot — from code to outcomes.**

Point it at your bot and Claude reviews *everything*: the trades it took, the money it made or lost, errors in the logs, whether your trade log matches your broker's records, why orders failed, and whether your code still matches your strategy. You get one structured report with a prioritized list of what to fix.

Works with any broker, any strategy, any file layout. Claude discovers your project structure at runtime — no hardcoded paths.

---

## What it covers

Seven checklist sections, in order:

1. **Trade Outcomes** — filled trades, P&L, win rate, RR achieved vs target
2. **Bug & Error Review** — scan bot logs, verify known fixes haven't regressed
3. **Trading Log Audit** — confirm CSV/spreadsheet log matches broker order history
4. **Strategy Analysis** — win rate vs breakeven threshold, force-close frequency, signal quality
5. **Failed & Blocked Orders** — why orders didn't execute, recurring patterns
6. **Code Health** — config vs strategy spec, state file, alert system, implementation drift
7. **Action Items** — prioritized list of what to fix next week

---

## Installation

### Option A — Copy into an existing plugin

If you already use [mattpocock-skills](https://github.com/mattpocock/claude-code-skills) or a similar plugin:

1. Copy `SKILL.md` and `REFERENCE.md` into a `trading-bot-review/` folder inside your plugin's skills directory
2. Add `"./skills/<category>/trading-bot-review"` to your `plugin.json`

### Option B — Standalone plugin

1. Clone this repo
2. In Claude Code, run: `/plugins install <path-to-this-repo>`
3. Restart Claude Code

---

## Usage

```
/trading-bot-review
```

Or with a custom date range:

```
/trading-bot-review Jun 2–6
```

Claude will:
1. Auto-discover your bot directory (searches common paths, asks if not found)
2. Pull live data from your broker's MCP/API and read local files in parallel
3. Work through all 7 checklist sections
4. Deliver a structured report with a prioritized action list

---

## Customization

### Tell Claude where your files are

If your layout is non-standard, add a `bot-review.yml` to your bot directory:

```yaml
bot_root: ~/my-trading-bot
trade_log: ~/my-trading-bot/logs/trades.csv
bot_log: ~/my-trading-bot/logs/runtime.log
config_file: ~/my-trading-bot/settings.py
strategy_spec: ~/my-trading-bot/docs/strategy.md
excel_log: ~/my-trading-bot/logs/trading_log.xlsx  # optional
```

### Update the bug registry

`REFERENCE.md § Known Bugs` contains a table for tracking bugs across weeks. Replace the example rows with your own bugs as you find and fix them.

### Adjust flag thresholds

`REFERENCE.md § Trade Outcomes` contains the thresholds that trigger ⚠️ and ❌ flags. Edit them to match your strategy's RR target and risk parameters.

---

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill — discovery, data pull, checklist |
| `REFERENCE.md` | Flag thresholds, bug registry template, analysis criteria |
| `README.md` | This file |

---

## Requirements

- [Claude Code](https://claude.ai/code)
- A broker MCP server or API access (for live order/account data)
- A trading bot that writes a `trades.csv`-style log and a `bot.log`
