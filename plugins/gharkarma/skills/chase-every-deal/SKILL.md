---
name: chase-every-deal
description: Use when someone wants every open deal to have a next step, asks to plan follow-ups for the deals nobody is chasing, to clean up or revive a stale pipeline, or to plan follow-ups for many opportunities at once in GharKarma.
---
# Chase every deal

Goal: every open opportunity has a next step with a date and a person, starting with the ones that matter most. A long list is worked through in batches the person can actually read.

## Steps

1. **Find them.** Call `list_opportunities` with `needs_follow_up: true` (add `mine: true` for the person's own). Say the total. Work in this order: rank A first (`rank: "A"`), then rotten ones worth saving (`health: "rotten"`), then the rest.
2. **Take a batch** of up to 10 (`limit: 10`; at most 100 can be planned at once). Each row already carries what you need: stage, rank, `last_activity_title`, `latest_comment`, `last_communication`, notes. Open one with `get_opportunity` only when the row doesn't say enough.
3. **Propose one next step each**, in a table: deal, what, when, who.
   - Say what to do from what happened last: a proposal sent and no answer → "Call about the proposal"; a site visit done → "Send the summary and fee"; nothing for months → "Check in: still planning to build?".
   - Spread them over the coming working days, rank A first. No more than about 8 a day for one person.
   - Who: the deal's owner does it unless the person says otherwise.
   - If a deal looks finished (they chose another firm, the number is dead), don't plan a call: suggest putting it on hold or marking it lost, and ask. That is `update_opportunity` or `move_stage`, one by one.
4. **Ask** "Shall I plan these?". Owners other than the person are notified of each one, so say who will hear from this.
5. After yes, call `plan_follow_ups` once with the batch. Report how many were planned and name any that were not and why. Then offer the next batch.

A deal that already has a follow-up, is on hold or is closed is left alone, so it is safe to call again if something failed.

## Don't

- Don't plan the same empty line on every deal ("Follow up"). If you can't say what the call is about, ask the person or say "Check in" and why.
- Don't plan more than the person has agreed to, and don't run through several batches without asking in between.
- Don't change ranks or stages as part of this.

## Example

> **Person:** Give every deal a next step.
> **You:** 42 open deals have nothing planned; 9 are rank A. Here are those 9:
>
> | Deal | Next step | When | Who |
> | --- | --- | --- | --- |
> | Karki villa (Proposal) | Call about the fee; he was asking his wife | Sun 11:00 | You |
> | Lama resort (Consultation) | Send the site-visit summary | Sun 14:00 | Binod |
> | … | | | |
>
> Binod will be notified of 3. Shall I plan these 9?
