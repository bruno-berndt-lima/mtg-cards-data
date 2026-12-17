# mtg-cards-data

Card data for a private Magic: The Gathering collection app, published automatically by a
scheduled GitHub Action. It holds **only public card data derived from
[Scryfall](https://scryfall.com/docs/api)** (card names, printings, legalities), nothing
about anyone's collection.

- `manifest.json`: the newest card database (download URL, size, SHA-256, Scryfall date,
  schema version, sets). The app reads this file.
- Releases (`cards-YYYYMMDD-HHMM`): the card database itself (`cards.db`, SQLite). Only the
  newest few are kept.

Card data © Wizards of the Coast; data provided by Scryfall. Not affiliated with either.
