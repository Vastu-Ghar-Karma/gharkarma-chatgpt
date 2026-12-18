---
name: find-a-home-for-a-buyer
description: Use when someone asks which properties fit a buyer, wants to add a buyer or save what a buyer is looking for, shortlist or rule out a property for a buyer, send a buyer a property's link, or book a site viewing.
---
# Find a home for a buyer

Goal: the buyer's wish list is saved so matching works, the person sees the best few properties with honest reasons, and every step with a property (shortlisted, sent, viewed, not suitable) is on record.

## Steps

1. **Find the buyer.** `search` by name or phone, or `find_buyers`. If more than one matches, ask which. A new buyer: add them with the new-enquiry skill (Real-Estate kind of work), then come back here.
2. **Save the wish list** when the person describes what the buyer wants. Ask only for what is missing, most important first:
   - Kind: land, house, apartment, flat, commercial and so on.
   - Places, by name: districts (Lalitpur), municipalities (Budhanilkantha) or toles (Bhaisepati). Saving places replaces the ones there.
   - Budget, minimum and maximum, in NPR ("1 to 1.5 crore" → 10000000 to 15000000).
   - Land size in aana (1 ropani = 16 aana), bedrooms, minimum road width, facing.
   - Must-haves and nice-to-haves, purpose (family home, rental, resort) and timeline, in their words.
   - Whether the buyer **agreed to be contacted** about properties and taken to see them. A viewing can't be booked without it.
   Read it back and confirm, then `save_buyer_wish_list`. Only the parts given change. Saving a wish list on a new Real-Estate opportunity makes it a buyer.
3. **Confirmed or not.** A buyer stays "not confirmed" until staff verify the budget in the portal. You can still preview matches for them, but say so: listers don't see unconfirmed buyers under their properties and they get no new-match alerts. Verifying the budget is never done from here.
4. **Find matches.** Call `properties_for_buyer` for GharKarma's own properties, best first, with why each fits or not and what was already decided. If fewer than three fit well, also call `agency_listings_for_buyer` for other agencies' listings.
5. **Present the top few** (three to five) as a short list: code, title, place, price the staff way, land size, and one line on why it fits and where it falls short. Skip ones already marked not suitable unless asked. Keep other agencies' listings in a separate list labelled as such: they are not our stock, we don't hold the owner, and we can't book viewings on them through GharKarma.
6. **Go deeper on request**: `get_property` for full details (road, facing, Vastu notes, selling points), `property_value` if they ask whether the price is fair, `past_sales` for what similar places sold for.
7. **Record each decision** with `decide_property_for_buyer`, asking first:
   - **shortlisted**: worth showing.
   - **sent**: shown or sent to the buyer.
   - **viewed**: the buyer visited.
   - **not_suitable**: with the reason in their words ("too far from the ring road"). The team reads these later, so a reason matters.
8. **Send a link**: `get_public_link` gives the property's public page, which opens without signing in while it is available, reserved or under offer. Hiding the price or the pin, or making a new link, is done in the portal. Offer to mark it "sent" after.
9. **Book a viewing** with `book_viewing` (date and time). It needs the buyer's consent to be contacted and the owner's confirmation in the last 30 days that the property is still for sale. If either is missing, say which and how to fix it (ask the buyer; call the owner, then record it with `update_property` and `owner_confirmed`).

## When nothing fits

Say so plainly and say why (budget below every match, place too narrow, size too big). Suggest one change that would open options ("widening to Godawari adds 4 properties"), and offer to look at other agencies' listings or at what is coming in.

## Confidential

Never show a buyer the seller's name, phone, lowest price or fee terms, or who brought the property. The tools leave them out; keep it that way in what you write. A buyer's own budget is not something to share with sellers either.

## Example

> **Person:** What do we have for Bina Gurung?
> **You:** *(search → properties_for_buyer)* Bina wants land in Lalitpur, 4 to 6 aana, up to 1.8 crore, east or north facing. 3 fit:
> 1. GK-131, 5 aana in Bhaisepati: 1.6 crore, 14 ft road, east facing. Fits everything.
> 2. GK-118, 4 aana in Imadol: 1.3 crore, north facing. Road is only 10 ft (she wanted 12+).
> 3. GK-140, 6 aana in Godawari: 1.75 crore. Fits, but at the top of her budget and farther out.
> GK-122 was ruled out earlier (too steep). Want me to shortlist 1 and 2 and get their links?
