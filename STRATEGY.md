# STRATEGY.md — Turtle/ATR trend bot (BTC Ledger)

## Idea in one line
Ride strong trends in ETH, SOL and RAY (quoted in BTC), trade rarely, size
each trade by how calm the asset is, and cut every position with a trailing
stop — because the score is final BTC times (1 − worst drawdown), so a
small drawdown matters as much as a big gain.

## How a decision is made (one candle line in, one decision out)
The bot keeps, per asset, the closes and opens it has seen, a Kaufman
adaptive moving average (KAMA), a 14-period Wilder ATR, and the highest
close of the last 40 candles. It also tracks its own BTC balance and
positions with the exact integer arithmetic of the rules, so it always
knows its total holdings and its equity peak.

### Entry (buy)
All of these must hold:
1. The bot holds none of this asset, has no buy pending, and the
   drawdown breaker has not fired.
2. At least 45 closes of history (KAMA, ATR and the 40-period channel
   are all warmed up).
3. The close breaks out: it is above the highest close of the last 40
   candles, clears that high by at least half an ATR, and the previous
   close did not already break out (a *fresh* breakout, not a
   continuation — this stops whipsaw re-entries after a stop-out).
4. The trend confirms: the close is above a *rising* KAMA.
5. Size is set by inverse volatility: pct = round(0.06 / ATR%), clamped
   to 20–40% of total holdings. A calm asset gets up to 40%; a wild one
   gets the 20% minimum the rules demand. At most one buy is pending at
   a time, so the BTC balance check at fill time is exact.

### Exit (sell 100%, the whole position)
Either of these:
1. **Chandelier trailing stop.** The close falls to (highest close since
   entry − 5 × ATR). The stop trails the peak, so it locks in profit
   while the trend runs and only bites on a real pullback.
2. Nothing else: the KAMA trend-break exit was tested and removed — in
   an uptrend the close dips below the lagging KAMA on ordinary
   pullbacks, and each extra exit is a round trip that costs ~0.6% in
   fees. The Chandelier stop alone is the cleaner exit.

### Drawdown breaker
Equity (BTC balance + positions at latest close) is recorded at every
step close. If it falls 4% below its peak, every position is sold and no
new entry is opened for the rest of the window. This is the safety net
for a real downtrend: it caps the score's drawdown penalty instead of
letting the bot bleed.

### Failsafe (v5) — at least one filled trade, guaranteed
The rules demand at least one filled trade of the bot's own: an entry
with none keeps 1 BTC but ranks below every entry that traded and takes
no prize, even when fewer entries traded than there are prizes. In a
window where every asset falls for three days, the Donchian breakout
never fires and the bot would end with zero trades — eligible for
nothing. So from step 250 of 288, if no trade has filled yet, the bot
forces one buy of 20% (the minimum) on the calmest warmed-up asset
(smallest ATR%) and sells it again on the next candle for that asset
(a 1-candle hold). From step 270 it buys the current asset whatever it
is, so the forced trade is guaranteed before the window ends. The
forced trade costs a little in a falling market, but a small loss with
one filled trade can still win a prize; zero trades cannot. In a
normal window the bot trades long before step 250 and the failsafe
never fires — the practice window is unchanged by it.

## Fills (how the bot knows what it owns)
An order decided on a line fills at the open of that asset's next candle
(15 minutes later). The bot records each pending order and applies the
fill when the asset's next line arrives; a later line means the asset had
no candle at the next step, so the order was rejected and nothing
changed. Buys are checked against the BTC balance and a zero quantity
rejects. Sells are always 100% (the whole position). This mirrors the
rules exactly, so the bot's own equity estimate matches the grader's.

(v5) Two fill details fixed by audit. First, a pending buy whose asset
misses its next candle is stale: it is cleared (both the bot-level flag
and the asset's own pending record) as soon as a later line arrives, so
it cannot block the other assets — and a late line for that stale buy
can no longer wipe a newer pending buy another asset placed. Second,
when a buy fills, the Chandelier reference is the higher of the fill
candle's open and close, so it never sits below the actual fill price.

## Parameters (fixed Turtle defaults, not fitted to the practice window)
- KAMA: efficiency window 10, fast 2, slow 30.
- ATR: Wilder, 14 periods, true range from open/close only (the high/low
  the harness sends are widened ratios, so they would overstate
  volatility).
- Donchian breakout: 40 closes, plus a 0.5× ATR breakout margin, fresh
  breakouts only.
- Chandelier: 5 × ATR below the highest close since entry.
- Sizing: pct = round(0.06 / ATR%), clamped 20–40%.
- Breaker: 4% equity drawdown from peak.
- Warm-up: 45 closes before any trade.
- Failsafe (v5): arms at step 250, last resort at step 270; one forced
  buy of 20% on the calmest warmed-up asset, sold again on the next
  candle for that asset.

## What it deliberately does not do
- No Freqtrade/Hummingbot-style framework: the harness is a
  line-by-line stdin/stdout protocol with no network, 1 CPU, 512 MB and
  a 300 s budget. The bot is one Python file, standard library only.
- No randomness, no clock, no environment access, no external data. The
  same candles always produce the same decisions, so the two runs the
  grader does agree byte for byte.
- No over-trading: in the practice window it makes 14 trades (the
  momentum baseline makes 440). Fewer trades means less 0.3% fee drag,
  and the L-BOT-07 lesson from our own finals is that the race winner
  used 2–3 trades plus one trend ride.

## Practice-window result (dev, 1–4 Dec, 288 steps)
- Score 1.0038 BTC, final 1.0265 BTC, worst drawdown 2.21%, 14 trades.
- Baselines on the same window: momentum 0.6209 BTC (440 trades, 21.2%
  drawdown), hold 1.0000 BTC (0 trades, ineligible for prizes).
- Sub-window check (same bot, fresh start): first half 0.9726, second
  half 1.0340, middle third 0.9800 — it loses a little in choppy
  stretches and profits in trending ones, and the drawdown stays under
  1.5% in every sub-window. The final window is a different three days,
  so no parameter was tuned to fit the practice window alone.
