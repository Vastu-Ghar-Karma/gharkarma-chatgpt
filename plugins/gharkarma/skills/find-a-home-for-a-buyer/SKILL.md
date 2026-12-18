---
name: find-a-home-for-a-buyer
description: Use when someone asks which properties fit a buyer, wants to save what a buyer is looking for, shortlist or rule out a property for a buyer, send a buyer a property's link, or book a site viewing.
---
# Find a home for a buyer

1. Find the buyer's Real-Estate opportunity with `search`. If more than one matches, ask which.
2. If the person describes what the buyer wants (kind, places, budget, size, facing), offer to save it with `save_buyer_wish_list`, and confirm before saving. Only the parts given change.
3. Call `properties_for_buyer` for GharKarma's own properties that fit, best first, with why each fits or not and what was already decided. If few fit, also call `agency_listings_for_buyer` for other agencies' listings, and say clearly which are ours and which are not.
4. Present the top few as a short list: code, title, place, price, land size, and why it fits. Use `get_property` for more detail on one, and `property_value` if they ask whether the price is fair.
5. When the person decides:
   - Shortlist, sent, viewed or not suitable: `decide_property_for_buyer`.
   - A link to send the buyer: `get_public_link`. It opens without signing in while the property is available, reserved or under offer.
   - A site viewing: `book_viewing`, with a date and time. The buyer must have agreed to be contacted, and the owner must have recently confirmed the property is still for sale; if not, say what is missing.
   Ask before each change and report what was saved.

Never show a buyer the seller's name, phone or fee terms. The tools leave them out; keep it that way in what you write.
