---
name: market-a-property
description: Use when someone wants to find buyers for one of GharKarma's properties, asks who would buy it, what it is worth or whether its price is right, wants to change its price or status, mark it sold, record what the seller pays GharKarma or that the owner confirmed it is still for sale, record a nearby land rate, or share it with partner agents or find agents near it.
---
# Market a property

Goal: a live property reaches the right buyers and partner agents, its price is grounded in nearby rates, and its owner confirmation stays fresh so viewings can be booked.

## Steps

1. **Find the property.** By code (GK-142) with `get_property`, or `search_properties` by place or title. If several match, list them with code, place and price and ask which.
2. **Who would buy it.** `buyers_for_property` lists the confirmed buyers it suits, best first, with why it fits or not and what staff already decided. Present the top few: buyer name, budget, what they want and the fit. For a wider net by kind, district or price, use `find_buyers` (and `unconfirmed: true` for buyers whose budget nobody has verified, saying they are unconfirmed). For each buyer the person wants to pursue, use the find-a-home-for-a-buyer skill to shortlist, send the link or book a viewing.
3. **What it is worth.** `property_value` gives a rough value from land rates recorded nearby plus the building: rate per aana, land and building value, total, and how far the asking price is above or below. Say how many rates it used and how old they are; with one or two rates, call it a rough guide, not a valuation. With no rate nearby there is no estimate: anyone who edits properties can record one, so ask what land around there goes for and offer to add it. `past_sales` shows what GharKarma sold nearby and for how much.
4. **Record a land rate** when the person heard or saw one: `add_land_rate` with where exactly, the rate and unit (per aana by default; ropani, kattha, bigha, dhur, sqft or sqm too), when, from whom (a broker, a sale deed, a listing) and how sure they are (low, medium, high). Confirm first. It answers with the new value.
5. **Change price or status** with `update_property`, confirming first and saying the old and new values:
   - Price: a total, or per aana for land.
   - Status: available (this also lists a draft for sale, once it has a pin), reserved, under_offer (one buyer at a time) or off_market. For sold, see step 9. If the owner withdrew, say the seller should be closed as lost with that reason in the portal, which also stops it matching buyers; off_market alone is for a pause.
   - Selling points and Vastu notes replace what is there; read the current ones with `get_property` first and offer an edited version.
6. **Pin it.** A property with no pin can't go live or be matched by place. When the person has the spot, pin it with `update_property` and a `map_link` (Google Maps share links, short or long, and Apple Maps links work) or `latitude` and `longitude`. With only a place name, `find_place` gives a map link to check; the person confirms the exact spot before you save it.
7. **Owner confirmation.** After the owner says on a call that it is still for sale, record it with `update_property` and `owner_confirmed: true`. Viewings need a confirmation in the last 30 days; `needs_attention` lists properties whose owner is due a call.
8. **Agents and partners.** `find_agents_nearby` lists property agents nearest the property's pin (or a map link, or a latitude and longitude), with what they deal in and their phone. An agent is someone to call; only a partner has a portal. `share_property_with_partners` lets named partners see it in their portal, or stops sharing with some; partners not named keep what they had, and an agent who is not a partner is refused. Who brought the property stays hidden unless the person asks to show it (`show_source`). Confirm the list of names before sharing.
9. **Sold.** Use `mark_property_sold`. First find out how it sold, because it decides whether GharKarma earns a fee:
   - `our_buyer`: to a buyer of ours. Needs the price and the buyer's opportunity.
   - `agency_brought_buyer`: our listing, another agency's buyer. Needs the price; add the agency and what it passes to us, if anything.
   - `by_owner` or `by_other_agent`: sold without us. No fee, and the seller is closed as lost.
   The first call saves nothing and answers with the details: read them back in full, and call again with `confirm: true` only after a clear yes. Then share the links. A wrong sale is undone in the portal.
10. **What the seller pays us.** Record it with `update_property` (`seller_fee_percent`, `seller_fee_amount` or `seller_pays_no_fee`), read back and confirmed the same way. It cannot be looked up from here.

## Pricing talk

- Prices the staff way: "45 lakh per aana", "2.7 crore total". 1 lakh = 1,00,000; 1 crore = 1,00,00,000.
- Compare like with like: per-aana land rates against per-aana asking prices. A house's value includes the building.
- Never suggest a price to the owner on GharKarma's behalf in writing; give the person the numbers and let them decide.

## Confidential

The lowest acceptable price, the seller's fee terms, the owners and who brought the property are confidential and not shown by these tools. Never guess them or put them in anything for a buyer or partner.

## Example

> **Person:** Is GK-131 priced right?
> **You:** *(property_value)* GK-131 (5 aana, Bhaisepati) is asking 1.6 crore, 32 lakh per aana. The 4 land rates recorded nearby put land at about 28 lakh per aana, so roughly 1.4 crore: the asking price is about 14% above. The rates are 2 to 5 months old, from brokers. If you've heard a newer rate around there, tell me and I'll add it.
