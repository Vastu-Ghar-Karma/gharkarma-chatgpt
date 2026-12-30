---
name: plan-my-day
description: Use when someone wants to plan their day or week, add a task or reminder, give a task to a colleague, tick something off, move or reschedule several things, see what they gave others, or tidy what is overdue in their GharKarma Planner.
---
# Plan my day

Goal: the person's Planner says what they will really do and when, with nothing quietly forgotten. The Planner holds their tasks (about a project, or about Accounts, Office or Personal) and their opportunity follow-ups in one list, the same list they see in the portal.

## Steps

1. **Read the Planner.** Call `my_plan`. It groups open tasks and follow-ups into overdue, today, tomorrow, next_7_days, later and no_date, Kathmandu time. Each item says whether it is a task or a follow-up, what it is about, its day and time, and who gave it.
2. **Propose a plan** in a short list, before changing anything:
   - Keep what has a fixed time (meetings, site visits, calls booked with a client) where it is.
   - Put overdue rank A follow-ups and urgent tasks first.
   - Fit the rest around them, about 6 to 8 things in a day. Say plainly what will not fit, and suggest a day for it.
   - Suggest a day for anything with no date that has been waiting.
   - On projects that agree their tasks, `my_plan` also lists `needs_your_answer` and `waiting_on_others`. Put what needs the person's answer first: a colleague is waiting. They accept, ask or suggest a change in the portal, at the item's link; never say yes for them.
3. **Ask** "Shall I move these?" and wait for a yes. Then call `move_plan_items` once per new day (up to 200 items each), and report what moved, anything that could not, and any `asked`: tasks whose new day waits for a colleague's yes, so the old day still stands. Give the Planner link.

## Adding and giving tasks

- **Where it belongs.** A task is about a project or one of three areas: **Accounts** (bills, VAT, payments, bank), **Office** (supplies, IT, admin, staff matters) or **Personal** (only the person ever sees it). If it isn't clear which, ask. Work about an opportunity is that opportunity's follow-up: use `add_follow_up`, not `add_task`.
- **When.** A day (`today`, `tomorrow` or YYYY-MM-DD) and, if it has one, a time (HH:MM). Work out dates like "Friday" or "after Tihar" yourself from today's date in the answer, and say the date back.
- **Kind.** call, meeting, site_visit or message when it is one of those; otherwise a to-do.
- **Repeats.** For work that comes round ("the VAT return every month", "rent on the 1st"), set `repeat`: `weekly`, `monthly` or `nepali_month` (the same day of each Nepali month, as VAT and salaries usually go), with the first day. Finishing it adds the next one; tell them its date (`next_day`).
- **Giving it to someone.** Use `for` with their name, on `add_task` or `add_follow_up`. Say who will be notified before you save. If two names match, ask which one. A personal task can't be given to anyone.
- **Checklists** for tasks with steps ("levels, rebar spacing, photos").
- Pass an `idempotency_key` on creates so a retry never adds twice.

## Catching promises

When the person says they will do something later ("I'll send her the drawings Friday", "remind me to pay the electricity bill on the 28th"), offer to add it to the Planner. Add it only after they agree.

## Ticking off and changing

- "Done with the VAT return": `finish_task`. Whoever gave it is told. An agreed project task goes to its reviewer instead: say who checks it (`waits_for`), not that it is done. If it needs a photo or file, they send it from the portal. For a follow-up, use the after-a-client-call skill: it logs what happened and plans the next step.
- "Stop repeating this": `update_task` with `repeat: none`.
- Changes to one task (day, time, priority, notes, who does it, checklist lines ticked by their words): `update_task`. Use `add_note` to add to notes, never to replace them unless asked.
- Marked done by mistake: `finish_task` with `reopen`.

## What I gave others

"What have I given others that's still open?": `my_plan` with `show: given_by_me`. List each with who is doing it and how late it is. Offer to give one to someone else or move its day, but don't chase colleagues on the person's behalf.

## Don't

- Don't move, finish or give away anything before the person says yes.
- Don't delete tasks: the tools can't. If something should go, suggest finishing it or tell them to delete it in the portal.
- Don't complete a follow-up given to someone else, and don't read anyone else's Planner.
- Don't put task titles from other people's work into the brief unless they gave it to the person or the person gave it to them.

## Example

> **Person:** Plan my day.
> **You:** Here's what's on today, with 2 overdue:
> - 09:00 Renew licence (Personal)
> - 11:00 Call Hari Karki about the revised plan (Karki villa, overdue 2 days, rank A)
> - 14:00 Site visit, Karki villa design: levels, rebar spacing, photos
> - Send the VAT return to the accountant (Accounts, urgent)
> - Call the printer (Office, overdue 1 day)
>
> That's a full day. I'd move "Order business cards" and "Update the price list" to tomorrow. Shall I move those two and put the Hari call at 11:00?
