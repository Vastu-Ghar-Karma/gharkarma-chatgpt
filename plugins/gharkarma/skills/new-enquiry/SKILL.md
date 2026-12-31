---
name: new-enquiry
description: Use when someone has a new enquiry, lead or prospective client to add to GharKarma, such as "a new client called about designing a house", "add this lead", "someone wants to buy land", or pastes a WhatsApp message or call notes from a new person.
---
# Add a new enquiry

Goal: the client is a contact once (no duplicates), the enquiry is an opportunity with the right kind of work, and it has a first follow-up so somebody is chasing it.

## Steps

1. **Pick the right path first.**
   - Someone wants to **sell** a property: use the list-a-property skill instead.
   - Someone wants to **buy** a property: follow the steps here with the Real-Estate kind of work, then the find-a-home-for-a-buyer skill to save their wish list. Saving the wish list is what makes them a buyer on the property desk.
   - Design, construction, or not clear yet: follow the steps here.
2. **Find the person.** Call `search` with their phone first (most reliable), then their name. Nepali names repeat a lot, so a name match alone is not the same person: check the phone. If they exist, use them. If a tool offers to restore a deleted contact, ask the person before setting `restore_deleted`.
3. **Check for an open opportunity.** If the contact already has an open opportunity for the same work (`get_contact` lists them), say so and offer to log this as an interaction on it instead of adding a second one.
4. **Gather what is known**, asking only for what is missing and never more than three questions at a time:
   - Name and mobile (required for a new contact). Email and address if given.
   - Kind of work: Design, Construction or Real-Estate, by the names the portal lists. Real-Estate cannot share an opportunity with another kind; if they want land and a house designed, that is two opportunities.
   - A short title in the team's style: what and where, such as "Villa in Budhanilkantha", "Restaurant interior, Jhamsikhel", "Buy 5 aana plot, Lalitpur".
   - Source: how they found GharKarma (WhatsApp, Facebook, Referral, Existing client and others the list gives). If referred, who referred them.
   - Site address or area, and a short description of the project in the client's words.
   - Qualification, if they know: budget, when they want to start, whether they own the land already (owns, buying, no land yet), and who decides (often a parent or spouse). Don't interrogate. For design or construction work, put what is known in the site visit form with `fill_site_visit_form` once the opportunity is added, with floors and areas too; for the rest, in the notes.
5. **Read it back** as one short list (contact, title, kind of work, source, notes) and ask "Shall I add this?".
6. After yes: `create_contact` if new, then `create_opportunity`, each with an `idempotency_key` so a retry never adds twice. It starts in the first stage, owned by the person.
7. **Plan the first follow-up** with `add_follow_up`: what and when. If they did not say when, suggest the next working day at 10:00 for a first call, and ask. Saturday is the weekly day off in Nepal; avoid it unless they ask.
8. **Rank**, only if the person gives one or clearly signals it ("very hot", "just browsing"): offer A, B or C and set it with `update_opportunity`.
9. Report what was saved with the links the tools return, in two or three lines.

## Good notes

- Keep the client's own words, including Romanized Nepali ("ghar ko design garnu cha, 4 tala"), and add an English gist after if it helps.
- Amounts as said ("budget around 1.5 crore") plus the plain number in the field when a field takes it.
- Never record things the person did not say. "Budget unknown" is better than a guess.

## Don't

- Don't add the same person twice. Search by phone first.
- Don't message the client. These tools only record.
- Don't set an expected fee unless the person gave one; only people who see deal values can set it.

## Example

> **Person:** New lead: Anil Shrestha, 9841234567, wants a 3-storey house designed in Imadol, found us on Facebook. He owns the land. Call him tomorrow.
> **You:** *(searches 9841234567: no match)* I'll add:
> - Contact: Anil Shrestha, +977 9841234567
> - Opportunity: "House design, Imadol", Design, source Facebook
> - Site visit form: new house, 3 floors, owns the land
> - Follow-up: call Anil, tomorrow (Sun 20 Dec) 10:00
> Shall I add this?
> **Person:** yes
> **You:** Added Anil Shrestha and "House design, Imadol" in New, with a call planned for Sun 20 Dec 10:00. [links]
