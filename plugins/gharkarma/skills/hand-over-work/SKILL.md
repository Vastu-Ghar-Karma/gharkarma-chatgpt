---
name: hand-over-work
description: Use when someone wants to give work to a colleague in GharKarma, such as one follow-up, a task, a deal or several deals, an inbox conversation, or everything they have before going on leave, or wants to tell a colleague something about a deal.
---
# Hand over work

Goal: the right colleague has the work, knows what it is about, and nothing falls between two people.

## Which tool

| The person wants to | Use |
| --- | --- |
| Have a colleague do one thing on a deal by a date | `add_follow_up` with `for` |
| Pass on a follow-up already planned | `reschedule_follow_up` with `for` (its time stays unless you give `due`) |
| Give a job that is about no deal | `add_task` with `for` |
| Make a colleague the owner of a deal, or many at once (up to 100) | `assign_opportunities` |
| Have a colleague answer a client in the inbox | `assign_conversation` |
| Only tell a colleague something about a deal | `add_comment` with `notify` |

The colleague is notified each time. If two names match, ask which one. On a project that agrees its tasks, a task given to a colleague waits for their yes (`waits_for`): say it was proposed, not that it is theirs.

## Giving a whole deal

1. Read it first (`get_opportunity`): stage, planned follow-ups, what was said last.
2. Ask two things if they were not said: what the new owner should know (one or two sentences, in the person's words), and whether the planned follow-ups go along.
3. Say what will happen: which deals, to whom, the note, and that the person may no longer see them afterwards if they only see their own.
4. After yes, call `assign_opportunities` with `note` and `move_follow_ups`. Report what was assigned and anything that was not. If follow-ups stayed with the last owner, say how many.

If the tool is not available, the person's access does not include changing owners: an admin or their manager can, or they can hand on the follow-ups instead.

## Before going on leave

1. `my_day` and `my_plan` for what is due while they are away; `list_opportunities` with `mine: true` for their deals.
2. Propose, deal by deal, who covers and what they must do. Usually handing on the follow-ups that fall in those days is enough; the deals stay theirs.
3. After yes, do it in one go and give a short list the person can send to the team themselves.

## Don't

- Don't choose the colleague yourself; suggest one only if the person asks, and say why.
- Don't give away anything before the person says yes.
- Don't put a seller's confidential details or anything from the accounts in a note.

## Example

> **Person:** Anita will take the Karki villa from here.
> **You:** *(get_opportunity: Proposal, "Call about the fee" planned Tue)* I'll make Anita Shrestha the owner of Karki villa and tell her. Two things: should Tuesday's call go to her too, and is there anything she should know?
> **Person:** Yes, and tell her he prefers mornings.
> **You:** *(assign_opportunities with note and move_follow_ups)* Done: Anita owns Karki villa and has Tuesday's call. She'll see "He prefers mornings" in the discussion.
