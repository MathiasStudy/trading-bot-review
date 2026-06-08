# Trading Bot Review — Reference

## 1 · Trade Outcomes

**Flag thresholds:**
- ❌ Week net P&L < -2% of account equity
- ⚠️ Win rate < 40% over 5+ trades (2:1 RR breakeven is ~38%, but below 40% warrants attention — adjust if your RR target differs)
- ⚠️ RR achieved < 1.5 on winning trades (TP hit too early or entry too late)
- ❌ Any trade with loss > your configured hard stop % of account equity in a single trade
- ⚠️ More than 2 force-close-EOD exits in a week (strategy not reaching targets)

**P&L formulas:**
- Short: `pnl = (entry - exit) * qty`
- Long: `pnl = (exit - entry) * qty`
- `pnl_pct = pnl / (entry * qty)`
- RR achieved (winner): `(entry - exit) / (entry - stop_loss)` for shorts; `(exit - entry) / (stop_loss - entry)` for longs

---

## 2 · Known Bugs

Maintain your own bug registry here. Update as bugs are found and fixed.

| Bug | Status | Fixed date | How to verify |
|-----|--------|-----------|---------------|
| *(example) TP above entry on overextended breakouts* | Fixed | — | Signal generator returns "overextended" reason; no broker TP/SL rejection errors in bot log |
| *(example) Alert system crashes on special characters* | Fixed | — | No syntax/encoding errors in bot log when alerts fire |
| *(add your bugs here)* | | | |

**New bug criteria — flag if:**
- Any `[ERROR]` line in bot log not matching a known fixed bug
- Any broker order placed outside configured market hours
- Any `[RETRY]` appearing more than 3× in a single session (network instability)
- State file date ≠ today when bot is running

---

## 3 · Trading Log Audit

**Match rules — trade log CSV vs broker:**
- Every broker `status=filled` entry order → one CSV row with matching ticker + date
- Every filled bracket leg (TP or SL) → exit_price + exit_reason populated in that row
- `order_failed` rows are valid and expected — do not treat as missing trades
- Phantom rows: any CSV entry where the corresponding broker order was `canceled` with zero fill

**Spreadsheet log check (if used):**
- Confirm the file path is correct and the file is writable
- If write fails: check the file isn't open in another app
- Sheet name and data start row must match what your logger expects

---

## 4 · Strategy Analysis

**Opening range quality:**
Compare this week's avg opening range to your historical baseline. Very tight ranges produce poor absolute P&L even with correct signals — note if consistently narrow.

**Force-close analysis:**
If a trade force-closes EOD, note: was price trending toward TP or SL at close? Helps distinguish "almost worked" vs "completely wrong direction."

**Signal filter patterns:**
If multiple "no signal" days occur → identify which filter is blocking (VWAP slope, volume, gap check, etc.). Frequent blocks are not bugs — they are the filter doing its job. Only escalate if the same filter blocks every single day for a week.

**Consecutive loss check:**
Two or more consecutive losing trades → pause and check if market regime has changed vs what the strategy was designed for (e.g. trending vs ranging, high vs low volatility).

---

## 5 · Failed & Blocked Orders

**`order_failed` row types to look for:**
- `"TP above entry — short breakout overextended"` → guard fired correctly; note how far price was from TP
- `"TP above entry — long breakout overextended"` → same for long side
- `"Broker rejection: ..."` → actual API error; check your broker's error code documentation
  - Common causes: TP/SL price invalid, insufficient buying power, asset not tradeable

**Recurring failure pattern:**
If `order_failed` appears on 3+ consecutive days for the same reason → elevate to action item, likely needs a strategy or code fix.

**Hypothetical outcome (manual):**
For any `order_failed` row, optionally look up what price did that day — did it eventually reach the TP level? Useful for validating signal quality independent of execution issues.

---

## 6 · Code Health

**Config constants to verify each week** (adapt keys to your config file):

| Constant | What to check |
|----------|--------------|
| Tickers / symbols | Match your intended universe |
| RR ratio | Matches your strategy spec |
| Entry cutoff time | No new entries after this |
| Force-close time | All positions closed by this |
| Risk per trade % | Within your risk tolerance |
| Daily loss limit % | Halt threshold correct |
| Any disabled filters | Intentional? Documented? |

**State file check:**
- State file should have today's date if bot ran today
- Stale date = bot restarted but may have loaded wrong state → verify positions match broker

**Alert system check:**
- Confirm alerts fired this week (start/stop messages, trade notifications)
- If no alerts despite activity → check alert delivery method for errors in bot log

**Strategy spec drift:**
If any logic in your strategy implementation diverges from your strategy spec document, flag it. The spec is the source of truth.

---

## 7 · Action Items Format

Rank by: **Critical** (bot broken/losing money wrong) → **High** (recurring issue) → **Medium** (improvement) → **Low** (nice to have).

Template:
```
[ ] CRITICAL — <what breaks if not fixed>
[ ] HIGH     — <what keeps going wrong>
[ ] MEDIUM   — <improvement to outcomes or reliability>
[ ] LOW      — <cleanup / documentation>
```
