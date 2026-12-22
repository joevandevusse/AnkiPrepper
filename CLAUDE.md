# AnkiPrepper

Java CLI tool that preprocesses Noji CSV exports for import into Anki. Adds unique sequential ID prefixes to prevent Anki import collisions.

## Card Formatting Philosophy

### Front side disambiguation rule

Year-front cards always need a category label — a bare year gives no signal about what to recall. Name-front and rank-front cards only need a label when genuinely ambiguous across decks.

- **Year as front** → always prefix: `Heisman: 2024`, `Emmy Best Drama: 2019`, `Oscar Best Actor: 2021`
- **Name as front** → add `[Tag]` bracket only if the name appears in multiple deck contexts: `Russia [Area]` vs `Russia [Population]`, `California [Nickname]`
- **Rank as front** (`#1`, `#2`, …) → no label needed; back content makes the category obvious
- **Nickname/fact as front** → no label needed; the content is self-identifying

### Back side rule

Back sides are always clean — no category prefix. The front carries the label; the back is the answer only.

### Ranked list format

For ranked lists (cities, countries by population/area): `Entry → #RANK · VALUE` and `#RANK → Entry · VALUE`. Drops value-as-front direction to avoid collisions when multiple entries share the same value.

### Deck-name header format (preferred for new decks)

A cleaner alternative to inline prefixes and `[Tag]` brackets: put the deck name as a persistent header on line 1 of the front, with the specific content (year or title) on line 2. The back is always the clean answer. This gives full context on every card without cluttering the answer-identifying content.

```
Front: Oscar Best Pictures    Back: No Country for Old Men
       2007

Front: Oscar Best Pictures    Back: 2007
       No Country for Old Men
```

Decks converted to this format:
- `oscar_best_pictures.csv`

### Image decks

Two image formats depending on whether the image is the question or the answer reference:

#### Front image (4-column): `ID,Front,Image,Back`

The image IS the question — the learner sees it and must name something. Front holds the deck-name header text; Image holds the `<img>` tag; Back is the clean answer. Image files live in `images/<deck_name>/` (lowercase snake_case filenames).

Decks using this format:
- `canadian_provinces_and_territories.csv`
- `us_presidents_portraits.csv`
- `us_state_flags.csv`
- `us_state_locations.csv` — blank US map with one state highlighted; answer is the state name
- `world_flags.csv`

#### Back image (5-column): `ID,Front,,Back,BackImage`

The text IS the question — the learner reads the front, recalls the answer, then flips to see both the text answer and the image for confirmation. The third column is empty. Image files reuse the same `images/<deck_name>/` folder.

Decks using this format:
- `country_borders.csv` — labeled country map on back (labels needed; country shapes are hard to identify)
- `us_state_borders.csv` — location map on back (no labels needed; US state shapes are recognizable)

#### Sourcing images from Wikipedia/Wikimedia Commons

For state flags, country flags, portraits, etc., images can be downloaded via API rather than manually:

1. **Wikipedia pageimages API** (works for most): `https://en.wikipedia.org/w/api.php?action=query&prop=pageimages&titles=Flag+of+Alabama&pithumbsize=400&format=json&pilicense=any` — returns a thumbnail URL. Rate limit: need ~2–5s between requests to avoid 429s.

2. **Wikimedia Commons imageinfo API** (better for disambiguation cases): `https://commons.wikimedia.org/w/api.php?action=query&titles=File:Flag_of_Alabama.svg&prop=imageinfo&iiprop=url&iiurlwidth=400&format=json` — same rate limits.

3. **Wikipedia REST API** (separate rate limit, good fallback): `https://en.wikipedia.org/api/rest_v1/page/summary/Flag_of_Virginia` — returns `originalimage.source` as a usable direct download URL via `thumb.wikimedia.org`.

**Disambiguation gotchas** — some article titles need qualifiers:
- Georgia → `Flag of Georgia (U.S. state)`
- New Hampshire → `Flag of New Hampshire` (bare title works via Commons)
- New York → `Flag of New York (state)`
- Washington (state) → `Flag of Washington (state)`
- Washington DC → `Flag of Washington, D.C.`

**Direct thumbnail URLs**: `https://upload.wikimedia.org/wikipedia/commons/thumb/[a]/[ab]/[Filename.svg]/320px-[Filename.svg].png` where `[a]`/`[ab]` are the first 1–2 chars of `md5(filename)`. Only specific widths are allowed (not arbitrary); if you get a 400, use `thumb.wikimedia.org` via the REST API instead.

### Examples by deck

| Deck | Front pattern | Back pattern |
|------|--------------|--------------|
| Oscar Best Pictures | `Oscar Best Pictures\n2007` / `Oscar Best Pictures\nNo Country for Old Men` | clean title or year |
| Oscar Best Actor | `Oscar Best Actor: 2021` | `Anthony Hopkins · The Father` |
| Emmy Best Drama | `Emmy Best Drama: 2019` | `Game of Thrones` |
| Heisman Winners | `Heisman: 2024` | `Travis Hunter (CB/WR)\nColorado (2/2)` |
| Billboard Year End | `Billboard Year End: 2020` | `Blinding Lights · The Weeknd` |
| VP of | `VP of: George Washington\n1789-1797` | `John Adams` |
| Most Populous Countries | `India [Population]` | `#1 · 1.45 billion` |
| Largest Countries by Area | `Russia [Area]` | `#1 · 6.6m sq mi` |
| US State Nicknames | `California [Nickname]` | `The Golden State` |
| People Magazine Sexiest Man | `Sexiest Man Alive: 2020` | `Michael B. Jordan` |
| EU/NATO Nations | `EU: 1993` / `EU Member: Germany` | clean year or country |
| SNL Five Timers | `SNL Hosting: 5 Times\n2008–2021` | clean name |
| Canadian Provinces and Territories | `Canadian Provinces & Territories` + `<img src="alberta.png">` (Image column) | `Alberta` |
| US State Flags | `US State Flags` + `<img src="alabama.png">` (Image column) | `Alabama` |
| US Presidents Portraits | `US Presidents Portraits` + `<img src="george_washington.jpg">` (Image column) | `George Washington\n1st · 1789-1797` |
| US State Postal Codes | `US State Postal Codes\nAlabama` / `US State Postal Codes\nAL` | `AL` / `Alabama` |
| US State Locations | `US State Locations` + `<img src="alabama_location.png">` (Image column, front) | `Alabama` |
| US State Borders | `US State Borders<br>Alabama (4)` + back image `alabama_location.png` | `Florida, Georgia, Mississippi, Tennessee` |
