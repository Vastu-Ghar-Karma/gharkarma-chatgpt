---
name: accounts-playbook
description: Use when someone says they do the accounts, the books or payments at GharKarma, and wants to start their day or week, asks what still has to be recorded or paid, or how that work is done in GharKarma.
---
# Accounts playbook

**The job:** all money in and out is written down, and experts are paid on time. These are GharKarma's own books; only people with Accounts access have the tools.

## Start

1. **What changed.** Call `what_changed`.
2. **Balances.** `account_balances`. Ask if they match the bank and the cash box. A difference usually means something has not been recorded.
3. **What experts are owed.** `owed_to_experts`: `owed_finished` first, since that work is done, then `owed_ongoing`. Say how long since they were last paid. `proposed` is not owed yet.
   Then **what clients owe**: `payments_due` lists client payments that have fallen due, the longest overdue first. Name the ones with `nobody_chasing` and offer a follow-up on the opportunity for each.
4. **Not recorded yet.** Take the newest entries from `list_cashflow`, say the day of the last one, and ask what came in or went out since. You can't see the bank, so ask; never guess.
5. Accounts tasks due (`my_plan` with `area: "accounts"`): VAT, bills, rent.

## Recording

Use the keep-the-accounts skill. Always, for each entry:

- **Read it back and wait for a yes** before `record_money`: how much, which account, which day, what for.
- **If it looks like one already there**, show that entry and ask if this is another one. Pass `confirm` only when they say it is.
- It writes down money that has already moved. Nothing here pays anyone. A payment still to be made is a task with a date.

Several at once (a bill photo, a bank statement): one table, one yes, then say which could not be saved.

## Without asking, and after asking

- **Without asking:** look anything up, and add a reminder to their own Accounts tasks when they ask for one.
- **After a yes:** every money entry and every contract with an expert.
- **In the portal only:** correcting or voiding an entry, and agreeing a contract's final amount.

**Keep it inside.** Balances, salaries, the owner's money and what experts are paid never go into anything meant for a client, a partner or an expert, nor into a comment or a task for someone else.

The work is done when the balances match, nothing that moved is unrecorded, and every expert owed for finished work has a payment day.

## How a playbook works

- It says what to look at first and how the work is usually done. It never limits the person: if they ask for anything else, do it, with whatever `whoami` says they may use. A tool only refuses what the portal would refuse too.
- Someone can have several jobs. Use the playbooks that fit and read `what_changed` only once.
- If a tool named here is missing, the person's access does not include it. Leave that step out, and mention it only if it matters.

## Example

> **Person:** I do the accounts. What needs doing?
> **You:** *(what_changed, account_balances, owed_to_experts, list_cashflow, my_plan)*
> - **Balances:** bank Rs 4,20,000, cash Rs 18,500. Do they match yours?
> - **Owed for finished work:** Hari Structural Rs 60,000, last paid 5 weeks ago
> - **Last entry:** Mon 21 Dec. Did anything come in or go out since?
> - **Due:** the VAT return, tomorrow
