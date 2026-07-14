# 05 — Scryfall Integration

All card data and imagery comes from **Scryfall** (free, no API key). This doc
covers the endpoints the app needs, how tokens work on Scryfall (the subtle
part), caching, and etiquette.

> Note to the builder: this was written from well-established knowledge of the
> Scryfall API (it is very stable), but the planning sandbox could not reach
> `api.scryfall.com` to live-verify. **Smoke-test each endpoint early in
> development** and skim https://scryfall.com/docs/api once — particularly the
> current rate-limit and header requirements.

## Basics

- Base URL: `https://api.scryfall.com`
- **Headers required**: a descriptive `User-Agent` (e.g.
  `Hordemode/1.0 (github.com/thorinauto-hue/hordemode)`) and
  `Accept: application/json`. Scryfall rejects/deprioritises anonymous agents.
- **Rate limit etiquette**: ≤ ~10 requests/second — insert 100ms between
  requests. All API access should go through one queued client with retry +
  exponential backoff on 429.
- Everything relevant is public; no auth.

## Endpoints the app uses

| Purpose | Endpoint | Notes |
|---|---|---|
| Resolve one card by exact name | `GET /cards/named?exact=<name>` | `?fuzzy=` variant useful for repair suggestions |
| **Batch-resolve a decklist** | `POST /cards/collection` with `{"identifiers":[{"name":"Goblin Chieftain"}, …]}` | Up to **75 identifiers per request**; returns found cards + a `not_found` array. This is the primary resolution path (100-card deck = 2 requests) |
| Search (token resolution, browsing) | `GET /cards/search?q=<query>` | See token section below |
| Fetch by ID (cache refresh) | `GET /cards/<scryfall_id>` | Deck files store Scryfall IDs after Accept, so this is the stable re-fetch path |
| Bulk data (optional) | `GET /bulk-data` → download `oracle_cards` JSON | **BUILDER'S CHOICE**: a ~150MB daily dump enabling fully-offline validation/lint. Nice upgrade; not required for v1 |

## Card objects — fields the app needs

From each card JSON, persist only what's used (doc 06 schema):

- `id` (Scryfall UUID), `oracle_id`, `name`, `mana_cost`, `cmc`, `type_line`,
  `oracle_text`, `power`, `toughness`, `colors`, `color_identity`,
  `keywords` (array — handy for combat badges: Flying, Trample, …),
  `layout`, `legalities` (ignore — horde is casual), `set`, `collector_number`.
- `image_uris` → sizes: `small` (146×204), `normal` (488×680), `large`,
  `png` (745×1040, transparent corners), `art_crop` (cover art), `border_crop`.
  - **Double-faced cards have no top-level `image_uris`** — images live in
    `card_faces[n].image_uris`. The lint should generally reject DFCs/MDFCs
    for horde decks anyway (face choice = a choice), but the image code must
    not crash on them.
- Use `normal` for board/list display, `png` or `large` for the zoom view,
  `art_crop` for deck covers.

## Tokens on Scryfall — the tricky part

Horde decks are ~60% token cards, and tokens are first-class printed cards on
Scryfall, but they behave differently in search:

- Token cards have `layout: "token"` (or `"double_faced_token"`) and live in
  token sets (`set_type: "token"`, set codes prefixed `t`, e.g. `tznr`).
- **Default search excludes them.** Add `include_extras=true` to
  `/cards/search`, or use `is:token` / `type:token` in the query.
- A token's type line looks like `Token Creature — Zombie`; its `name` is
  usually just the creature name (`Zombie`, `Goblin`, `Human Soldier`).
- Many token names have **dozens of printings with different P/T/colors**
  (there are multiple distinct "Zombie" tokens). Resolution must match the
  generator's full spec, not just the name. Recommended query shape:

  ```
  /cards/search?include_extras=true&unique=prints
      &q=is:token name:"Zombie" pow=2 tou=2 c:b
  ```

  then pick a printing (prefer newest, or highest-res art — expose the choice
  in the deck viewer as "change token art", a cheap delight feature).
- `POST /cards/collection` also accepts `{"name": …, "set": …}` identifiers —
  once a token's exact printing is chosen, store `scryfall_id` and re-fetch by
  ID thereafter.
- Fallback: if a generator-specified token can't be found (Claude invented a
  P/T combo that was never printed), the repair loop (doc 03 §[3]) asks Claude
  for the nearest real token spec.

## Image caching (hard requirement)

Scryfall asks integrators **not to hot-link images at request time**; cache
them locally.

- On deck **Accept**: download every card image (`normal` + zoom size + the
  cover `art_crop`) into a content-addressed local cache
  (`imagecache/<scryfall_id>-<size>.jpg`), rate-limited through the same
  queued client, with a progress bar and resume-on-failure.
- The **game board reads only from the cache** — never the network (doc 02,
  offline-first rule).
- "Re-download images" action in the deck manager for cache repair.
- A 100-card deck ≈ 30–60 distinct images (duplicates share files) ≈ 5–10MB —
  trivial disk cost; never evict automatically.

## Failure handling

- Network down during deck *building* → clear message before invoking Claude.
- `not_found` from `/cards/collection` → repair loop, never a crash.
- 429 → backoff and retry silently (the queue makes this rare).
- Scryfall maintenance (rare 503s) → retry with backoff, then readable error.
