# 06 — Data Schemas & Starter Deck

All persistence is **local files** (a directory of JSON + an image cache).
Exact storage location/engine is **BUILDER'S CHOICE** (plain JSON files in an
app-data folder is entirely sufficient); the *shapes* below are the contract
between the deck generator, the validator, and the game engine, so keep them.

## 1. Horde deck file (`*.horde.json`)

Written on Accept (doc 03 §[5]); also the schema Claude's proposal must match
(minus the `resolved` blocks, which the app adds during validation).

```jsonc
{
  "schema_version": 1,
  "id": "uuid",
  "name": "Endless Ranks of the Dead",
  "theme": "mono-black zombie swarm",
  "colors": ["B"],                       // deck color identity, WUBRG letters
  "flavor": "A tide of shambling corpses that grows faster than you can cut it down.",
  "difficulty": 3,                       // 1–5 stars, generator's estimate
  "cover_card": "scryfall-uuid",         // whose art_crop is the Home-screen cover
  "created_at": "2026-07-14T12:00:00Z",
  "generator": {                         // provenance; null for hand-made decks
    "prompt": "classic zombie horde, the original",
    "session_id": "claude-session-uuid",
    "model": "whatever the CLI reports"
  },
  "design_notes": "Escalates via Bad Moon effects; the Death Baron shape makes chump-blocking painful…",

  "tokens": [                            // ~60 slots across 2–4 entries
    {
      "count": 45,
      "spec": { "name": "Zombie", "power": "2", "toughness": "2",
                "colors": ["B"], "type_line": "Token Creature — Zombie" },
      "resolved": {                      // added by the app after Scryfall resolution
        "scryfall_id": "uuid", "set": "tznr", "collector_number": "8",
        "keywords": [], "image_cached": true
      }
    },
    { "count": 15, "spec": { "name": "Zombie Giant", "power": "5", "toughness": "5",
        "colors": ["B"], "type_line": "Token Creature — Zombie Giant" },
      "resolved": { /* … */ } }
  ],

  "spells": [                            // ~40 slots, duplicates via count
    {
      "count": 4,
      "name": "Cemetery Reaper",         // exact Oracle name
      "category": "anthem",              // token|anthem|removal|bomb|utility
      "auto_rule": "Lord: other Zombies the Horde controls get +1/+1.",
      "conditional_class": null,         // or "C1".."C6" from doc 04 §C
      "resolved": {
        "scryfall_id": "uuid", "mana_cost": "{1}{B}{B}", "cmc": 3,
        "type_line": "Creature — Zombie", "power": "2", "toughness": "2",
        "oracle_text": "…", "keywords": [],
        "static_buff": { "scope": "other_zombies", "power": 1, "toughness": 1 },
        "permanent": true,               // stays on battlefield vs resolve-and-bin
        "image_cached": true
      }
    }
  ],

  "lint": {                              // last validation result, for the deck viewer
    "status": "clean",                   // clean | warnings | errors
    "items": []                          // [{card, rule, severity, note}]
  }
}
```

Notes:
- `static_buff` is the doc 01 §6 simple anthem model. `scope` values the engine
  understands: `all_horde_creatures`, `other_<subtype>`, `<subtype>` — keep it
  to a tiny enum; anything unmappable gets `static_buff: null` and its effect
  lives in `auto_rule` text for humans to apply.
- `permanent: false` cards (sorceries/instants) resolve during the reveal step
  and go to the graveyard; the engine shows `auto_rule` and offers matching
  quick-apply buttons where trivial (e.g. "-2 team life").

## 2. Settings file (`settings.json`)

```jsonc
{
  "schema_version": 1,
  "claude_cli_path": "claude",           // resolved/validated at first run
  "image_cache_dir": "<appdata>/imagecache",
  "last_game_setup": {                   // per-deck; keyed by deck id
    "<deck-id>": { "survivors": 2, "team_life": 40, "preset": "normal",
                   "library_size": 100, "setup_turns": 3,
                   "token_multiplier": 1, "graveyard_recursion": false,
                   "exile_milled_tokens": false }
  },
  "ui": { "theme": "dark", "animations": true, "sound": true }
}
```

## 3. Save-game file (auto-saved after every action)

```jsonc
{
  "schema_version": 1,
  "deck_id": "uuid",
  "setup": { /* copy of the game-setup knobs used */ },
  "turn": 6, "phase": "horde_combat",
  "team_life": 31,
  "library": ["card-instance-id", "…"],  // ordered, top first (pre-shuffled at game start)
  "graveyard": ["…"], "exile": ["…"],
  "battlefield": [
    { "instance_id": "…", "card_ref": "scryfall-uuid or token-index",
      "tapped": false, "damage_marked": 0, "pt_delta": [0, 0],
      "entered_turn": 6 }
  ],
  "log": [                               // append-only; drives undo (event-sourced)
    { "seq": 118, "t": "2026-07-14T21:04:11Z", "event": "mill",
      "data": { "count": 5 }, "label": "Survivors deal 5 damage — Horde mills 5" }
  ]
}
```

**BUILDER'S CHOICE (recommended):** make the log the source of truth
(event-sourcing) — state is a fold over events, and undo = drop the tail and
re-fold. This makes unlimited undo (a hard requirement, doc 01 §7) nearly free
and auto-save trivially cheap (append one line).

## 4. Bundled starter deck — "Endless Ranks of the Dead"

Ship this classic zombie horde (adapted from Peter Knudson's original list —
it is *the* reference horde deck) so the app is playable before the Claude
pipeline exists. Card names below are real and lint-clean; resolve them
against Scryfall at build time and freeze the result into a `.horde.json`.

**Tokens (60):**
- 45 × Zombie token (2/2 black, type "Token Creature — Zombie")
- 15 × Zombie Giant token (5/5 black — printed in Innistrad token sets; if a
  5/5 Zombie Giant printing is awkward to resolve, any large black Zombie
  token printing is an acceptable substitute)

**Non-tokens (40):** *(counts × name — category / auto_rule gist)*
- 4 × **Cemetery Reaper** — anthem / other Zombies +1/+1 *(its mana-activated
  exile ability is simply never used — printed ability text that costs mana is
  inert under horde rules; the lint allows it as `warn` because the card
  functions fully as a lord without it — precedent from the original list)*
- 4 × **Death Baron** — anthem / Zombies +1/+1 and deathtouch
- 4 × **Lord of the Undead** — anthem / Zombies +1/+1
- 4 × **Undead Warchief** — anthem / Zombies +2/+1
- 3 × **Shepherd of Rot** — utility / "each player loses 1 life per Zombie" —
  treat its tap ability as triggering automatically each Horde turn
  (auto_rule states this)
- 3 × **Grave Titan** — bomb / ETB + attack: two 2/2 Zombie tokens
- 2 × **Army of the Damned** — bomb / thirteen 2/2 Zombie tokens, tapped
- 4 × **Infectious Horror** — utility / attack trigger: each opponent loses 2
- 4 × **Delirium Skeins** — utility / each player discards three cards
  (Survivors choose their own discards — C6)
- 4 × **Nested Ghoul** — utility / when dealt damage, spawn a 2/2 Zombie
- 4 × **Vengeful Dead** — utility / when this or another Zombie dies, each
  opponent loses 1 life

*(40 non-tokens, 60 tokens = 100. This list also serves as the golden test
case for the doc 04 linter: it should pass with at most `warn`-level flags on
Cemetery Reaper / Lord of the Undead's activated abilities.)*

## 5. Files on disk (suggested layout)

```
<appdata>/
  decks/<deck-id>.horde.json
  saves/current.save.json
  imagecache/<scryfall_id>-<size>.jpg
  settings.json
  prompts/generator-contract.md      // version-controlled with the app
```
