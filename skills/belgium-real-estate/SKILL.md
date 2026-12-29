---
name: belgium-real-estate
description: Search homes for sale or rent in Belgium with Agimo. Use when the user looks for a house, apartment, room, building plot, garage or commercial property in Belgium, asks about homes or prices in a Belgian town, or shares an agimo.be link. Also for Dutch (huis of appartement te koop of te huur, vastgoed, immo) and French (maison ou appartement à vendre ou à louer, immobilier).
---

Use the Agimo connector. It has two tools: `search_listings` finds homes, and `get_listing` gives one home in full.

1. Set `listing_type` to `buy` or `rent`. Ask only if the request does not say it.
2. Set `place` to one Belgian town or part of a town, such as "Gent", "Hoboken" or "Ixelles". For several towns, search once per town.
3. Set `limit` to 10. For a purchase, set `viager` to `exclude`, unless the user asks for viager (lijfrente): its price is only a down payment.
4. Set only the other filters that the user gave: price, bedrooms, area, energy label, features. For homes to renovate, set `energy_best` to `E` and `energy_label` to `G`. A home whose ad does not state its energy label is left out when you filter on it, so say that.
5. Say how many homes match, then show the best five to ten: price, bedrooms, area, energy label, street and town, and the `url` of each home. When `count_capped` is true, say "more than" that number.
6. When the user picks a home, or asks about its state, call `get_listing` with its `id`. Use its description and photos, and give `agency_url` so that the user can contact the agency.
7. When few homes match, say which filter removes the most and offer to relax it.

Answer in the user's language. Give only facts that the tools return, and say when the ad does not state something. Agimo only reads: it cannot contact an agency, book a visit or save a search.

If the Agimo tools are missing, tell the user to open the Agimo plugin's page and connect "agimo" under Connectors. No account is needed.
