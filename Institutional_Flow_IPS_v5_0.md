# Institutional Flow Strategy: Investment Policy Statement v5.0

**Status:** Approved by the investor on 20 Dec 2026
**Effective:** 21 Dec 2026 (first trading day after approval)
**Replaces:** Policy v4 of 5 Dec 2026
**Last approved version:** v5.0
**Applies to:** the live Zerodha book run from the "Institutional flow" tab of the Personal Networth Tracker, and its paper book

This document sets out the rules the tracker follows. Where it and the tracker disagree, this document wins and the tracker gets fixed. v4 was never written up as a separate file; its rules lived in the tracker's "Rules this book follows" panel and the engine, and v5.0 is built from those, with the two changes in section 5 and the record in section 13.

---

## 1. Objective and benchmark

- **Objective:** beat the Nifty 500 Total Return Index by 5 points a year after costs, measured over 3 years or more. This is a target, not a promise.
- **Benchmark:** Nifty 500 TRI, approximated as the Nifty 500 price index plus 1.3% a year for dividends.
- **What the strategy is:** it copies buys by large fund houses as soon as the exchanges publish them, and holds through the slow start that these stocks often have. Most trades lose a little; a minority of large winners carries the book. The rules are built around keeping those winners.

## 2. Signals

A signal is a **BUY** reported in the **NSE or BSE bulk or block deal files** that meets all of these:

1. The buyer belongs to one of the **qualifying fund houses** (section 3).
2. That house bought **₹5 Cr or more** of the stock on the day (all its tickets added up; a trade listed in both files, or on both exchanges, counts once).
3. The average price is **₹10 or more** a share.
4. On NSE the stock trades in the normal **EQ series**. Trade-to-trade and surveillance series (BE, BZ and similar) are skipped and logged.
5. A BSE deal is matched to its NSE symbol by ISIN. A stock that isn't listed on NSE is left out, because the book prices and trades on NSE.

If several houses buy the same stock on the same day, that stock gets one signal, for the largest deal.

The size test stays in rupees. A test on "% of the company bought" was run on 20 Dec 2026 and did worse at every level above 0.5% (section 14).

## 3. Qualifying fund houses

- A house qualifies once it has **8 or more completed copyable buys** on record. Names are matched with the inst.py rules, so brokers, prop desks, ODI issuers, passive funds, promoters and individuals never count.
- **Hedge funds are excluded** (Marshall Wace and Ghisallo since v4), because a hedge fund's buy may be one leg of a long/short pair.
- The list is reviewed every January from finished history. Tier is recorded for reference only and is not used in any rule.

## 4. Entry

- A signal is good on the **first trading day after the deal only**.
- Order: a limit buy at that day's **opening price + 1%**, in whole shares. By the investor's choice it is placed as a **buy GTT on Kite** (not the day order the policy originally specified), which stays until it fills or is cancelled. It is cancelled once the price moves above the buy limit.
- A signal with no order by the end of its entry day is dropped. There is no catch-up buying later.
- A position counts only once Kite shows the order filled, at the real price and quantity.

## 5. Position size and capacity (changed in v5)

| Rule | v4 | **v5** |
|---|---|---|
| Size of each new position | 4% of the live book's current value | **5% of the live book's current value** |
| Most positions open at once | 25 | **20** |
| Order when slots or cash are short | Larger deal first | **Smaller deal first** |

- A signal is skipped and logged when 20 positions are already open, or when one share costs more than 5% of the book.
- Sizes follow the book's current value, so a new stage or top-up raises the size of the next buys, not the ones already held.

## 6. Add-ons

- Up to **3 positions per stock** (15% of the book at entry under v5).
- A second or third position opens only on a **new qualifying signal**, and only if the stock's last close is **above the first position's entry**.
- Each add-on has its own stops and clock.

## 7. Exits (unchanged from v4)

| Exit | Rule |
|---|---|
| Hard stop | 20% below entry, checked on the daily low. If the stock opens below the stop, the exit is at that open. |
| Day-60 check | On the 60th trading day, exit at the close if the price is still below entry. |
| Trailing stop | Once a close is 30% above entry, the stop becomes 25% below the highest close, and only moves up. |
| Max hold | 375 trading days. |
| Profit target | None. |

Stops sit on Kite as GTT sells (CNC) on shares actually held. GTTs lapse after a year, so a stop on a position held that long needs renewing. Stops are re-checked after any split or bonus.

The exits were re-tested on 20 Dec 2026. Tighter stops, earlier checks and tighter trailing stops all made results worse (section 14). They stay as they are.

## 8. Drawdown pause

- If the live book's unit value falls **20% below its peak**, no new buys; open positions keep their stops.
- Buying resumes when the paper book is back **within 10% of its own peak**.

## 9. Capital

- **Stages:** live money goes in as four stages of ₹2.5 lakh (₹10 lakh in all), one a quarter, each after the previous one passes its checks. Stage 1 started early, on 5 Dec 2026, by the investor's choice.
- **Beyond ₹10 lakh:** the investor may add more money at any quarterly check that passes. The rules don't depend on the amount, because every limit is a percentage of the book. *[confirm the pace and any upper limit you want written here]*
- Money not yet in a position stays in the Zerodha trading balance or in savings. It is moved by UPI before buys are due.
- **Costs** are assumed at 0.4% a round trip (0.2% each way).

## 10. Paper book

- A notional ₹2 lakh from 7 Dec 2026. It takes **every** signal at the next open, under the same rules as the live book, and is **never paused**.
- It follows v5 from 21 Dec 2026. Positions it already holds keep their v4 sizes.
- The review gates in section 11 are judged on it, and it decides when a paused live book may buy again.

## 11. Review and stop rules

- **First review:** after 25 closed paper trades or 6 months, whichever comes first. No rule changes before then, except by a recorded investor decision (v5 is one, see section 13).
- **Stop and review** if hard stops are more than 30% of exits after 25 exits.
- **Stop the strategy** if the average return over the Nifty 500 TRI per closed trade is negative after 40 closed trades.
- **Review signal quality** if day-60 exits are more than 40% of exits.
- A monthly report sits in the tracker.
- **Watch item from the v5 tests:** since mid-2024 the book's results rest on a few large winners in every design tested. A long run without a trailing-stop or max-hold winner is the first sign the edge is fading.

## 12. Operations

- The engine runs every weekday at 7 pm after the exchanges publish the deal files, and again at 9 am. Kite orders are checked every 15 minutes in market hours. Prices are NSE's official close.
- The tracker shows the cash needed in Kite for the next day's buys.
- Nothing in the tracker places an order without the investor's click.

---

## 13. Change record: v4 to v5

| # | Change | Reason |
|---|---|---|
| 1 | Position size 4% to **5%**, maximum positions 25 to **20** | Higher return with no deeper drawdown, in every test below |
| 2 | Order when short of slots or cash: larger deal first to **smaller deal first** | Better at every position size tested; "larger first" did worse than choosing at random |
| 3 | Signals now include **BSE** bulk and block deals (from 20 Dec 2026) | NSE-only feed missed fund-house buys reported only on BSE (Rallis, Parag Milk, Five-Star on 18 Dec 2026) |
| 4 | Adopted before the first review | Investor decision of 20 Dec 2026, on the backtests below. Recorded here as the exception to section 11 |

### Evidence (backtests run 20 Dec 2026)

NSE deals and NSE daily prices, Jan 2020 to 18 Dec 2026. Each house qualifies on history up to the start of each year. Entries at the next open; 0.4% costs; ₹20 lakh percentage book. Files are in `analytics\backtests` on the investor's PC (`ifs_research.xlsx`, `ifs_confirm.xlsx`).

| Test | v4 | v5 |
|---|---|---|
| CAGR, 2020 to 2026 | 22.5% | **31.0%** |
| Maximum drawdown | −18.8% | **−17.6%** |
| Return / drawdown | 1.19 | **1.76** |
| CAGR from Jul 2024 | 10.3% | **28.0%** |
| With buys at open + 1% and 0.6% costs | 23.0% | **27.8%** |
| Without each design's 5 best trades | 16.6% | **21.6%** |
| Without the 10 best trades | 13.3% | **15.1%** |
| Starting Jan 2021 / Jan 2022 / Jan 2023 / Jul 2024 | 25.4 / 21.6 / 26.4 / 16.9% | **30.7 / 30.9 / 34.6 / 21.3%** |
| 5% beats 4% with signals taken in random order | | **30 of 30 runs** (CAGR), 27 of 30 (return/drawdown) |

Nearby sizes, smaller deal first: 4.5% gave 31.0% CAGR (return/drawdown 1.74), 5.5% gave 28.2% (1.48), 6% gave 29.8% (1.38). The result is a broad hill around 4.5–5%, not a single lucky point. Sizes above 5% raised drawdowns past 20%.

Backtests overstate what live trading gets: real fills, missed orders and data gaps all cost something. The paper book is the check.

## 14. Tested and not adopted

| Idea | Result |
|---|---|
| Size test on % of the company bought (0.5%, 1%, 1.5%, 2%) | Worse above 0.5%; buys of 1.5%+ of a company did worst from Jul 2024 |
| Buying every signal with unlimited money | Beats the index on the same cash flows, but earns only about 5% a year on the capital needed, because positions are tiny and much of the money waits |
| Removing the 25-position cap at 4% | No change: 25 × 4% is already 100% of the book |
| Smaller positions (2%, 3%) | Lower return (16%, 21% CAGR) |
| Hard stop at 10% or 15%; early check on day 20 or 40 | Worse; selling early throws away the later run these stocks often make |
| Tighter trailing stops (from +20%, or 15–20% below the high) | Worse |
| Wider or no hard stop; laggard exit at day 120–250 | Helped alone, added nothing on top of 5% sizing |
| Domestic houses only, foreign only, no AIF/PMS, bulk only, block only | Not better in both halves of the history |
| ₹25 / 50 / 100 Cr+ deals; two or more houses in 10 days | Worse |
| Trend filters (above/below 50- or 200-day average, after a 10% fall) | Not better in both halves |
| First buy in 180 days only; one position per stock; adds without the profit rule | Not better in both halves |
| No drawdown pause | No change: the pause never triggered in the backtest |

## 15. Open items

- *[confirm]* Pace and limit for money beyond the ₹10 lakh stages (section 9).
- Rerun the size and ordering tests at the first review with the live and paper results added.
- The backtests use NSE deals only; BSE history (2019 onwards, in `Raw\BSE`) can be added to the next round.
