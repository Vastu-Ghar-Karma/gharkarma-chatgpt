---
name: daily-brief
description: Use when someone asks what is on their day, their follow-ups, what is overdue, what to do next, who to call, or for a morning or end-of-day summary of their GharKarma work.
---
# Daily brief

The goal is a brief someone can act on in two minutes, with the most important call at the top. Read only; change nothing here.

## Steps

1. In the morning, or when the person has been away, call `what_changed` once: work given to them, mentions, and what colleagues did on their deals since they last looked. Put at most three lines of it in the brief, only what changes what they should do today; the catch-me-up skill gives the rest.
2. Call `my_day`. It gives follow-ups overdue, due today and in the next 7 days (Kathmandu time), each part with up to 100 listed and its total, and the person's Planner tasks under `tasks`, grouped the same way.
3. Call `list_opportunities` with `mine: true` and `needs_follow_up: true`. These are the person's open opportunities with nothing planned: nobody is chasing them.
4. If `whoami` (or an earlier answer) shows property access, also call `needs_attention` for the property desk's to-do list: drafts and what each lacks, owners due a call to confirm the property is still for sale, and new buyer matches nobody has decided on.
5. If `inbox_conversations` is available, call it (their own conversations) for clients waiting on a reply: conversations whose last activity is recent and that the person is handling. Name them; do not read every one.
6. If one item clearly matters most and the reason is not obvious from `my_day`, call `get_opportunity` on that one only, to say why (stage, rank, what was said last time). Do not open every opportunity.
7. Write the brief (format below), then end with one suggested next step and an offer: "Tell me how it went and I'll log it." If five or more are overdue, offer instead to clear them together: many are calls already made and never ticked off (the clear-my-follow-ups skill).

## How to order things

Most urgent first:
1. Overdue follow-ups on rank A opportunities, oldest first.
2. Other overdue follow-ups and tasks, oldest first. Anything more than 7 days late is worth calling out: either do it today or reschedule it honestly.
3. Today's follow-ups and tasks, in time order. Site visits and meetings first if they have a fixed time. Urgent tasks with no time after them.
4. Opportunities nobody is chasing, rank A first. Each needs a follow-up planned, even if it is "call to check in next week".
5. This week: a count, then the next few by day.
6. Inbox conversations waiting on the person, newest first.
7. Property desk items.

## Format

Keep it short: one line per item, client name first, then what and how late or when. Use the person's first name once at the top.

**Overdue (3)**
- Hari Karki: call about revised plan, 3 days late (Rank A, Proposal)
- …

**New since yesterday**: Binod gave you Gita Lama's house; Anita commented on Karki villa: "He can meet on Saturday"

**Today (2)**
- 11:00 Sita Rai: site visit, Bhaisepati
- …

**Nobody is chasing (2)**: Ram Thapa (Qualified), Gita Shrestha (New)

**This week**: 6 more, next one Mon 21 Dec, Kamal KC: meeting

**Property desk**: 2 drafts need a map pin (GK-140, GK-141); owner of GK-118 due a call to confirm it is still for sale; 3 new buyer matches to decide.

If a part's total is bigger than what was listed, say "and 8 more". If a part is empty, leave it out. If everything is empty, say so in one line and suggest looking at the opportunities nobody is chasing or the property desk.

## End-of-day variant

When asked for an end-of-day summary, lead with what is still open from today (due today and not done), then what is first tomorrow. Offer to log outcomes or reschedule what will not happen; do it only after they say yes, following the after-a-client-call skill. Then call `ai_activity` and say in one line what was saved in GharKarma from here today ("Saved today: 4 calls, 3 follow-ups, 1 stage move"), so they can spot anything missing or wrong.

## Don't

- Don't mark anything done, reschedule or log calls in this skill. Use the after-a-client-call skill for one follow-up, the clear-my-follow-ups skill for many, and the plan-my-day skill for tasks, and ask first.
- Don't list every field of every follow-up. The brief is for scanning.
- Don't guess why something is overdue.

## Example

> **Person:** What's on my day?
> **You:** Morning, Sita. 3 overdue, 2 today.
> **Overdue**: Hari Karki: call about revised plan, 3 days late (A, Proposal) · Ram Thapa: send fee quote, 1 day late · Gita Shrestha: check-in call, 9 days late
> **Today**: 11:00 Bina Gurung: site visit, Bhaisepati · 15:00 Kamal KC: meeting at office
> **Nobody is chasing**: Suman Lama (Qualified)
> Call Hari first: it's your only rank A and the proposal is waiting on him. Tell me how it went and I'll log it.
