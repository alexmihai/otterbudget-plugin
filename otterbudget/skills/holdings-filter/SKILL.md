---
name: holdings-filter
description: "Finds the holdings in the member's OtterBudget portfolio that match the Assets page's filters: winning, losing or flat this year on Total YTD, weight in the portfolio, held since this year or earlier years, price alerts, kind, broker, sector, industry, geography, currency and labels. Use for which positions are winning or losing this year, or which match such filters. Not for gain amounts per asset (ytd-gains), price alerts alone (watchlist-review) or concentration (allocation-checkup)."
---

# Holdings filter

Find the holdings of the connected OtterBudget portfolio that match the filters the member names, by the rules of the Assets page's Holdings filters, from one read. This skill reads only. Compute no figure: every figure is the one `list_holdings` gives, with no conversion, rounding or sum.

## When it applies

- The ask is for the holdings that are winning, losing or flat this year; that weigh at least or at most a share of the portfolio; that were bought this year or are held from earlier years; or that have a price alert, together with another filter. Each of these MAY be narrowed by a kind, a broker, a sector, an industry, a geography, a currency or a label. Answer it.
- The ask is for gain amounts per asset in its trade currency, or this year's gains of sold positions. Hand it off (below).
- The ask names another year. Answer "This uses the current calendar year only, from 1 January to today, as the Assets page's filters do." and give no rows.
- The ask names two or more brokers or banks. Answer "This filters at every broker or at one. Name one, or tick several in the Broker filter on Assets." and give no rows.
- The ask uses a condition that no group below has, such as an amount ("losing more than EUR 500") or a day's move. Answer "The Assets filters cannot select by `<condition>`. They select by YTD performance, Asset type, Broker, Sector, Industry, Geography, Currency, Labels, Price alert, Weight in portfolio and Held since." with the condition named, and give no rows.
- The OtterBudget tools are not available to you. Answer "OtterBudget is not connected. In claude.ai, Desktop or Cowork, open the plugin's Connectors tab and choose Connect. In Claude Code, run /mcp and choose Authenticate." and give no rows.
- A tool says the connection has no portfolio or lacks portfolio:read. Answer "This connection cannot read a portfolio. Reconnect and approve portfolio:read, or ask a household admin for Investments read access." and give no rows.

## Inputs

1. Every row of the Holdings view: `list_holdings`, with no `reportingCurrency`, so every figure is in the member's reporting currency, as on the Assets page. Read every row of `holdings` and of `deposits`, and `ytdYear` and `ytdWaitingForFx`.
2. When the ask names one broker, call it with that `broker`.
3. When the ask names one bank, call it without `broker` and keep only that bank's deposits, by `bankName`, as the Assets page's Broker filter keeps a bank's deposits. No holding matches a bank.

## The groups

Apply each group the ask names, from these fields only:

| Group | Rule | Fields |
|---|---|---|
| YTD performance | Winning above 0, Losing below 0, Flat at 0 or null | `totalYtdReporting` |
| Weight in portfolio | From and To in percent, both ends included, either MAY be left out; a null never matches | `weightPct` |
| Held since | This year, Earlier years | `heldSince` |
| Price alert | Buy at, Sell at, Near, Reached, No alert, as the Assets page matches them; every bond and deposit is No alert | `buyAt`, `sellAt` and their `stage` |
| Asset type | Stock, ETF, Bond, Deposit; in a chat the kind tabs and the chips are one choice | `kind`; every row of `deposits` is a deposit |
| Sector, Industry, Geography, Labels | The row's own; a deposit has no sector and no industry | `sector`, `industry`, `geography`, `labels` |
| Currency | A holding's trade currency, a deposit's currency | `currency` |

- Groups combine with AND, and the options within a group with OR, as in the panel.
- Map the ask's words to the panel's groups and options, and name each one you applied, so the member can set the same filters: "near" is Near; "reached", "hit" or "past" is Reached; "bought this year" is This year; "at least 5%" is From 5.
- Price alert: a Buy at or Sell at option matches a row that has that target. Near and Reached match a row with a target in that stage. No alert matches a row with no `buyAt` and no `sellAt`.
- When the ask ties a stage to one kind of target ("near its Sell at"), keep the rows whose target of that kind is in that stage, and say: "The Assets filter cannot pick a stage of one kind of target; sorting the Price alert column puts these rows first."

## Order

- When the ask uses YTD performance with Winning or Losing, sort the rows by `totalYtdReporting`: the largest gain first for Winning, the largest loss first for Losing.
- Otherwise sort them by `weightPct`, the largest first, with a null weight last.
- Ties go by ticker.

## The answer

1. Open with one sentence that names the groups applied in the panel's words, the brokers and the year (`ytdYear`): "Holdings where YTD performance is Losing and Asset type is Stock, at every broker, in 2026, as the Assets page's filters select them."
2. Give one row per match: the ticker and name, or a deposit's name and bank; its Total YTD with its currency code, its sign and its mark; and its Weight in percent. Add its Held since when the ask uses that group, and the target `priceAlert` names, in the Price alert cell's form ("Sell at USD 250.00 · +2.3% · Near"), when the ask uses Price alert.
3. Give the count as the Assets page's summary row does, "4 of 45 holdings match.", the second number being every row read. When no row matches, say "No holding matches these filters." with that count.
4. Give the marks: Estimate and Stale from `totalYtdMark`, each reason once under the rows, and a "Prices as of" line with the time of the oldest quote among the rows shown.
5. While `ytdWaitingForFx` is true and the ask uses YTD performance, say "Total YTD is waiting for an exchange rate, so every holding counts as Flat until it arrives, as on the Assets page."
6. When the ask uses Weight in portfolio and a row read has a null `weightPct`, say "`<n>` holdings have no weight yet, so no weight range can match them, as on the Assets page."
7. When the ask uses Price alert, say "A price target is not an instruction to buy or sell."
8. End with "Set the same filters on Assets to see these rows in the app."

## Hand-offs

- Gain amounts per asset in its trade currency, or this year's gains of sold positions: `ytd-gains`.
- Price alerts alone: `watchlist-review`.
- Concentration, caps or targets: `allocation-checkup`.
- The holdings' moves today or this week: `portfolio-briefing`.
