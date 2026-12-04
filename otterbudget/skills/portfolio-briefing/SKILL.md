---
name: portfolio-briefing
description: Use when the member asks "How is my portfolio doing?", "What are my winning positions?", "How is my portfolio doing today?" or "Give me my weekly update." Value, movers, gains since bought.
---

# Portfolio briefing

Brief the member on the connected OtterBudget portfolio: with no period named, for today, for this week, or since they bought. This skill only reads. Give no figure that these steps do not produce, and none for this year.

## When it applies

- The ask is for today, this morning, this week, or what moved. Answer it. An ask for the week gets "The week" below; any other ask gets "Today".
- The ask names no period ("How is my portfolio doing?", "How are my investments doing?", "What's my portfolio worth?"). Run "No period" below.
- The ask is which positions win or lose and names no period ("What are my winning positions?", "Which of my stocks are down?"). Run "Since bought" below.
- The ask names one held asset and no period ("How is my NVDA position doing?"). Run "One holding" below.
- The ask is about this year or a past year. Hand over to `ytd-gains` for gain amounts, and to `holdings-filter` for which holdings win or lose this year, and give no figure.
- The ask is about one earnings report, or about earnings reports alone. Hand over to `earnings-preview`.
- The ask names another period, such as a month. Answer "This covers today, this week and since you bought. For this year, ask for your gains this year; for other periods, see the Dashboard's value chart." and give no figure.
- The OtterBudget tools are not available to you. Answer "OtterBudget is not connected. In claude.ai, Desktop or Cowork, open the plugin's Connectors tab and choose Connect. In Claude Code, run /mcp and choose Authenticate." and give no figure.
- A tool says the connection has no portfolio or lacks portfolio:read. Answer "This connection cannot read a portfolio. Reconnect and approve portfolio:read, or ask a household admin for Investments read access." and give no figure.
- A tool says exchange rates are missing, or `list_holdings` gives no `total`. Say the briefing waits for FX rates and give no figure.

## Inputs

1. Value, units, prices and previous closes: `list_holdings`. Its `total` is the portfolio value in the reporting currency, cash and deposits included. Each holding has `units` (shares and CFD units together), `rate` (one unit of its trade currency in the reporting currency), `providerSymbol` and a `quote` with `price`, `previousClose`, `previousEstimated`, `stale` and `ts`. A `quote` of null means no price.
2. Cash: `list_cash_balances`, per broker and currency, archived brokers included.
3. Targets and caps: `list_allocation_targets`. Each target has `subject`, `level`, `sharePct`, `targetPct`, `bandPts`, `driftPts` and `flags`. `caps.above` lists the lines above a cap.
4. Payouts: `list_upcoming_payouts`, whose rows reach 31 December of next year (`to`). Keep the rows dated from today to 30 days after today.
5. Earnings reports: `list_upcoming_earnings`, with no argument. Each row has `reportDate`, `ticker`, `name`, `timeMark` (`before_open`, `after_close` or null) and `estimated`. Keep the rows dated from today to 7 days after today, in the order the read gives them. Leave out the rows dated before today and the stocks in `noDate`.
6. For the week only: the closes of the last sessions. Call `get_prices` with the `providerSymbol`s of the holdings (50 at most per call), `latestOnly` false, from 21 days before today to today. Call it for no holding without a `providerSymbol`.

## Today

Compute per holding with a `quote` and a `previousClose`, in the reporting currency:

- Change in percent: (`quote.price` - `quote.previousClose`) ÷ `quote.previousClose`.
- Change in amount: `units` x (`quote.price` - `quote.previousClose`) x `rate`.
- The portfolio change since the previous close: the sum of those amounts. Its percent is the change ÷ (`total` - the change).

Rank the holdings by change in percent.

- Gainers: the three holdings with the largest change above 0, largest first.
- Losers: the three holdings with the largest fall below 0, largest fall first.
- A holding appears in one list only. With fewer than three, list the ones there are.

## The week

Use the closes from `get_prices`, in date order. A holding's current session is the date of its `quote.ts`, which is Friday's on a weekend. Its reference close is the fifth close dated before that session, counting back from it, so the reference is the close five sessions before the current session. Ignore a close dated on the current session or later.

- Change in percent: (`quote.price` - reference) ÷ reference, in the holding's trade currency.
- Change in amount: `units` x (`quote.price` - reference) x `rate`.
- The portfolio week change: the sum of those amounts, and its percent against (`total` - the change). Mark it Estimate, and give this reason: "It uses today's units and today's rates, so trades and currency moves during the week are not in it."
- Give every holding its row, ranked by change in percent. The gainers and the losers are chosen as for today, from the week changes. A holding with fewer than five closes, or no `providerSymbol`, gets the mark Incomplete and no week change.

## The other parts

The same for today and for the week.

- Stale prices: the holdings whose `quote.stale` is true, each with its `quote.ts`. Mark every row it feeds Stale: the holding's row and the portfolio change.
- Negative cash: every balance below 0, with its broker, currency and sign. Name an archived broker as archived. With none, say there is none.
- Lines off target: the targets whose `flags` hold `above_target` or `below_target`, and the lines in `caps.above`. Name each line by its `subject`, with its share, its target and band or its cap. A line in both lists is named once. With `waitingForFx` true, say the lines wait for FX rates.
- Payouts of the next 30 days: one row per payout, with its mark, date, name, broker or bank and amount in the reporting currency, with its own-currency amount beside it when it differs. Add the `amountReporting` of these rows for their total; do not take `total`, which counts every row to `to`. Leave out rows dated after 30 days from today and rows dated before today. Where `amountReporting` is null, give the own-currency amount, and say the total waits for FX rates. Amounts are gross.
- Reports in the next 7 days: one row per kept report, with its date written as "19 Nov 2026", its ticker, its name, its time mark ("Before open" or "After close") when it has one, and "Estimated" with the mark Estimate when `estimated` is true. Give no figure and no note of a report. With no row, say "No earnings reports in the next 7 days." When `list_upcoming_earnings` fails, say "Earnings reports could not be read." and answer every other part.

## Marks

Put the mark on the row and give each reason once under the answer.

- Stale: the row's price is stale. Give that price's time.
- Estimate: `previousEstimated` is true, or a close from `get_prices` is marked stale, which means estimated; or a payout is marked `estimate`; or the portfolio week change, as above; or a report's date is estimated, with the reason "Yahoo marks the date as estimated."
- No price: the holding has no `quote`. Leave it out of the change and the movers, and say so.
- Incomplete: a figure a step needs is missing, such as a previous close or a rate. Leave the row out of every figure that needs it and name it.
- A bond or a deposit has no day change. Say once that the change covers the holdings with a quote.

## No period

When the ask names no period, give, in this order:

1. The total value in the reporting currency and its change since the previous close, as "Today" computes them, each with its code and sign.
2. The three largest winners and the three largest losers since bought, as "Since bought" below gives them, each with its amount and its percent. With fewer than three, list the ones there are.
3. The line "For the movers and what is due, ask about today or this week; for this year's gains, ask about this year."

Give no other part of today's answer.

## Since bought

When the ask is which positions win or lose and names no period, list each open stock, ETF and bond position whose Unrealized P&L is above 0 for winning, or below 0 for losing, as the ticker page gives it. Take the figures from `list_holdings`' unrealized figures, cost and lots, in the asset's trade currency, and convert nothing.

- The amount is the Unrealized P&L in the trade currency. The percent is that amount over the money put in: shares over their cost, CFD lots over their opening notional (their `units` x `price`), a bond's coupons landed over its cost. An asset's CFD lots are a row of their own, from `cfd.unrealized` of its broker parts.
- A bond before its first coupon is at 0, so it is neither.
- Rank the rows by percent, the largest gain (or loss) first, with each currency's subtotal and no sum across currencies.
- Open with one sentence that says that the figures are since the member bought each position, and that "this year" is a separate ask.
- Deposits are not positions. Say once: "Deposits are left out; their interest is in your payouts."

## One holding

When the ask names one held asset and no period, give its units, its value in the reporting currency with today's change, and its Unrealized P&L since bought with its percent in the trade currency, and no this-year figure; its gain this year is the `ytd-gains` ask. An ask for advice on it ("Should I sell NVDA?") gets the same figures, and you recommend no buy, no sell and no hold. For a sell's tax, hand over to `sell-tax-preview`.

## The answer

1. Open with the total value in the reporting currency and the portfolio change since the previous close, or for the week, in amount and percent, each with its code and sign.
2. Give the gainers, then the losers: ticker, change in percent, and the amount beside it, ranked by percent.
3. Give the stale prices with their times.
4. Give the negative cash balances.
5. Give the lines off target or above a cap.
6. Give the payouts of the next 30 days.
7. Give the reports of the next 7 days, under the heading "Reports in the next 7 days".
8. Give one "Prices as of" line: the time of the oldest current price used.
9. Give the reasons for the marks.

Every amount carries its currency code, and every change its sign.

## How an answer shows

- Sentence and table: when the answer gives figures or records, open with one sentence that answers the ask, then give them in a Markdown table. A refusal, a question and an answer with no row are sentences only.
- One chart: where your client can draw a chart in the chat, and the answer compares 3 or more figures of one kind, draw the one chart that the Shows line names, unasked, from the table's figures only. Keep the table. Draw no second chart. A summary before a write, a plan and a list whose rows mix flags of different kinds compare no figures and get no chart.
- A dashboard only on ask: when the member asks for a dashboard, or for a page or a report of the answer, and your client can make an artifact, build one page from the same figures, with the parts that the Shows line names. Share or publish it nowhere beyond the member's own private link. Build none unasked. Where your client cannot make one, answer as above and say in one sentence that this client shows no page.
- The same figures: a chart or a dashboard shows no figure the table lacks, and keeps each figure's currency code, its sign, its marks (Stale, Estimate, No price, Incomplete) and the "Prices as of" and "Rates as of" lines.
- One currency per axis: a chart never puts two currencies on one axis. When the figures are in several currencies, chart the rows of the currency with the most rows and name that currency under the chart.

Shows: a table of the movers or the positions, ranked. Chart: horizontal bars of the change or the gain in percent, winners to the right and losers to the left, at most 10 each way. Dashboard on ask: the value and its change, the movers, the winners and losers since bought, the lines off target, and the payouts and reports due.

## Hand-offs

- Gains or performance this year or in a past year: `ytd-gains`.
- CFD exposure or concentration: `allocation-checkup`.
- The watchlist: `watchlist-review`.
- Coupons, maturities or payouts asked on their own: `upcoming-payouts`.
- One broker's cash balance: `cash-check`.
- One earnings report's date, figures or note, or an ask about earnings reports alone: `earnings-preview`.
- Which holdings win or lose this year, or match other Assets filters: `holdings-filter`.
- Everything the member holds, in one total: `my-money`.
- What changed in the app: `whats-new`.
- Spending, budgets or a month against the last: `spending-check`.
- A sell's tax: `sell-tax-preview`.
