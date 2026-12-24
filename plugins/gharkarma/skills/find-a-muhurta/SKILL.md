---
name: find-a-muhurta
description: Use when someone wants an auspicious date or time (muhurta, sait) for a client's ceremony, such as Bhumi Puja, the main door, casting the roof slab, Griha Pravesh, a wedding or travel, or wants to save, change or cancel a ceremony date on an opportunity or project in GharKarma.
---
# Find a muhurta

Goal: the client is offered a few good dates, the one they choose is saved on their opportunity or project, and everyone understands that an astrologer confirms it before anyone relies on it.

## Steps

1. **Know what it is for.** The occasion and roughly when. If it is for a client, find their opportunity or project with `search`; if more than one fits, ask which. The main door also needs the way it faces, and travel the way they go.
2. **Look.** Call `find_good_dates` with the occasion, the month and the client's `opportunity` or `project`. Naming the client checks the dates against their birth star when their birth details are saved. If the answer says they were not used, tell the person what is missing: the dates are then general ones for the place.
3. **Offer three at most**, best first, each with its weekday and why it is good. Mention `saved_dates` if some were already offered or chosen. If a month has no good dates, say so and look at the next one; do not stretch a mixed date into a good one.
4. **Hours.** For a date they like, call `find_good_dates` again with `day` for the better hours and the hours to avoid. Times are on the clock of the place.
5. **Save, after yes.** `save_ceremony_date` with status `offered` for dates being put to the client, or `chosen` once the client has said yes. Pass an `idempotency_key` on new dates. Choosing one cancels the other dates offered for the same ceremony: say so first.
6. Say what is left: an astrologer confirms the date, and a colleague marks it confirmed in the portal. Give the link.

To put the dates in a message to the client, draft it with the reply-to-a-client skill.

## Don't

- Don't say a date is fixed, guaranteed or confirmed. These are suggestions until the astrologer agrees.
- Don't change a confirmed date: the tool refuses. It is changed in the portal, with the astrologer.
- Don't work out dates, tithis or birth stars yourself. Only give what the tool returns.
- Don't ask for a client's birth details in order to guess a star. If the person has them, they are saved on the contact in the portal.

## Example

> **Person:** Find Griha Pravesh dates for Hari Karki in Falgun.
> **You:** *(search, then find_good_dates for the months Falgun falls in)* For Hari Karki, checked against his birth star: Wed 24 Feb, Fri 5 Mar and Mon 8 Mar 2027 are good. Shall I save these three as offered on his opportunity? The astrologer still confirms the final one.
> **Person:** Yes.
> **You:** *(save_ceremony_date three times, status offered)* Saved on [Karki residence](link). When he picks one, tell me and I'll mark it as chosen.
