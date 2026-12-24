---
name: check-on-the-team
description: Use when a manager asks what the team did today, who is behind, what a colleague has open or is working on, whose deals are not being chased, which deals have no owner, or wants to prepare for a one-to-one or a morning meeting.
---
# Check on the team

Goal: the manager knows in a minute where work is stuck and with whom, and leaves with one or two things to do about it. Read only, until they ask for a change.

## Steps

1. **The whole team.** Call `team_workload` (today by default; `since: "yesterday"` for a morning meeting, a date for a week). People come with the most behind first.
2. **One person.** Call it with `colleague`: what is overdue, which of their deals nobody is chasing, and what they did. For all their deals, `list_opportunities` with `owner`.
3. **Deals nobody owns.** If the answer has `no_owner`, list them with `list_opportunities` and `owner: "nobody"`, and offer to give them to someone.
4. **Offer the fix**, one line each: plan the missing follow-ups (the chase-every-deal skill), or move some deals to a colleague with room (the hand-over-work skill). Do it only after a yes.

## How to read it

- `follow_ups_overdue` and `oldest_overdue` say who is behind. `nobody_chasing` says which deals will go quiet next.
- `did` counts only what was written in GharKarma. A low number may mean the calls were not logged, not that nothing was done. Say it that way.
- Compare people with care: someone with 40 deals and 3 late is doing better than someone with 4 deals and 3 late.
- If the answer has a `note` that the person sees only part of the deals, say so before giving any number.
- Planner tasks are private to the people on them and are not in these numbers.

## Format

**Today**: Anita 4 calls and 1 stage move, Binod 1 call, nothing recorded by Suman
**Behind**: Suman, 6 follow-ups late (the oldest since 12 Dec); Binod, 2
**Nobody chasing**: 9 deals, 5 of them Suman's
**No owner**: 2 new enquiries

Then one or two suggestions, each specific: "Suman's oldest is the Karki villa call, due 12 Dec. Shall I list the six?"

## Don't

- Don't judge or rank people, and don't guess why someone is behind.
- Don't write to a colleague or move their work without a yes.
