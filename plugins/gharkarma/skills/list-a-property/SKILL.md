---
name: list-a-property
description: Use when someone says a person wants to sell land, a house, an apartment or another property through GharKarma, or asks to add, list or record a property for sale.
---
# List a property for sale

1. Find the seller. Call `search` with their name or phone. If they are already a contact, use them. If not, ask for their name and phone and, once confirmed, add them with `create_contact`.
2. Gather what is known about the property. Ask only for what is missing, a few things at a time:
   - Kind: land, house, apartment, commercial, shop, office, warehouse or other.
   - Where: district, municipality, ward, tole (neighbourhood) and a landmark; a Google Maps link if they have one.
   - Land size in one system (ropani, aana, paisa, daam; or bigha, kattha, dhur; or sqft), road width in feet, facing.
   - For a building: built-up area, floors, bedrooms, bathrooms.
   - Asking price, total or per aana for land, and whether it is negotiable.
   - Papers ready: lalpurja, napi trace, tax receipt, building permit.
   - How the owner found GharKarma.
3. Read the details back in one short summary and ask the person to confirm.
4. Call `list_property`. It records the seller as a Real-Estate opportunity and, for people who add properties, starts a draft listing.
5. Tell them what happens next from the tool's answer: the listing stays a draft until the seller's fee terms are recorded in the portal and the property is listed there. Give the links it returns. Offer to plan a follow-up with the seller.

Never put the seller's name, phone or fee in anything meant for a buyer or a partner.
