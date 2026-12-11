# Trading rules in force

Adopted by the owner; each daily review applies these. Newest first.

## 2026-12-11 evening (from week of 12/7 review; owner approved: "都采用")
1. Stop study: for every paper or real call-spread entry, log two outcomes side by side: the current stop (5-minute close above the short strike) and a "hard stop at 2x credit only" variant. Review after 2-3 weeks before changing the stop rule.
2. Quarterly expiration (triple witching, next Fri 12/18): count it as an event (score ④); pins only when VIX < 20 and every pin condition is met; magnets use the day's option volume, not opening OI.

## 2026-12-11 (owner approved: "都采用")
From the week-of-11/30 proposals:
1. Pin-lite samples: when every pin condition except 1σ is met and 1σ has risen no more than 10% from the midday value, log a pin-lite paper sample (no trade). Review after 2 more weeks.
2. Entry zones: each 9:50 zone states the expected credit at the confirmation price; drop the zone if that credit implies a breakeven above the market-implied win rate.
3. FOMC days: no 0DTE entries after 13:00 and no pins. CPI days: count the open as an event (score ④).
4. NVDA magnet: do not trade off NVDA magnets on days with NVDA-specific headlines.
From the week of 12/7:
5. The 9:50 plan writes trend-aligned zones for both directions (a rebound-to-tested-resistance call zone for a down day and a pullback-to-tested-support put zone for an up day, the latter only when VIX < 25), so a trend day that develops after 9:50 still has a planned entry.
6. Fading a rebound with a call spread before noon also needs VWAP turned down (price below VWAP on the 5-minute close at entry); a counter-VWAP rebound is not a tested-resistance setup.

## 2026-11-30 (from week of 11/23 review)
1. Mid-week Friday-OI study ended (two weeks, no edge). The one open paper trade (11/30 740/741C) is still settled on Fri 12/4; no new entries.
2. Volume wall = the strike near spot with the day's largest call volume (or put volume), and only if that volume is >= 30x its OI.
3. Pins with VIX 20-25: allowed at half size (C tier half, <= $412) as a 3-wide fly when every other pin condition is met (1σ down >= 10% from midday high, 30+ min within ±$1.5 of the magnet, trend score < 3). VIX >= 25: no pins.
4. Positive net GEX alone is not a pin signal; minor input only.
5. VIX >= 25: still no put spreads (unchanged).

## Data sources (2026-11-23, owner approved)
- Live chain: the owner's Schwab live service, `GET https://schwab-live-622871132346.us-central1.run.app/chain?symbol=SPY&expiry=YYYY-MM-DD` (or `expiry=all`). Reply: `spot`, `quoteTime`, `rate`, `expiries[].{date,t,rows}`; each row `[strike, callOI, putOI, callVol, putVol, iv]`. No bid/ask: price spreads with Black-Scholes from the row IV and say they are model mids; the owner checks the real fill. Call it sparingly (the service caps Schwab calls at 60/min for all pages); one call per expiry per review.
- Opening OI: OCC end-of-day files on main, `git show origin/main:data/<SYM>_oi_<YYYYMMDD>.csv` (`expiry,strike,side,oi`).
- Cboe delayed quotes are behind Cloudflare since 2026-11-20: do not work around it.
- Intraday prices: Yahoo chart API.
- Schwab login reminder (owner, 12/11): the owner renews the login by hand. Every review reads `loginExpires`. When it falls before the next trading day's close, remind the owner in that review (the 14:45 review the day before at the latest, and again at the next 9:50), with the command to run in a terminal in the repo folder on the Mac:
  `cd ~/dev/open-interest-dashboard && .venv/bin/python schwab_login.py`
  (it opens Schwab's login in the browser; after approving, copy the address of the page that fails to load and paste it into the terminal straight away; the service picks it up within 5 minutes). If the service is already expired, say so, keep reviewing with Yahoo + OCC, and give the same command.

## 2026-11-20 (from week of 11/16 review)
1. VIX >= 25: no put credit spreads at all; only call credit spreads above a tested resistance. Suggest half size.
2. Prefer tested resistance: a broken big OI strike, or a strike whose day volume is >= 10x its OI, retested from below with an upper wick -> sell a 1-wide call spread above it.
3. Entry discipline: enter only inside the trigger zone written at the review; no mid-range entries.
4. One stop, set at entry, never moved. With VIX >= 25 add a hard stop at 2x credit and accept slippage.
5. (superseded 11/30) Mid-week Friday-OI study: log only type A (call spread outside the biggest Friday call wall) and only when credit >= 0.10. Types B and C stopped.
6. (superseded 11/30 for VIX 20-25) Pin rule keeps VIX < 20; keep logging "all conditions except VIX" samples (1/2 so far).
7. If Cboe quotes are blocked, ask for an option-chain screenshot before quoting any spread; do not work around the block.

## 2026-11-16
- Trend score X/8 at 11:45 and 13:45; >= 3 means trend day: trade with the trend only, no counter-trend spreads, no pins.
- Isolated wall (OI >= 10K and >= 10x neighbors) broken -> use as the level for a trend-aligned credit spread.
- No counter-trend credit spreads after 14:00.

## 2026-11-13
- Pins only when 1σ has contracted >= 10% from the midday high, VIX < 20, price within ±$1.5 of the magnet for 30+ min; prefer 13:45-14:30 entries.
- Sell beyond a big wall only after price tests the wall or ±2σ and leaves a reversal wick.
- Big strikes broken in the morning often act as opposite S/R in the afternoon.
- Consider 3-wide flies.

## Sizing (account $165K)
Pin/0DTE ≤ $825 max loss; NVDA directional ≤ $1,650 (halve before big events); single trade hard cap 5%; daily loss cap $1,650; 2-3 trades/day; all 0DTE closed by 15:40.
