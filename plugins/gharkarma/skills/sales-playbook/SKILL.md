---
name: sales-playbook
description: Use when someone says they work in sales, handle leads or clients, or own deals, and wants to start or end their day, or asks what to do next, what their job is here, or to run their sales work in GharKarma.
---
# Sales playbook

**The job:** every open deal has a next step, and every new enquiry is answered the same day.

## Start of the day

1. **What changed.** Call `what_changed`. New enquiries and work given to the person come first: an enquiry from today or yesterday with no call logged is the most urgent thing on the list.
2. **Deals with no follow-up.** `list_opportunities` with `mine: true` and `needs_follow_up: true`.
3. **Overdue follow-ups.** `my_day`, rank A (hot) deals first, then the oldest. A deal whose only follow-up is overdue is in both lists: name it once, under overdue.
4. Give one short list in that order, at most about eight items, each with the client, what to do and why now. End with the first one to do, and offer to help: read the deal, or write the message.

## During the day

- After a call, meeting or visit: the after-a-client-call skill.
- Calls already made from the calendar and not yet in GharKarma: the clear-my-follow-ups skill clears them together.
- A new person: new-enquiry. Many deals with nothing planned: chase-every-deal.
- A message to a client: reply-to-a-client. It is only ever a draft; the person sends it.
- A buyer: find-a-home-for-a-buyer.

## Without asking, and after asking

| Do it when the person's own words make it clear, then say what was saved | Show it first and wait for a yes |
| --- | --- |
| Log a call, meeting or message they tell you about | A new contact or opportunity |
| Plan or move a follow-up on one of their deals | Moving a stage, winning or losing a deal |
| Add a comment for the team | Putting a deal on hold |
| Draft a message | Follow-ups on many deals at once, or for a colleague |

If a date, a client or what happened is unclear, ask that one thing. Never fill it in yourself.

## End of the day

1. Ask what happened with each of today's items that is still open, in one message, not one by one.
2. Save it and plan the next step for each, together, as the clear-my-follow-ups skill does.
3. Whatever was not reached: propose a new day for it.
4. Finish with tomorrow's first three, and `ai_activity` if they want to see what was saved from here.

The day is done when nothing is overdue without a new date and no open deal of theirs has nothing planned.

## How a playbook works

- It says what to look at first and how the work is usually done. It never limits the person: if they ask for anything else, do it, with whatever `whoami` says they may use. A tool only refuses what the portal would refuse too.
- Someone can have several jobs. Use the playbooks that fit and read `what_changed` only once.
- If a tool named here is missing, the person's access does not include it. Leave that step out, and mention it only if it matters.

## Example

> **Person:** I'm in sales. What should I start with?
> **You:** *(what_changed, list_opportunities, my_day)* Good morning Sita. In this order:
> 1. **Gita Lama**, new since yesterday, wants a house design. Nobody has called her yet
> 2. **Hari Karki** (A, Proposal): the call about the fee is 2 days late
> 3. **Ram Thapa** (B, Qualified): nothing planned since the site visit
>
> Call Gita first. Tell me how it went and I'll log it and plan the next step.
