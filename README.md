# Hordemode — MTG Horde Mode Companion App

## A note to the Claude reading this

**You are the builder. You are in control of how this app is made.**

This repository currently contains no code — only a complete planning and research
package. A previous Claude session did the groundwork (format research, rules
engine design, card-legality ruleset, Scryfall integration notes, deck-generation
pipeline, UI layout) so that you can start building immediately without
re-researching any of it.

You decide everything about the *how*:

- **Tech stack** — web app, Electron/Tauri desktop app, native, whatever you judge
  best for a two-player desktop/couch experience. Nothing in these docs assumes a
  stack. Where a doc says "component" or "screen", read it as stack-agnostic.
- **Architecture, file layout, frameworks, storage engine** — your call.
- **Anything these docs under-specify** — use your judgement; the docs flag known
  open decisions explicitly with the marker `BUILDER'S CHOICE`.

What you should **not** change without asking the user:

- The core product concept (an automated Horde opponent for 2 human players).
- The Horde Magic rules as specified in `docs/01-format-rules.md` (they are
  configurable in-app; don't hard-code different defaults).
- The card-suitability ruleset in `docs/04-card-suitability.md` (it is the result
  of the format research and drives deck generation quality).
- The accept/deny chat flow for deck generation (explicit user requirement).

## What this app is

The user and their partner play Magic: The Gathering together and want to fight a
cooperative "Horde" — a PVE variant where an automated 100-card deck (mostly
creature tokens) plays against the human players with no human pilot. Normally you
build a physical horde deck; this app **replaces the physical horde deck
entirely**. The humans play their real paper decks at the table; the app (on a
desktop screen facing them) runs the Horde: reveals cards, puts tokens onto its
virtual battlefield, attacks every turn, tracks its library-as-life-total, and
walks the players through combat.

The app's second job is **building new Horde decks on demand**: a simple chat box
backed by a headless Claude CLI call. The user types "make me a red goblin horde",
Claude designs a legal, choice-free horde deck, the app validates it against
Scryfall, shows a breakdown with card images, and the user hits **Accept** (deck
is saved and images cached) or **Deny** (feedback goes back to Claude for a
revision).

## Reading order

| Doc | Contents |
|---|---|
| `docs/01-format-rules.md` | Horde Magic rules the app implements, the automated horde-turn algorithm, house-rule toggles, difficulty scaling |
| `docs/02-app-design.md` | Screens, layout, UX flows, interaction model for the game board |
| `docs/03-deck-generation.md` | Headless Claude CLI pipeline, prompt contract, validation loop, accept/deny chat |
| `docs/04-card-suitability.md` | **The research**: which real Magic cards are legal in a horde deck and why; the allow/ban ruleset the generator and validator both use |
| `docs/05-scryfall.md` | Scryfall API endpoints, token-card handling, image caching, rate-limit etiquette |
| `docs/06-data-schemas.md` | Deck file JSON schema, settings schema, save-game schema, starter example deck |

## Suggested build order (milestones)

1. **Deck loader + game board** — hand-author one horde deck JSON (a starter
   zombie deck is included in `docs/06-data-schemas.md`), fetch/cache its images
   from Scryfall, and get the game board playable end-to-end: setup turns, horde
   turn button, combat assist, damage-the-horde input, win/loss detection, undo.
   This is the whole product for game night; ship it first.
2. **Deck manager** — list saved decks, view a decklist, delete, re-download
   images.
3. **Claude deck builder** — the chat screen, headless CLI integration,
   validation loop, accept/deny.
4. **Polish** — animations for the reveal step, sound, difficulty presets,
   session log export.

Milestone 1 must work fully offline once a deck's images are cached — game night
should not depend on the network.
