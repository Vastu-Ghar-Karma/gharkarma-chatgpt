---
name: weekly-pipeline-review
description: Use when someone asks how sales are going, for weekly numbers, a pipeline review, why deals are being lost, which deals are stuck or not being chased, or for a summary to discuss in a team meeting.
---
# Weekly pipeline review

Goal: a short, honest picture of the pipeline that ends in a few specific actions. Read only; change nothing unless the person asks afterwards.

## Steps

1. **Numbers.** Call `weekly_numbers` (4 weeks by default, up to 12; weeks run Sunday to Saturday, Kathmandu time). It gives per week: new opportunities, reached Qualified, proposals sent, won and lost with reasons. Won amounts appear only for people who see deal values; don't mention amounts otherwise.
2. **Nobody chasing.** Call `list_opportunities` with `needs_follow_up: true` (add `mine: true` if they asked about their own). These are open, not on hold, with nothing planned today or later.
3. **Hot deals.** Call `list_opportunities` with `rank: "A"`. For the few that matter most, `get_opportunity` shows the last activity and next follow-up.
4. **Gone rotten.** Call `list_opportunities` with `health: "rotten"`: the deals staff marked as going bad. Every row also carries `deal_health`, so a list from another step already shows which of its deals are rotten.
5. **Stuck at a stage**, if asked: `list_opportunities` with `stage: "Proposal"` (or another stage name), newest activity first; the ones at the bottom have gone quiet longest.
6. Write the review (format below).

## How to read the numbers

- **Activity, not conversion**: each number counts what happened that week, not what became of that week's new opportunities. A deal that came in months ago can be won this week, and one opportunity can have more than one proposal, so wins can exceed new ones. Never present the numbers as a funnel or a conversion rate ("40% of new leads qualified"); say what happened ("11 reached Qualified, 6 proposals went out"). Over several weeks, a stage that keeps lagging the one before it (many qualified, few proposals) is still worth raising as a question.
- **This week vs. the average** of the earlier weeks, not just vs. last week; weeks are small and noisy, so say "about the same" when the difference is one or two.
- **Loss reasons**: name the top one or two with counts. "No response" growing usually means follow-ups are slipping; "Budget" means qualification is happening late.
- Don't over-read: with fewer than ten opportunities a week, talk about patterns over the whole period, not single weeks.

## Format

**Last 4 weeks**: 23 new, 11 qualified, 6 proposals, 2 won, 5 lost
**This week**: 7 new (above the 5 average), 1 proposal, 0 won
**Why we lose**: No response (3), Budget (2)
**Nobody is chasing (4)**: Ram Thapa (Qualified, A), Gita Shrestha (Proposal), …
**Hot deals**: Hari Karki (Proposal, follow-up Tue), …
**Gone rotten (3)**: Sita Rai (Qualified, no reply since 2 Dec), …

Then two or three suggested actions, each specific: "Plan follow-ups for the 4 nobody is chasing, starting with Ram Thapa (rank A)". Offer to plan those follow-ups; do it only after they say yes, using the chase-every-deal skill.

## Don't

- Don't compute percentages from tiny numbers ("100% win rate" from 1 of 1).
- Don't blame people; the review is about deals, not staff. For who has what and who is behind, use the check-on-the-team skill.
- Don't change ranks, stages or follow-ups in this skill without being asked.
