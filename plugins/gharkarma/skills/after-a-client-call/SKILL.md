---
name: after-a-client-call
description: Use when someone tells you about a call, meeting, message or site visit with a client, or wants to record what happened, plan the next follow-up, mark a follow-up done, reschedule one, put a deal on hold, change its rank, or move an opportunity to another stage in GharKarma.
---
# After a client call

Goal: what happened is on record in the person's words, the planned follow-up it answered is closed, and there is always a next step with a date. An open opportunity with no next step is one nobody is chasing.

## Steps

1. **Find the opportunity.** If the person named a client or deal, call `search` (or use the id from earlier in the chat). If more than one matches, list them with their stage and ask which one. Never guess.
2. **Read it.** Call `get_opportunity` for its stage, rank, planned follow-ups, recent activities and the team's latest comments. Use them: if a follow-up "Call about revised plan" is planned and the person just called about the revised plan, that follow-up is the one to complete.
3. **Propose** everything you will record in one short list and ask "Shall I save this?":
   - **The interaction** (`log_interaction`): kind (call, meeting, message, site_visit or other), a one-line summary, the details in their words, and when if not just now.
   - **An offer or an answer to one.** If a price or proposal was given to the client, `record_offer`: the amount, what it includes, how it is paid, what changed since the last offer, and a follow-up in 3 days unless they say otherwise. If the client answered an offer, `record_client_reply`: what they said, the price they asked for if they named one, and their own words. Never work out an amount the person did not say. `get_opportunity` shows the negotiation so far; do not record the same offer or answer twice, and when the whole talk was about the offer, leave out `log_interaction`.
   - **What was learned about the project** (`fill_site_visit_form`), after a site visit or a call that settled any of it: project type, floors, building area, plot, land, budget, timing, who decides, and what we promised. Pass only what the person said; never guess or work out an area. It answers with `missing_for_price`: if anything is there, end with one line on what to ask the client next ("Still needed before a price: building area"). Not for buyers and sellers of property.
   - **The follow-up it answers** (`complete_follow_up`): mark it done with the outcome. If it will not happen at all, cancel it. If it is still to do but later, reschedule it instead (`reschedule_follow_up`).
   - **The next step** (`add_follow_up`): what and when. If the person did not say when, suggest a date from what was said ("he'll decide after Tihar" → the first working day after Tihar) and ask. Never leave an open opportunity without a next step unless the person says so. If a colleague will do it ("Anita will call him back"), pass their name as `for`; they are notified. The follow-up shows in the doer's Planner.
   - **A stage change**, only if what happened moved the deal (see below). Never move a stage the person did not mention without asking.
   - **Other changes** the call revealed: rank (A, B, C), expected fee or close date, site address, put on hold with a reason ("waiting for Dashain"), or a contact's new phone. Use `update_opportunity` or `update_contact`.
   - **A comment for the team** (`add_comment`) only if the person wants teammates told something; the client never sees it. To make sure one of them reads it, name them in `notify`.
   - **Someone else takes it on**: one follow-up (`reschedule_follow_up` with `for`) or the whole deal, see the hand-over-work skill.
4. After yes, make the changes, passing an `idempotency_key` on creates so a retry never records twice. Report what was saved in two or three lines with the links the tools return.

## Stages and when to move

The usual pipeline is New → Qualified → Consultation → Proposal → Won, with Lost possible from anywhere. Admins can rename stages; use the names a tool returns (a wrong name answers with the list).
- **New**: just came in.
- **Qualified**: we know the budget, timing, whether they have land and who decides, and it is worth pursuing.
- **Consultation**: a consultation meeting or site visit has happened.
- **Proposal**: a proposal or fee quote has been sent.
- **Won**: they agreed. Needs the agreed fee in NPR and the agreement date. Ask for both if missing; never invent them. Ask too what closed it (`won_reason`): it is how the firm learns what works.
- **Lost**: needs a reason from the managed list. The usual reasons are Budget, Not ready yet, No land yet, Chose another firm, No response, Not a fit for our services and Other; sellers also have Withdrawn, Sold by owner, Sold by another agent, Sold elsewhere and Price not agreed. Put the client's own words in `loss_note`. "Not ready yet" with a date in mind is often better as on hold plus a follow-up than lost: offer that.

If `move_stage` returns warnings, show them and set `confirm` only after the person agrees.

Buyers and sellers on the property desk are won by recording the sale in the portal, not by moving a stage here.

## Don't

- Don't message the client. These tools only record.
- Don't record what the person did not say, and don't tidy their words into something they didn't mean.
- Don't complete a follow-up that wasn't actually done; reschedule it instead.

## Example

> **Person:** Just spoke to Hari Karki. He liked the revised plan but wants to discuss the fee with his wife. Call him Tuesday.
> **You:** *(search → get_opportunity: Proposal, follow-up "Call about revised plan" due yesterday)* I'll record:
> - Call with Hari Karki, now: "Liked the revised plan; discussing the fee with his wife"
> - Mark "Call about revised plan" done with that outcome
> - Next: call Hari about the fee decision, Tue 22 Dec 10:00
> - Stage stays Proposal
> Shall I save this?
