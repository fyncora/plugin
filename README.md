# Fyncora

Ask Claude about your own money, goals, tasks and habits.

[Fyncora](https://fyncora.com) is a personal finance app that keeps your accounts, spending, budgets,
bills and net worth in one place with your goals, tasks and habits. This plugin connects Claude to
your Fyncora account. Claude then answers from your real figures, adds what you ask it to add, and can
go through your last month with you.

**What you need:** a Fyncora account with an active trial or a Premium plan, your own or your
household's. The plugin itself is free.

**Not financial advice.** Claude answers from the records you keep in Fyncora and explains them.
Fyncora and this plugin are not a financial, investment or tax adviser, and no answer is professional
advice. Decisions about your money stay yours.

## What you can ask

- How much did I spend on groceries each month this year?
- Review my last month. What should I change?
- Which of my goals are behind, and what would bring them back on pace?
- How has my net worth moved over the last year?
- Add a task to renew my passport, due on Friday.
- Set my groceries budget to 300 a month.
- Draft budgets for my biggest categories from the last three months.

## What is inside

- **The Fyncora connector.** One remote MCP server, `https://fyncora.com/api/mcp/mcp`, run by Fyncora.
  You sign in to Fyncora and choose **Allow**. Claude never sees your password.
- **The Month review skill.** Claude goes through a month with you, the last whole one or the one in
  progress: money in, money out, what you kept, the categories that moved, your goals and habits, and
  one thing to change. The skill only reads.

The plugin has no hooks, scripts, commands or agents, and installs nothing else on your computer.

## Set it up

1. Install the plugin. In Claude Code 2.1.275 or later you can also install it straight from this
   repository:

   ```
   /plugin install fyncora --marketplace fyncora/plugin
   ```

2. Connect Fyncora. In Claude on the web, on desktop and in Cowork, open the plugin's page and connect
   Fyncora under **Connectors**. In Claude Code, run `/mcp`, choose Fyncora and sign in. On a Team or
   Enterprise plan, an Owner of your organization adds the connector first.
3. Sign in to Fyncora on the page that opens and choose **Allow**.
4. Try it: "Which Fyncora account are you connected to?"

## What Claude can change

Fyncora answers questions, and it also takes changes to your own records: transactions, accounts,
budgets, envelopes, bills, goals, tasks, projects, areas, trips, habits, shopping items and the share of
income you want to keep. They are saved at once. In a shared household a budget or a shopping list can
be the household's, and the other members see the change. Claude can ask you before it uses a tool: you
choose that under the connector's tool permissions in Claude. A plan for several budgets and imported
history are saved as drafts, and change nothing until you approve them in Fyncora.

Claude cannot delete your records through Fyncora. The one thing it can discard is an import draft that
you have not approved. Fyncora does not move money, pay bills or trade.

To have Claude only read, open **Settings → AI connectors** in Fyncora and choose **Read only** under
**For all connections**.

## Your data

- **What is sent.** When Claude uses Fyncora, it sends the details of that request, such as dates, a
  search word or the task to add. Fyncora sends back the answer, which becomes part of your
  conversation with Claude, under Anthropic's terms. Fyncora does not receive the rest of the
  conversation.
- **What Claude can see.** What you see in Fyncora, no more. An account that someone in your household
  keeps private stays private. Habits can say something about your health, such as sleep or workouts: to
  keep them out, switch off **Habits** for the connection in Fyncora. With **Goals** switched off, the
  name of a goal can still appear where a task, a project or an envelope belongs to it.
- **A category.** When a transaction that Claude adds or imports has no category, Fyncora may ask OpenAI,
  one of its processors, for one. It sends the shop's name or the description, the amount and currency,
  the names of your categories and up to 20 of your earlier choices. **Auto-Categorize** in Fyncora's
  settings switches this off.
- **What Fyncora keeps.** The records Claude added or changed for you and the drafts it saved, the
  reply to each change (so that a repeated request is not carried out twice), the connection, and a
  log of which tool was used, when, and whether it worked. The log holds a one-way fingerprint of a
  request, never its text. All of it is deleted from Fyncora with your account.
- **Where.** Fyncora stores your data in the EU (Ireland). Stytch, an identity provider in the USA,
  handles the sign-in between Claude and Fyncora.

The [privacy policy](https://fyncora.com/legal/privacy) has the full list.

## Disconnect

In Fyncora, open **Settings → AI connectors**, choose the connection and then **Disconnect**. Access
stops at once. To use it again, connect Fyncora in Claude and choose **Allow**. Under the same
connection you can also switch off single areas (money, goals, tasks or habits) or its right to write.

Removing the plugin in Claude does not end that access: disconnect in Fyncora as well. To remove the
plugin itself, remove it where you installed it: on the plugin's page in Claude, or in Claude Code with
`/plugin` (in a terminal: `claude plugin uninstall fyncora`).

## If something does not work

- **Claude does not find Fyncora's tools.** Check that Fyncora is connected (step 2), then start a new
  chat. A chat keeps the tools it started with.
- **The sign-in page or an answer says your plan does not include AI connectors.** The Fyncora account
  you signed in with has no active trial and no Premium plan, neither its own nor one of a household
  it belongs to. Check that you used the right account.
- **An answer says that AI connectors are paused.** They are paused in your Fyncora account. Resume them
  in **Settings → AI connectors**; there is no need to connect again.
- **Claude can read but not add.** Fyncora is set to **Read only**, or **Can write** is off for this
  connection. Both are in **Settings → AI connectors**.
- **The figures look wrong.** Ask Claude which Fyncora account it is connected to, and from which day
  the records of each account begin.

## Help

- [How to connect your AI app](https://fyncora.com/help/ai-and-connectors/connect-your-own-ai)
- Contact: [fyncora.com/contact](https://fyncora.com/contact) or hello@fyncora.com
- [Privacy policy](https://fyncora.com/legal/privacy) and [terms](https://fyncora.com/legal/terms)
- To report a security problem: [fyncora.com/.well-known/security.txt](https://fyncora.com/.well-known/security.txt)

The files of this plugin are under the [MIT licence](LICENSE). The Fyncora name and logo are not part
of that licence.
