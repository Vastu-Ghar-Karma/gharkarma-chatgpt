---
name: list-a-property
description: Use when someone says a person wants to sell land, a house, an apartment or another property through GharKarma, or asks to add, list, take or record a property for sale, or pastes an owner's message or site-visit notes about a property.
---
# List a property for sale

Goal: the owner is a contact once, the property is recorded as a seller with everything known about it, and the draft has what it needs to go live (a pin on the map), so the lister isn't chasing basics later.

## Steps

1. **Check it isn't already listed.** Call `search_properties` with the place or title words and `status: any`, and `search` with the owner's phone. The same plot often comes in twice, from the owner and from a partner. If it looks like a match, show it and ask before adding another.
2. **Find the seller.** Call `search` with their phone first, then their name. If they are a contact, use them. If not, ask for their name and phone along with the property's details and add them in the same step: `list_property` with `new_owner: true` and `owner_phone`. No separate step or second question; without a phone it still works. The seller is the one owner we deal with, even if the land has several owners on the lalpurja; other owners are added in the portal.
3. **Gather what is known.** Ask only for what is missing, three things at a time at most, most important first:
   - **Kind**: land, house, apartment, flat, commercial, shop, office, warehouse or other.
   - **Where**: district, municipality, ward, tole (neighbourhood) and a landmark. **Get the exact spot**: without a pin on the map the property cannot go live and is not matched to buyers by place. Any of these works, passed as `map_link` or as `latitude` and `longitude`:
     - The link from Google Maps' Share button, short (maps.app.goo.gl) or long. On site: open Google Maps, tap the blue dot, Share, paste.
     - Coordinates: in Google Maps, press and hold the plot; they show at the top, such as 27.6712, 85.3241.
     - An Apple Maps link or a location pin the person shared.
     If the person has none of these, call `find_place` with the tole or landmark (and `in` for the municipality or district) and give them its link to open. A tole's pin is only its middle: ask them to press and hold the exact plot there and send the link back. Use the area's own pin only if they say it is close enough for now, and note that the exact spot is still to come. Never write coordinates yourself. If a place name isn't found, offer the names in `did_you_mean`; names are easily misheard. Without any pin, record the property anyway.
   - **Land size** in one system only: ropani-aana-paisa-daam in the hills (1 ropani = 16 aana, 1 aana = 4 paisa, 1 paisa = 4 daam), bigha-kattha-dhur in the Terai (1 bigha = 20 kattha, 1 kattha = 20 dhur), or square feet. "5-4-2-0" means 5 ropani 4 aana 2 paisa 0 daam.
   - **Road**: width in feet ("12 ft road", "20 feet black-topped") and **facing** (east, west, north, south or the four corners). Facing matters to Vastu-minded buyers, so ask if missing.
   - **Building**, if any: built-up area in sq ft, floors (2.5 is fine), bedrooms, bathrooms.
   - **Price**: a total, or per aana for land ("35 lakh per aana"), and whether it is negotiable. Convert lakh and crore to plain rupees for the tool and say them back the staff way.
   - **Papers ready**: lalpurja (ownership certificate), napi trace (survey map), tax receipt (malpot), building permit (naksa pass). Only record what the owner says they have.
   - **How the owner found GharKarma** (the source list).
   - Anything else the owner said, in their words: reason for selling, how soon, access, water, slope.
4. **Read back** one short summary and ask "Shall I record this?".
5. Call `list_property` with an `idempotency_key`. It records the seller as a Real-Estate opportunity and, for people who add properties, starts a draft listing.
6. **Say what happens next**, from the tool's answer and links:
   - What is still **missing**: the tool answers with it every time. Say it in one line without being asked.
   - The property stays a **draft** until it is listed. Once it has a map pin, offer to list it now: `update_property` with `status: available`, after the person confirms. Then it shows to buyers and on the public link.
   - Ask what the seller agreed to pay GharKarma: a percent of the price, a fixed amount, or nothing. Record it with `update_property` (`seller_fee_percent`, `seller_fee_amount` or `seller_pays_no_fee`), in the same call as `status: available` if they are listing it now. The first call saves nothing and answers with the details: read them back, and call again with `confirm: true` only after a yes. If it says the person's access does not allow it, someone who may see confidential details records it. Never write the fee in notes.
   - Photos, videos and legal papers are uploaded in the portal.
7. **Offer a follow-up** with the seller (`add_follow_up`), such as a site visit to take photos and check the boundaries.

## Confidential

The seller's name and phone, the lowest price they would accept, the fee terms and who brought the property are confidential. Never put them in a title, selling points, or anything meant for a buyer or a partner. Titles describe the property, not the owner: "8 aana plot in Suryabinayak", not "Ram's land".

## Don't

- Don't make up a land size from a price, or a price from a size.
- Don't change an existing listing's price or status here; use the market-a-property skill.

## Example

> **Person:** Ram Bahadur Thapa (9851012345) wants to sell 6 aana in Bhaisepati, 14 ft road, east facing, 45 lakh per aana negotiable. Has lalpurja and napi trace.
> **You:** *(search_properties "Bhaisepati": no match; search 9851012345: Ram Bahadur Thapa found)* I'll record:
> - Seller: Ram Bahadur Thapa (already a contact)
> - Land, Bhaisepati, Lalitpur: 6 aana, 14 ft road, east facing
> - 45 lakh per aana (about 2.7 crore total), negotiable
> - Papers: lalpurja, napi trace
> Do you have the plot's location? A Google Maps share link or the coordinates both work. It needs a pin before it can go live. Shall I record it now and add the pin later?
