# Sources

Links to reference pages used to build or update decks.

## Image Licensing Guidance

Where it's actually legal to source images for these decks (checked Dec 2026, since more image decks are planned).

**A Britannica subscription does not grant rights to download/reuse their images here.** Checked their terms directly:
- Content may be displayed/reproduced/downloaded only for "personal, non-commercial use" — and many images are copyrighted by third parties, not Britannica itself (Britannica just licenses them for display; it doesn't own redistribution rights to pass on).
- Their image product (ImageQuest) requires a specific attribution line on every use ("Used with permission from Britannica...").
- This permission covers personal viewing, not embedding images into a deck format that could later be shared/exported/distributed (even a personal Anki deck posted to AnkiWeb or GitHub would cross that line).

**Legally clean sources to use instead:**
- **Wikimedia Commons** — primary source so far. Everything is public domain or CC-licensed specifically for reuse.
- **Museum open-access collections** — best fit for art/painting decks: [The Met](https://www.metmuseum.org/art/collection) Open Access (CC0, no attribution needed), Rijksmuseum, National Gallery of Art, Getty Open Content.
- **CIA World Factbook** — good for country maps/flags: a US government work, so public domain by law, and consistently styled across every country.
- **Library of Congress / NYPL Digital Collections** — public-domain historical photos/art.
- **Openverse** (openverse.org) — search engine indexing only CC-licensed/public-domain images across many sources at once.

Keep logging per-deck sourcing below so license status is always traceable.

## World Locations
- Locator-map images sourced from Wikimedia Commons (Dec 2026), matching the entity list in `noji_decks_imported/ultimate_geography_v_4_1.txt` (311 unique "? Location" entries). Status: 217/311 done, 94 remaining (constituent countries, overseas territories, disputed states, seas/oceans/continents/regions that don't follow a single naming convention).
- No single filename pattern works across all entities. Patterns seen so far: `File:[Country] (orthographic projection).svg` (most UN member states), `File:[Country] on the globe ([Region] centered).svg` (many Pacific/Caribbean island states), `File:EU-[Country].svg` (some EU members), `File:[Country] Europe Location.svg` (micro-states), `File:[XXX] orthographic.svg` (ISO-code style, e.g. Nauru/Saint Vincent). For non-standard entities, check the Wikipedia article's own image list (`prop=images` on the plain article title) to find the right file — don't assume the orthographic-projection title exists.
- Rate limiting: Wikimedia's anonymous API limits are tighter than they look — space requests at least 7-10s apart, and expect 429s even at that pace. Rate limits are IP-based, not account/session-based.

## World Flags
- [Flag of [Country] — Wikipedia](https://en.wikipedia.org/wiki/Flag_of_Afghanistan) — flag images sourced via Wikipedia/Wikimedia Commons pageimages API (Dec 2026); 222 entries from ultimate_geography v4.1
- **Civil vs. state flag gotcha** (found Dec 2026): some countries have two legally distinct official flags — a plain civil flag and a state/government flag bearing a coat of arms. Wikipedia's `pageimages` API returns whichever one is each country's canonical "Flag of X" file, which varies by country and doesn't always match the more commonly pictured version. Confirmed affected and fixed to the coat-of-arms state variant: **Peru** (`File:State_flag_of_Peru_(variant).svg`), **Costa Rica** (`File:Flag_of_Costa_Rica_(state).svg`), **Venezuela** (`File:Flag_of_Venezuela_(state).svg`). Already correct as downloaded (no action needed): El Salvador, Guatemala, Nicaragua, Spain, Bolivia, Ecuador, Haiti, Serbia, Liechtenstein, San Marino. Syria's flag legitimately changed in 2024 (post-Assad) — the current download is correct, not a bug. Haven't done a full sweep of all 222 — worth spot-checking the rest if more look off.

## US State Flags
- [Flag of [State] — Wikipedia](https://en.wikipedia.org/wiki/Flag_of_Alabama) — flag images sourced via Wikipedia/Wikimedia Commons pageimages API (Dec 2026)

## US City Populations
- [List of United States cities by population](https://en.wikipedia.org/wiki/List_of_United_States_cities_by_population) — 2025 population estimates (updated Dec 2026)

## Heisman Winners
- [List of Heisman Trophy winners](https://en.wikipedia.org/wiki/List_of_Heisman_Trophy_winners)

## Grammy Awards
- [Grammy Award for Best Alternative Music Album](https://en.wikipedia.org/wiki/Grammy_Award_for_Best_Alternative_Music_Album)

## US Presidents
- [List of presidents of the United States](https://en.wikipedia.org/wiki/List_of_presidents_of_the_United_States)
- [us_presidents_noji.txt](us_presidents_noji.txt) — copied from Noji public deck (party, years, rank data)
- [List of presidents of the United States by home state](https://en.wikipedia.org/wiki/List_of_presidents_of_the_United_States_by_home_state) — state affiliations and birthplaces

## Emmy Awards
- [Primetime Emmy Award for Outstanding Drama Series](https://en.wikipedia.org/wiki/Primetime_Emmy_Award_for_Outstanding_Drama_Series)
- [Primetime Emmy Award for Outstanding Comedy Series](https://en.wikipedia.org/wiki/Primetime_Emmy_Award_for_Outstanding_Comedy_Series)
