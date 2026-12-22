---
name: keep-the-accounts
description: Use when someone asks about GharKarma's own money (account balances, what came in or went out, salaries, office expenses, what an expert was paid or is owed, a monthly report), or wants to record a payment, a receipt or a transfer, or plan a contract with an expert.
---
# Keep the accounts

Goal: the person gets the right figure, or the right entry is recorded once. These are GharKarma's own books: the company's bank, wallet and cash accounts and its contracts with outside experts. Only people with Accounts access have these tools; if they are missing, call `whoami` and say so plainly.

## Looking things up

| They ask | Call |
| --- | --- |
| "How much is in the bank?" | `account_balances` |
| "What did we pay Hari Structural in Mangsir?" | `list_cashflow` with `expert` and `month` |
| "Office expenses this month", "Sita's salary" | `list_cashflow` with `show`, or `query` for a person on salary |
| "How did we do this year?" | `money_by_month` |
| "Whom do we still owe?" | `owed_to_experts` |
| "What did we agree with Hari Structural for the Karki villa?" | `list_team_contracts` with `expert` and `project` |

- **Months.** The books are read in Nepali months. Pass the person's own words ("Mangsir 2083", "5 Poush 2083"); never convert a Nepali date yourself. Say dates back in the calendar they used.
- **Totals.** Use `totals` for "how much", never your own sum of the rows on one page.
- **When `private_left_out` is there,** say the figures are without salaries and the owner's money.
- **Owed.** `proposed` is not owed yet, and `paid_without_contract` may lower what is. Mention either when it is not zero.

## Recording money

`record_money` writes down money that has **already** moved. It pays no one.

1. **Get what is needed:** in, out or transfer; the amount; which account; the day; what it was for. Ask for what is missing in one question. Never guess the account.
2. **Paying an expert:** call `list_team_contracts` with their name first, and pass the `contract` it pays. If it is for none of them, ask, then pass `no_contract`.
3. **Read it back** in one line and wait for a yes: "Rs 20,000 out of the bank today to Hari Structural for the Karki villa structure contract. Record it?"
4. Call `record_money` with an `idempotency_key`, then give the new balance and the link.

- If it says the entry **may already be recorded**, show the person that entry. Use `confirm` only when they say this is another one.
- A salary has the category Salaries and the person's name in `description`; it is not an expert's payment.
- Several entries at once (a list, a photo of a bill, a bank statement): show them all as a short table, get one yes, then record them one by one and say which could not be.
- **A mistake** is edited or voided in the portal by someone allowed to. Never record an opposite entry to cancel one. Give the link.
- Money that has not moved yet is a reminder, not an entry: offer `add_task` in the Accounts area.

## Planning a contract

`plan_team_contract` with the expert, the project (or a `label` when there is none), the proposed amount, the kinds of work and the scope in the person's words. Say that it stays proposed until someone allowed to finalizes the agreed amount in the portal. A new expert is added in the portal's Providers first.

## Keep it inside

Balances, salaries, the owner's money and what experts are paid never go into anything meant for a client, a partner or an expert, and never into a comment, a task given to someone else or an inbox reply.
