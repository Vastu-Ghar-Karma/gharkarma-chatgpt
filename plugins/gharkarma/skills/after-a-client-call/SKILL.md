---
name: after-a-client-call
description: Use when someone tells you about a call, meeting, message or site visit with a client, or wants to record what happened, plan the next follow-up, mark a follow-up done, reschedule one, or move an opportunity to another stage in GharKarma.
---
# After a client call

1. Find the opportunity. If the person named a client or deal, call `search` (or use the id from earlier in the chat). If more than one matches, list them with their stage and ask which one. Never guess.
2. Call `get_opportunity` to see its stage, planned follow-ups and recent activities.
3. Propose, in one short list, what you will record, and ask the person to confirm:
   - The interaction (`log_interaction`): kind (call, meeting, message, site_visit), a one-line summary and the details in their words, and when if not just now.
   - If it was a planned follow-up: mark it done with the outcome (`complete_follow_up`), or cancel it.
   - The next step (`add_follow_up`): what to do and when. If they did not say when, suggest a date and ask.
   - A stage change only if they said the deal moved (`move_stage`). A won stage needs the agreed fee and date; a lost stage needs a reason.
4. After they confirm, make the changes, passing an `idempotency_key` on creates so a retry never records twice. Report what was saved with the links the tools return.

Keep the person's own words in the notes. Never message the client: these tools only record.
