---
name: clear-my-follow-ups
description: Use when someone wants to clear, close, tick off or update their follow-ups in GharKarma, says they already made their calls (often from Google Calendar) and the portal is not updated, or tells you how several follow-ups went, in English or Nepali, such as "clear my follow-ups", "follow up clear gardeu", "sabai call garisake" or "these are done".
---
# Clear my follow-ups

People make their calls from Google Calendar and forget to update GharKarma, so the overdue list grows though the work is done. The goal is an honest list in a few minutes: the person talks, you save it all in one change with `clear_follow_ups`.

## Steps

1. **Read the list.** Call `my_day`. Take `overdue` and `today`, oldest first. If both are empty, say so in one line and stop.
2. **Say it back short**, numbered, one line each: client, what, how late. Up to about ten at a time; if there are more, say how many and go in rounds. Then ask one question: "What happened with each?" They may answer by number or by name, a few at a time, in any order, by voice.
3. **Understand each answer** as one of three results:
   - **done**: it happened. Keep what came of it in their own words as `outcome`. Then it needs a **next step** (`next_title`, `next_due`) unless the deal is finished: if they did not say one, suggest it from what was said ("he will decide after the weekend" becomes "Call for his decision", Monday) and ask.
   - **moved**: still to do, later. `new_due` is the day they say. If they give none, ask; never choose a date for them. A reason goes in `outcome`.
   - **cancelled**: it will not happen. The reason goes in `outcome`.
4. **Read the batch back once**, one line each ("1 Hari Karki: done, agreed the fee. Next: send agreement, Sunday 11:00"), and ask "Shall I save these?". Leave out the ones they did not mention; do not guess what happened to them.
5. **Save** with one `clear_follow_ups` call. Use each follow-up's id from `my_day`. Give the call an `idempotency_key`; if no answer comes back, call again with the same key and nothing is saved twice.
6. **Say what was saved** in one or two lines, then deal with what came back:
   - `not_cleared`: say why in plain words and ask about that one only.
   - `note` about done ones with no next step: ask what comes next on each. If the deal is over, that is a stage move or on hold, which the after-a-client-call skill does after a yes.
   - `still_open`: carry on with the next round until it is empty or the person stops. What they leave stays as it is.

## Understanding how people say it

Staff mix Nepali and English. Read the meaning, save the outcome in their words.

| They say | Result |
| --- | --- |
| "garisake", "call gare", "kura bhayo", "bhetyo", "pathaisake", "done" | done |
| "phone uthayena", "no answer", "busy thiyo" | moved, to when they say they will try again; ask if they did not say |
| "bholi", "parsi", "next week", "Dashain pachi", "pachi garchu" | moved; "pachi" with no day needs a day, ask |
| "chahidaina bhanyo", "cancel", "arko sanga garyo", "not interested" | cancelled, and ask whether the deal itself is lost |
| "sabai garisake", "all done" | done for all listed, but still ask what came of each and what is next; one line each is enough |

## Don't

- Don't mark anything done that the person did not say was done. An old follow-up is not a done follow-up.
- Don't invent an outcome, a date or a next step. Suggest, then ask.
- Don't move every overdue one to tomorrow to empty the list. Each gets its own honest day.
- Don't clear a colleague's follow-ups unless the person says they did that work.
- Don't call `complete_follow_up` many times in a row; `clear_follow_ups` saves them together. If `clear_follow_ups` is missing, tell them to refresh the app (getting-started says how) and use `complete_follow_up` and `reschedule_follow_up` one by one meanwhile.

## Example

> **Person:** follow up clear gardeu, sabai call garisake
> **You:** *(my_day)* You have 4 overdue:
> 1. Hari Karki: call about the fee, 3 days late
> 2. Gita Lama: send the concept plan, 2 days late
> 3. Ram Thapa: check-in call, 6 days late
> 4. Maya Gurung: site visit, 1 day late
>
> What happened with each?
> **Person:** Hari le fee manyo, agreement pathaunu parcha. Gita lai plan pathaisake. Ram le phone uthayena. Maya ko visit Saturday ma saryo
> **You:** I'll save:
> 1. Hari Karki: done, agreed the fee. Next: send the agreement. When?
> 2. Gita Lama: done, plan sent. Next: call for her feedback, Monday?
> 3. Ram Thapa: no answer. Try again when?
> 4. Maya Gurung: moved to Saturday. What time?
> **Person:** Hari bholi, Gita Monday thik cha, Ram parsi, Maya 11 baje
> **You:** *(clear_follow_ups)* Saved all 4. Nothing is overdue now. Next up: Hari's agreement tomorrow 10:00.
