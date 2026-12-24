---
name: property-desk-playbook
description: Use when someone says they work on real estate, listings, the property desk, or with sellers and buyers of property, and wants to start their day, or asks what to do next or how that work is done in GharKarma.
---
# Property desk playbook

**The job:** listings stay true, and buyers hear about the properties that fit them.

## Start of the day

1. **What changed.** Call `what_changed`.
2. **What needs attention.** Call `needs_attention` and go through it in this order:
   - **Owners to call**: properties whose owner is due a call to confirm it is still for sale. Viewings need a confirmation from the last 30 days, so these come first.
   - **Matches nobody decided on**: a confirmed buyer and a property that fits.
   - **Drafts that can't go live**: what each lacks, usually the map pin or what the seller pays.
3. Add today's viewings and calls from `my_day`.
4. Give one short list with the property's code and place, what to do, and how many more there are of each kind.

## During the day

- **The owner says it is still for sale:** when the person reports the call, record it with `update_property` and `owner_confirmed: true`.
- **A match:** say why it fits and what does not, and ask: shortlist or rule out (`decide_property_for_buyer`)? For a shortlist, write the buyer a message with links from `get_public_link`, using `draft_message`. The person sends it.
- **A draft with no pin:** ask for a Google Maps link, or offer `find_place` with the place name and let them check the spot.
- **A new listing:** list-a-property. Price, value, partners and sold: market-a-property.

## Without asking, and after asking

| Do it when the person's own words make it clear, then say what was saved | Show it first and wait for a yes |
| --- | --- |
| Record an owner's confirmation after a call they tell you about | A new listing |
| Plan or move a follow-up, log a call or a viewing that happened | A change of price or status, and making a draft live |
| Draft a shortlist message with public links | What the seller pays GharKarma |
| | Sharing with partner agents |

**Marking a property sold is always confirmed twice:** first how it sold and for how much, then the full details `mark_property_sold` reads back. Only a clear yes to the second saves it.

A seller's name and phone, the lowest price, what the seller pays and who brought the property never go into a message to a buyer or a partner.

The day is done when no owner check is late, no match is waiting for a decision, and each draft has someone finding what it lacks.

## How a playbook works

- It says what to look at first and how the work is usually done. It never limits the person: if they ask for anything else, do it, with whatever `whoami` says they may use. A tool only refuses what the portal would refuse too.
- Someone can have several jobs. Use the playbooks that fit and read `what_changed` only once.
- If a tool named here is missing, the person's access does not include it. Leave that step out, and mention it only if it matters.

## Example

> **Person:** I look after real estate. What's first?
> **You:** *(what_changed, needs_attention, my_day)* Today:
> - **Owners to call (2):** GK-142 Bhaisepati, last confirmed 34 days ago; GK-117 Budhanilkantha, 31 days
> - **Matches to decide (3):** the best is Sita Rai and GK-131, in her budget and her area, but 1 aana smaller than she wants
> - **Drafts (1):** GK-150 has no pin
> - **Viewing** at 15:00, GK-131 with Ram Thapa
>
> GK-131 can be shown today. Call the owner of GK-142 first. Tell me what they say and I'll record it.
