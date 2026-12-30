---
name: how-deals-go
description: Use when judging whether a GharKarma deal is healthy, stuck, forgotten or finished, when someone asks why a deal went quiet or what should have happened by now, or whenever another guide (lead-chaser, weekly-pipeline-review, check-on-the-team) needs to read a deal's story rather than its dates.
---
# How deals go at GharKarma

This is background for reading a deal. It changes nothing by itself. Stage names can be renamed by admins, so go by the names the tools return; the meaning below follows the order.

## What each stage should show

| Stage (usual name) | What it means | What a healthy deal shows | A sign something is off |
| --- | --- | --- | --- |
| New / Interested | Just in | A first call logged within a day, and a follow-up planned | No call logged; `needs_follow_up`; weeks old with only "follow up" as a title |
| Qualified | Budget, timing, land and who decides are known | Notes or comments that say those four things; a consultation or site visit planned | Nothing says what the client wants or by when |
| Consultation | A meeting or site visit happened | The visit is logged with what was said; a proposal is the next step, with a date | Visit done and nothing since: we owe them the proposal |
| Proposal / Proposed | A price was given | `proposal_amount`, a `negotiation` with the offer, usually a file in `files.proposal`, and a follow-up to ask for the answer | No amount and no proposal file: it may never have been sent. An `agreement_amount` here means the price is agreed and the stage is behind |
| Won | Agreed and signed | A project made from it (`projects`), the first payment due or received | Won with no project, or `client_payments_due` long overdue |
| Lost | Closed without work | A `loss_reason` | "Not ready yet" on someone who said they would come back: worth a check-in later |

## How long quiet is normal

These are rules of thumb, not rules in the system. Count from `stage_changed_at` and from the last comment or activity that says what was really said. Say "it looks like" when you lean on them.

- **New enquiry, nobody called:** one working day is already late.
- **After a consultation or site visit:** the proposal should go within a week.
- **After a proposal:** a first check within three to four days; two weeks of silence needs a direct call, not another message.
- **"I'll call you back in a few days":** that many days, plus two. After that the ball is ours again.
- **Client said to wait** (a festival, the end of the fiscal year, a land paper, a loan): quiet until then is fine. The deal should be on hold with that reason, or carry a follow-up on that date. If it is neither, that is the thing to fix.
- **Real-Estate:** buyers and sellers move slower. A seller needs a check every few weeks that the property is still for sale; a buyer needs a call when a property that fits appears.

## Who has to move next

Decide this first for every deal; it matters more than how many days have passed.

- **We do**, when: the client asked something nobody answered; we promised a plan, a report, a quote or a visit; a proposal was agreed and nothing was signed; a comment says "need to send…".
- **The client does**, when: they have our proposal and said they would decide; they are waiting on money, land papers or family.
- **Nobody knows**, when the record does not say. Then the next step is to find out, and to write it down.

## Reading the record honestly

- `deal_health` (fresh or rotten) is a label a person set. It is often out of date in both directions. Trust the latest comment over the label.
- `last_communication` is the newest activity's time. When many follow-ups on different deals were ticked off in the same minute, they were cleared together and no client was spoken to then.
- A follow-up titled only "Follow up" or "Call" tells you nothing. Look at the comments for what the call was about.
- `rank` A is hot, then B, then C. A rank A deal with nothing planned is the first thing to raise. A rank nobody has touched in months may no longer be true.
- `referrer_name`: someone vouched for us. A slow answer disappoints two people.
- `client_payments_due` on a deal: this client still owes for earlier work. Raise the payment in the same call, and don't promise new work as if nothing is open.
- `files`: an empty `proposal` count at the Proposal stage, or no `input` files (land papers, photos) after a consultation, is a gap worth one question.
- `is_on_hold` with a `hold_reason` is a decision, not neglect. Leave it, unless the reason has passed.

## When a deal is finished

Suggest closing, with the reason, when: they chose another firm; the phone is dead or three tries got no answer over more than a month; they sold the land or dropped the plan. Suggest on hold, with the reason and a date to look again, when they are real but not now. A long list of dead deals hides the live ones.
