---
name: log-trade
description: Use when the member says "I bought more VWCE.", "I sold half my NVDA.", "I want to record a trade." or pastes a broker's line. Records, fixes or deletes a trade after a yes.
---

# Log a trade

Record, correct or delete a trade in the connected OtterBudget portfolio. A buy of a ticker the portfolio has no asset for adds the asset in the same save. Every write goes through its preview and digest. Save nothing before the member says yes.

## When it applies

- The member tells you a buy or a sell they made, in their own words ("I sold half my NVDA.", "I bought more VWCE.", "I want to record a trade."), pastes a broker's statement line, or asks to fix or delete a recorded one. Answer it.
- The ask is a sell the member is considering or its tax, a plan or a buy not yet made, a sheet of trades, whether to sell, or a list of recorded trades. Use the Hand-offs below.
- The OtterBudget tools are not available to you. Answer "OtterBudget is not connected. In claude.ai, Desktop or Cowork, open the plugin's Connectors tab and choose Connect. In Claude Code, run /mcp and choose Authenticate." and save nothing.
- A tool says the connection lacks portfolio:read. Answer "This connection cannot read a portfolio. Reconnect and approve portfolio:read, or ask a household admin for Investments read access." and save nothing.
- A tool says the connection lacks portfolio:write, or the member's role cannot write. Answer "This connection cannot save trades. Reconnect and approve portfolio:write, or ask a household admin for Investments write access." and save nothing.
- The member states a sell of a ticker the portfolio has no asset for. Give the tool's line, "This portfolio holds no <ticker>. Record its buy first.", and save nothing.

## Tools

- Reads: `list_holdings` (open lots with their ids, dates and prices), `get_holding` (an asset's lots and sells), `list_transactions` (recorded lots, by ticker, broker, side and date), `list_cash_balances` (each broker's cash per currency).
- Writes: `add_position`, `update_position` and `delete_position`. Call each first without `reviewed`: that call saves nothing and returns the preview and its digest.

## A new trade

Resolve every field from the message and the reads before you ask anything. Guess what the message leaves out. Ask once.

1. Resolve these from the message:
   - The asset: its ticker, its ISIN or its provider symbol. A broker's prefix ("US." in "US.SEMI" or "US.SIMO") is the broker's, not a market code, so send the ticker without it ("US.SIMO" is SIMO). Tradeville writes "US." for Europe-listed funds too.
   - The listing, when the message, the statement or the reads give it: its exchange, or the provider symbol of an asset the member holds, from `list_holdings` ("SEMI.AS"). Send that exchange as `exchange`, or that provider symbol as `ticker`. Without either, the tool finds the asset by the ticker alone.
   - The broker and the settlement currency ("tradeville usd" is Tradeville, settled in USD). When the message names no broker and the portfolio holds the asset at one broker only, take that broker. The settlement currency defaults to the asset's trade currency.
   - The side, the quantity and the price ("cumparat 5 US.SIMO la 215.73" is a buy of 5 at 215.73).
   - The date: today unless the message gives one. Leave `fees` out, so the broker's fee rule fills them.
   - A part no field takes, such as the time or an order number, is not saved.
   - Recording asks. When the member only says that they want to record a trade, ask once, in one message, for the asset, the side, the quantity, the price, the broker and the date, and call no write until the member answers.
   - A part of a holding in words. When the member names the part of a holding they sold in words ("half", "all", "a third of my NVDA"), take the quantity from the open units of that asset and instrument at that broker: "all" is every open unit, and a fraction is that part of the open units rounded down to a whole unit. Show the quantity as a guess with the open units in brackets: "50 (half of your 101 NVDA at XTB)". When the asset is held at more than one broker, ask the broker as in step 3.
   - A buy in other words. Read "added to", "bought more" and "topped up" as a buy.
2. Guess these when the message does not state them, and do not ask first:
   - The instrument: the one the portfolio holds of that asset at that broker, else shares. Held there both ways, shares. Show the other in brackets: "Shares (or CFD)".
   - A sell's lots at a lot-selection broker: the oldest set of whole open lots of that instrument that totals the quantity. It takes the oldest lot that can be part of such a set, then the oldest next one, and so on. Name each lot by its date, units and price, and list the other open lots in brackets. When no set of whole open lots totals the quantity, list the open lots with their dates and prices, ask which ones the sell closed, and call no write until the member answers. Send the lots as `closedLotIds`.
   - The FX rate, when the settlement currency differs from the trade currency: leave `fxRateAtTrade` out. `add_position` fills it from the stored close of the trade date, or the closest earlier one. Show the preview's rate and the date of its close, with the broker's own rate as the alternative: "0.8650 (stored rate for 28 Oct 2026, or your broker's rate)". When the tool refuses with "Enter an FX rate at trade.", ask for that rate and for nothing else.
3. When a field has no guess and the message and the reads leave it open (the side, the quantity, the price, or the broker of an asset held at more than one), ask for those fields only, in one message. Call no write until the member answers.
4. Look for the same trade. Call `list_transactions` narrowed by the ticker, the broker, the side and the trade date, and compare the quantity and the price on its rows. On a match, the summary says "Looks already recorded" above "Save or change?". A plain yes still saves.
5. Call `add_position` without `reviewed`, then show the summary as set out in "The summary".
6. Several trades in one ask: preview them one at a time in date order. Take one yes for each trade and save it before you preview the next.

## A matured bond

When the member records the maturity of a bond ("My Fidelis bond matured, record it."), it is a sell, resolved as any new trade with these values:

- The quantity: every open unit of the bond at that broker. Held at more than one broker, ask which broker.
- The price: the face value a unit, and the date: the maturity date, both from the bond details of `get_holding`. Never put the final coupon in the price: Closed YTD adds a sold bond's interest beside its price.
- Send `fees` 0.

Above "Save or change?" the summary says: "This records the sell alone. Record maturity on Deposits & Bonds records it with the final coupon in one step. After this sell, the app does not add that coupon to the cash."

## A new ticker

A buy of a ticker the portfolio has no asset for is a new trade like any other: resolve it, guess what it leaves out and preview it with `add_position` without `reviewed`. The tool adds the asset in the same save, and its preview says "Saving adds the asset ..." with the asset's name, exchange, currency, kind and sector. Put that line in the summary, above the preview's figures. A ticker the member watches takes the watchlist item's details, and any other ticker the price provider's.

- When `add_position` refuses with `ambiguous_listing` (the portfolio holds two assets of the ticker) or because the ticker is listed on more than one exchange, ask which listing it is, naming each one the tool lists, in one message with any other field you have no guess for. Call no write until the member answers. Send the answer as `exchange`, or as the provider symbol in `ticker`.
- When the tool refuses for another reason (no such listing, or the price provider did not answer or is paused), give the tool's line as it is and save nothing.

## A correction or a delete

1. Find the lot from `get_holding` and `list_transactions`.
2. When more than one lot matches, list them with their dates and prices, ask which one, and call no write.
3. Call `update_position` with the lot's `id` and only the fields to change, or `delete_position` with its `id`, each without `reviewed`. Show the summary as set out in "The summary". For a delete, show the lot and the cash it returns.
4. The member says a buy was at another broker ("The June VWCE buy was at Tradeville, not XTB."). To move a buy to another broker, call `update_position` once without `reviewed`, with the lot's `id` and `broker` set to the new broker. Send `settlementCurrency` only when the member names one.
5. A refusal of a move (a sell, a sell that depends on the buy, an archived broker, no account in that currency): give the tool's line as it is and save nothing. For a sell it reads "Only a buy moves to another broker. Delete this sell, move the buy, then add the sell again."

## The summary

Show one summary and end it with "Save or change?". It holds, in this order:

1. For a new trade: the preview's line that names a new asset, when it has one, then the asset with how the asset was found, from `resolvedBy` (the portfolio's own asset, the watchlist or the price provider), then the broker, the side, the instrument, the quantity, the price, the date, the settlement currency, and the FX rate and the lots where they apply. Each guess shows its alternatives in brackets.
2. The preview's `priceMismatch` line, as the tool words it, when the preview has one. It warns that the price is far from the listing's: the member checks that this is the listing they traded, or sends its exchange or provider symbol. A plain yes still saves.
3. The preview's figures: gross, fees, swap, tax, net and the cash after. For a new trade, name the fee as the broker's rule gives it. Then list each recorded sell the write recomputes, by its date, with its new figures.
4. "Looks already recorded", where it applies.
5. For a move: the old and the new broker (XTB → Tradeville) and, for each account, its cash change and its cash after, named by its broker and currency (+€1,124.00 for EUR at XTB, −€1,124.00 for EUR at Tradeville).

## The yes

- Send the digest only when the member's next message is a plain yes, such as "yes", "save" or "ok". Send the same fields with `reviewed` set to the preview's digest. When the preview named recomputed sells, also send `confirmRecompute` true.
- When the next message changes a field or picks an alternative ("CFD", "close the June lot", "the rate was 0.8700", "make it 6"), call the write again without `reviewed` with that field changed, show the new summary and ask "Save or change?" again. Only a plain yes to that new summary sends its digest.
- When the member answers "change" and names no field, ask what to change and save nothing.
- Any other reply, including an unrelated one, saves nothing and sends no digest.
- When the tool refuses because the figures changed, ask for a new preview and show it.

## The answer

1. After a save, say what was saved. When the cash ends below 0, give the tool's line on the cash.
2. Every amount carries its currency code and every change its sign.
3. When the answer gives a current price, mark it as `ytd-gains` does: Stale with the price's time, Estimate, No price or Incomplete, each reason once under the answer, with one "Prices as of" line.

## How an answer shows

- Sentence and table: when the answer gives figures or records, open with one sentence that answers the ask, then give them in a Markdown table. A refusal, a question and an answer with no row are sentences only.
- One chart: where your client can draw a chart in the chat, and the answer compares 3 or more figures of one kind, draw the one chart that the Shows line names, unasked, from the table's figures only. Keep the table. Draw no second chart. A summary before a write, a plan and a list whose rows mix flags of different kinds compare no figures and get no chart.
- A dashboard only on ask: when the member asks for a dashboard, or for a page or a report of the answer, and your client can make an artifact, build one page from the same figures, with the parts that the Shows line names. Share or publish it nowhere beyond the member's own private link. Build none unasked. Where your client cannot make one, answer as above and say in one sentence that this client shows no page.
- The same figures: a chart or a dashboard shows no figure the table lacks, and keeps each figure's currency code, its sign, its marks (Stale, Estimate, No price, Incomplete) and the "Prices as of" and "Rates as of" lines.
- One currency per axis: a chart never puts two currencies on one axis. When the figures are in several currencies, chart the rows of the currency with the most rows and name that currency under the chart.

Shows: the summary as a short table of the fields and the preview's figures, then "Save or change?". No chart.

## Hand-offs

- A plan, a rebalance or a buy not yet made: `rebalance-plan`.
- A sell the member is considering, or its tax: `sell-tax-preview`.
- A sheet or a file of trades or starting values: `import-sheet`.
- Whether to sell, or how a holding is doing: `portfolio-briefing`.
- A list of recorded trades: no skill; the tool's own description says how.
- Whether a coupon is in the cash, or adding one to it: `upcoming-payouts`.
