---
name: month-review
description: Review a month in Fyncora, either the last whole month, the month so far or two months side by side, with money in, money out, what was kept, the categories that moved, where goals and habits stand today, and one thing to change. Use when the user asks how their month went or is going, wants a monthly money review or check-in, compares two months, or asks where their money went last month.
---

# Month review

Review a month from the records the user keeps in Fyncora, and end with one thing to change. The
review only reads: it adds and changes nothing.

It uses seven tools of the Fyncora connector: `get_months`, `get_financial_summary`, `list_accounts`,
`analyze_spending`, `query_transactions`, `list_goals` and `list_habits`. If none of them is
available, Fyncora is not connected yet. Say so, name where to connect it (in chat and Cowork under
Connectors on the plugin's page, in Claude Code in its list of MCP servers), and stop there.

## Which month

- **The last whole month**, unless the user names another: follow the steps as they stand.
- **The month so far.** In step 1 call `get_financial_summary` as well: it has what came in, went out
  and was kept in the month in progress. In step 3 call `analyze_spending` with `period: "month"`. Say
  which days the review covers. That answer sets the days so far against the whole month before, so
  leave its changes out; to compare, call it with `from` and `to` for the same days of that month.
- **Another month, or two side by side.** In step 1 call `get_months` with enough `months` to reach the
  older one (13 for the same month last year, 24 at most). In step 3 call `analyze_spending` with `from`
  and `to`, once for each month, and compare the two answers: the change inside each one is against the
  days just before it. Answer the question first, and leave out goals and habits, which are today's.

## Steps

Take all the steps before you write: a later one can change what an earlier one means.

1. **The month.** Call `get_months` with `months: 3`. It has whole months only, so the newest one is the
   last whole month: name it. Give what came in, what went out and what was kept, with the keep rate
   beside its target when there is one, and say how it compares with the two before. Money parked in
   envelopes is neither spent nor kept: give it too, or the figures do not add up. When more went out
   than came in, say by how much and leave the rate out.
2. **Is it all there?** Call `list_accounts` and read each account's first and last payment day. An
   account the user is paid into or pays from that begins after the month did, or stops well before it
   ended, covers only a part of it. Say from which day to which before you call the month better, worse
   or empty. When such an account covers only one of two months, the comparison is not a fair one: say
   so, and compare an account that covers both, with `query_transactions` and its `account`.
3. **Where it went.** Call `analyze_spending` with `months: 1`. It sets the last whole month against the
   month before. Name the three largest categories. When **Uncategorized** is among them, say how many
   entries have no category.
4. **What moved.** Take the two or three categories whose amount changed the most in money, up or down,
   counting one that had nothing the month before. For each, call `query_transactions` twice with that
   `category` ("Uncategorized" works too) and `groupBy: "merchant"`: once with the first and last day of
   the month as `startDate` and `endDate`, once with those of the month before. Name the merchants whose
   amounts differ. An answer lists its ten largest merchants and says what the others come to: one that
   is missing from a month's ten may be among the others, so do not call it new or gone. When what came
   in changed by more than a fifth, make the same two calls with `type: "income"` instead of a category.
   A payment that is in the wrong category, has none in one of the months, or looks recorded twice (same
   day, same payee, nearly the same amount, sometimes on two accounts) is not a change: say what it is
   instead. Name no rise or fall whose entries you have not seen.
5. **Money moved, not spent.** Look among those entries for payments to or from the user's own name, with
   words that say transfer or top-up, to a broker or a savings account, or for the bill of a card whose
   purchases are recorded too. Fyncora counts them as spending or income until they are marked as
   transfers there. When they are a large part of the month, open the review with that: their sum, the
   month without them, and the question whether that is what they are. Do not call such a month
   overspending.
6. **Goals, as they stand today.** Call `list_goals`. Name at most three that are behind their pace, past
   their date or over their limit, with what would bring one back when the answer has it. When that is
   more than the user keeps in a month, say that the date or the amount has to change. Leave out a goal
   without figures whose date is still ahead. One line is enough for the goals that are on pace.
7. **Habits, one line.** Call `list_habits`. It gives each habit over its own window as it stands now
   (today, this week, this month so far, the last days), never a month that is over: for such a month,
   say so. Name a habit that is over its limit and what is left of a weekly or monthly one. Leave out a
   daily one that is not done yet, because the day is not over.
8. **One thing to change.** End with one suggestion for the weeks ahead, in one sentence, with the figure
   from the steps above that led to it: a category to watch, a goal to feed, a habit to pick up, or, when
   much of the spending has no category or is money moved, the entries to sort out first.

## The answer

Start with one sentence that answers the question. Put what came in, went out and was kept in a small
table beside the months it is compared with. Keep the rest under about 200 words, and under about 120
when the user asks for a short one. Write in the user's language and number format, keep the names of
categories, goals and habits as they are, and name no tools or fields.

## Keep to the records

- Every figure comes from a tool's answer, or is a sum or a difference of such figures, in the currency
  the answer gives. Pass on what an answer says about amounts left out because there is no exchange rate,
  about amounts that were converted, and about accounts of the household.
- When a month has no records, say that it is empty and from when the records begin. Take that from the
  accounts' first payment days, because one old entry can put the first month of `get_months` years too
  early. An estimate has no place in the review.
- A connection may be limited to some areas. When the tools for one are missing or refuse, leave that
  part out and say which one.
- Not financial advice. The review explains the user's own spending and saving from their records. It is
  no professional financial, investment or tax advice: it makes no recommendation to buy, sell or hold an
  investment, and it suggests no product or plan. When the user asks what to do with an investment, a
  loan, a pension or their taxes, say that this is not professional advice and that a qualified adviser is
  the one to ask.
- When the user asks afterwards for one budget at an amount they name, set it: it is saved at once and the
  answer links to where they can undo it. A plan for several budgets is saved as a draft, and changes
  nothing until they approve it in Fyncora.
- Fyncora moves no money. When the user wants to pay or transfer, say so and offer to record the payment
  instead.
