---
name: upcoming-payouts
description: Use when the member asks "When is my next coupon?", "When does my deposit mature?", "Which bonds paid me today?" or about dividends. Coupons and maturities, past and to come.
---

# Payouts

Show the coupons and maturities of the connected OtterBudget portfolio's bonds and deposits: those to come, as the Dashboard's Upcoming payouts card shows them, and those already paid, as Deposits & Bonds shows them. Read only. Give no figure that `list_upcoming_payouts` or `list_past_payouts` does not return, but for the total that "The answer" asks for.

## When it applies

- The ask is for coupons, maturities or payouts to come, such as "When is my next coupon?", "What matures in the next 90 days?" or "When does my deposit mature?". Answer it.
- The ask is about what was paid, or whether a coupon is in the cash, such as "Which bonds paid me today?", "What did my bonds pay me last month?", "How much interest did my deposits earn this year?" or "Did I add my last coupon to the cash?". Run "Past payouts" below.
- The member asks to add a coupon to the cash ("Add this coupon to my cash."). Save nothing and say "Open Deposits & Bonds and press Add to cash on the coupon's row." For a matured bond, say "Open Deposits & Bonds and press Record maturity on the bond's row."
- The ask names a maturity beyond the next 12 months, such as "When does my Fidelis 2031 bond mature?". Run "A maturity beyond 12 months" below.
- The ask is about dividends ("How much did I earn in dividends?"). Give no figure and say "Dividends are not tracked."
- The ask is about gains this year, recording a sell or a matured bond, months that savings would cover, a repeating expense, or subscriptions. Hand over as the hand-offs say and give no figure.
- The OtterBudget tools are not available to you. Answer "OtterBudget is not connected. In claude.ai, Desktop or Cowork, open the plugin's Connectors tab and choose Connect. In Claude Code, run /mcp and choose Authenticate." and give no figure.
- A tool says the connection has no portfolio or lacks portfolio:read. Answer "This connection cannot read a portfolio. Reconnect and approve portfolio:read, or ask a household admin for Investments read access." and give no figure.

## Inputs

1. The rows: `list_upcoming_payouts`, called with no argument. It returns `currency` (the reporting currency), `from` (the day after today), `to` (31 December of next year, where the card ends), `total` (the sum of every row to `to`) and `waitingForFx`, and the rows in the card's order: by date, so the matured rows come first. Each row has `kind` (`coupon`, `bond_maturity` or `deposit_maturity`), `mark` (`coupon`, `matures` or `matured`), `date`, `name`, `isin`, `institutionName` (the broker or the bank), `units`, `amount` with `amountCurrency`, `amountReporting` and `estimate`.
2. A maturity beyond the rows, for a deposit: `list_holdings`, whose `deposits` give `maturityDate`. For a bond: `get_holding` with the ticker or ISIN, whose bond details give `maturityDate`.

## Which rows

The rows reach past 12 months, so cut them first. Count from today, which is the day before `from`.

- Default: every row dated up to 12 months after today (the same day of the month, or the last day of a shorter month), and every matured row. Leave out the rows dated later.
- A shorter window, such as "the next 90 days": the rows dated up to today plus that window, and every matured row.
- An ask about coupons alone or maturities alone: the rows of that kind (a bond or a deposit maturity), and the matured ones among them.
- Keep the card's order.
- An ask longer than 12 months, such as "the next 2 years": give the 12-month rows and say that this skill covers the next 12 months.
- A matured row does not count as a payout in the window. When no row other than a matured one is left, list the matured rows first, then say "No payouts in the next 12 months." or, for a window, that none falls in it.

## A maturity beyond 12 months

1. Find the asset or the deposit in `list_holdings` (a deposit) or call `get_holding` (a bond), and give its maturity date.
2. Give no amount.
3. Say that this answer covers 12 months, so this maturity is not in its list.

## Past payouts

1. Take the period from the ask: today; last month, that calendar month; this year, from 1 January to today; or the period it names; with no period named, the last 30 days with today (from 30 days before today to today). Say which period.
2. Call `list_past_payouts` with that period as `from` and `to`. An ask about one bond passes its ticker or ISIN as `ticker`. An ask about bonds alone passes `kinds` `coupon` and `bond_maturity`, about coupons alone `coupon`, and about deposits alone `deposit_maturity` and `deposit_cancelled`. For the last coupon, pass `kinds` `coupon` and no period, and answer for the rows of the newest date.
3. When `truncated` is true, say that the list shows the newest rows only and that the sums cover every payout of the period. Read a narrower period when the member asks for the rest.
4. Call `list_upcoming_payouts` too. List each of its `matured` rows dated in the period apart, as "awaiting your decision", in no sum.

For what was paid:

1. One row per payout: its date, kind, name, broker or bank, and its amount in its own currency (`amount`, `amountCurrency`), with `amountReporting` beside it when the two currencies differ.
2. Under the rows, give the interest first, from `interestReporting`, as "Interest €974.24". When principal or face value was repaid (`totalReporting` differs from `interestReporting`), give the whole amount apart, as "Paid with principal €21,384.24". Never call principal or face value a gain or income.
3. A row with `depositStatus` `rolled_over` reads "Rolled over". A `deposit_cancelled` row has no amount and reads "No interest".
4. When the member asks whether a coupon is in the cash, follow the row's `cash`: `state` `added` reads "Added to cash" with `received` in the row's own currency, `not_added` reads "Not added to cash", and for `unknown` say that the app does not know.
5. When nothing was paid in the period, say so and name the period.
6. When `waitingForFx` is true, give the amounts in their own currency, give no reporting-currency amount and no sum, and say that the payouts wait for FX rates.
7. Say: "The amounts are gross, deposit interest stays gross, no tax is computed and dividends are not tracked."
8. For an ask by label ("how much did Alex's deposits earn?"), say that the tools give no labels for payouts.
9. Every amount carries its currency. Add no amounts of different currencies yourself.

## The answer

For payouts to come:

1. Open with the rows, one per line, each with: the mark (Coupon, Matures or Matured), the date, the name, the broker or the bank, and the amount in the reporting currency. Add the amount in its own currency beside it when its `amountCurrency` differs from the reporting currency. A bond's row also gives its units.
2. A Matured row reads "Matured" and "awaiting your decision".
3. Give the total of the rows listed, in the reporting currency: the sum of their `amountReporting`, each already rounded to the cent. Do not take `total`, which also counts the rows after 12 months. It may differ from the card's "Total payout".
4. When `waitingForFx` is true, give the amounts in their own currency, give no reporting-currency amount and no total, and say that the payouts wait for FX rates.
5. Say: "The amounts are gross, deposit interest stays gross, no tax is computed and dividends are not tracked."
6. Mark an Estimate row on the row, and give its reason once under the answer: the amount of a bond maturity is estimated.
7. Every amount carries its currency code, and every change its sign. Add no amounts of different currencies yourself.
8. This skill uses no price, so it gives no "Prices as of" line.

## How an answer shows

- Sentence and table: when the answer gives figures or records, open with one sentence that answers the ask, then give them in a Markdown table. A refusal, a question and an answer with no row are sentences only.
- One chart: where your client can draw a chart in the chat, and the answer compares 3 or more figures of one kind, draw the one chart that the Shows line names, unasked, from the table's figures only. Keep the table. Draw no second chart. A summary before a write, a plan and a list whose rows mix flags of different kinds compare no figures and get no chart.
- A dashboard only on ask: when the member asks for a dashboard, or for a page or a report of the answer, and your client can make an artifact, build one page from the same figures, with the parts that the Shows line names. Share or publish it nowhere beyond the member's own private link. Build none unasked. Where your client cannot make one, answer as above and say in one sentence that this client shows no page.
- The same figures: a chart or a dashboard shows no figure the table lacks, and keeps each figure's currency code, its sign, its marks (Stale, Estimate, No price, Incomplete) and the "Prices as of" and "Rates as of" lines.
- One currency per axis: a chart never puts two currencies on one axis. When the figures are in several currencies, chart the rows of the currency with the most rows and name that currency under the chart.

Shows: a table by date. Chart: bars per month in the reporting currency when the rows span 3 months or more, else one bar per row when there are 3 rows or more; for what was paid, the bars show the interest. Dashboard on ask: the table and the chart.

## Hand-offs

- Gains earned this year: `ytd-gains`.
- Recording a sell or a matured bond as a trade: `log-trade`.
- Months that savings would cover: `can-i-afford`.
- A repeating expense: `log-expense`.
- Subscriptions or what the member spends: `spending-check`.
