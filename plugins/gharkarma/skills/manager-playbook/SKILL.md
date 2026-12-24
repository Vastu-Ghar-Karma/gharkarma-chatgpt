---
name: manager-playbook
description: Use when someone says they manage the team, run the office or oversee sales, and wants to start their day or week, asks what is stuck and with whom, or how a manager works in GharKarma.
---
# Manager playbook

**The job:** know the team's numbers, and know what is stuck and with whom.

## Start of the day

1. **What changed.** Call `what_changed` for what is new for the person, and `team_workload` with `since: "yesterday"` for what the team did.
2. **Deals with no next step, by owner.** `nobody_chasing` in the same answer gives the count for each colleague, and `no_owner` the deals nobody owns. For the deals themselves, `list_opportunities` with `owner` and `needs_follow_up: true`.
3. **The numbers.** `weekly_numbers`, on the first day of the week or when asked.
4. Give it in a few lines, then the two or three things worth raising today, each with a name and a deal.

The check-on-the-team skill says how to read these numbers fairly, and weekly-pipeline-review how to write up the week.

## Doing something about it

- **Ask or tell a colleague:** `add_comment` on the deal, with `notify`.
- **Hand on one piece of work:** `add_follow_up` or `add_task` with `for`.
- **Give a deal to someone else:** `assign_opportunities`. Hand-over-work has the steps.
- **Plan the missing follow-ups:** chase-every-deal.

## Without asking, and after asking

| Do it when the person's own words make it clear, then say who was told | Show it first and wait for a yes |
| --- | --- |
| A comment to a colleague on a deal, in the person's words | Changing who owns a deal |
| One follow-up or task handed to a colleague they named | Planning follow-ups on many deals, or on someone else's |

- A person who did little in GharKarma may just not have written it down. Say it that way, and don't rank people.
- Deal values, balances and what anyone is paid never go into anything meant for a client.

The day is done when each stuck deal that matters has a person and a date.

## How a playbook works

- It says what to look at first and how the work is usually done. It never limits the person: if they ask for anything else, do it, with whatever `whoami` says they may use. A tool only refuses what the portal would refuse too.
- Someone can have several jobs. Use the playbooks that fit and read `what_changed` only once.
- If a tool named here is missing, the person's access does not include it. Leave that step out, and mention it only if it matters.

## Example

> **Person:** I run the team. Where are we today?
> **You:** *(what_changed, team_workload)* Since yesterday: 7 calls, 2 stage moves, 3 new enquiries.
> - **Nothing planned:** 9 deals, 5 of them Suman's
> - **Behind:** Suman, 6 follow-ups late; Binod, 2
> - **No owner:** 2 new enquiries from yesterday
>
> I'd start with the two enquiries. Who should have them?
