# Agimo: Belgium Real Estate

Search houses and apartments for sale or rent in all of Belgium from a conversation with Claude. Every day, [Agimo](https://agimo.be) reads the homes on the websites of Belgian real estate agencies and puts them in one search.

## Use it

Add the plugin, then connect **agimo** under **Connectors** on the plugin's page. No account is needed. Then ask in plain words:

- "Find a house for sale in Gent under €400,000 with three bedrooms."
- "Which apartments are for rent in Ixelles under €1,200?"
- "Show me houses to renovate near Leuven."
- "Tell me more about the second one."

Claude can filter on town, price, bedrooms, living area, energy label (EPC / PEB), facades, garden, terrace, garage and more. Each home comes with a link to its page on agimo.be and to the agency's own page.

## Nederlands

Zoek vastgoed in heel België: huizen, appartementen en bouwgronden te koop of te huur, van de websites van de immokantoren zelf. Vraag bijvoorbeeld: "Zoek een huis te koop in Antwerpen met tuin onder 450.000 euro."

## Français

Cherchez un bien immobilier partout en Belgique : maisons, appartements et terrains à vendre ou à louer, depuis les sites des agences. Demandez par exemple : « Trouve une maison à vendre à Namur avec jardin. »

## What is in the plugin

- One skill, `belgium-real-estate`, that tells Claude how to search and how to show the homes.
- One connector to Agimo's server, `https://api.agimo.be/api/mcp`, with two read-only tools: `search_listings` and `get_listing`.

The plugin runs no code on your computer.

## Data

Claude sends Agimo only the search: a place, a price, a number of bedrooms and similar filters, or the number of one home. Agimo does not get your name, your account or your conversation, and does not store the search. The server log keeps the time and the IP address of each request, to keep the service safe. See the [privacy policy](https://agimo.be/privacy).

Questions: contact@agimo.be
