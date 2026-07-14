# 02 — App Design: Screens, Layout & UX

Stack-agnostic UI/UX specification. The physical context matters: **the app runs
on a desktop/laptop screen sitting at the end of a table where two people are
playing paper Magic.** Everything must be readable from a metre away, operable
in two or three big clicks between paper actions, and impossible to get lost in
mid-game.

Design principles:

1. **Big, table-readable UI.** Large card images, huge numbers (library count,
   team life), high contrast. Dark theme default (kitchen-table lighting).
2. **The Horde is a character.** The Horde turn should feel like an event —
   cards flip over one by one, tokens slam onto the board, the attack step
   growls. Theatrics are a feature of this format, not decoration.
3. **Two-click rule.** Any common in-game action (deal damage, kill a creature,
   advance the turn) reachable in ≤2 interactions from the game board.
4. **Never lose a game to a misclick.** Undo everywhere; destructive non-game
   actions (delete deck) confirm.

---

## Screen map

```
┌────────────────┐
│  1. HOME /     │──── "Play" ────────▶ 3. GAME SETUP ──▶ 4. GAME BOARD ──▶ 5. GAME OVER
│  HORDE SELECT  │──── "Build new" ──▶ 2. DECK BUILDER (Claude chat)
│                │──── deck card ⋮ ──▶ 6. DECK VIEWER / MANAGER
└────────────────┘
```

## 1. Home / Horde Select

The opening screen. A gallery of saved horde decks, each as a large "boss card":

- Cover art (art_crop of a signature card, chosen in the deck file), deck name,
  color pips, one-line flavor description ("A tide of shambling zombies that
  grows faster than you can cut it down"), difficulty stars, card count,
  last-played date.
- Primary action per card: **Fight this Horde** → Game Setup.
- Secondary (⋮ menu): View decklist, Edit metadata, Re-download images, Export
  deck file, Delete.
- One persistent primary button: **⚒ Build a new Horde** → Deck Builder.
- Empty state (first run): explains the app in 3 sentences + a "Build your
  first Horde" button; ship with 1–2 bundled starter decks (doc 06 includes
  one) so the app is playable before Claude is ever invoked.

## 2. Deck Builder (Claude chat)

Deliberately simple — a chat, not a deck-editing IDE. Full pipeline in doc 03.

Layout: two panes.
- **Left: chat transcript.** User prompt box at bottom ("Describe the horde you
  want to fight…"). Claude's replies render as normal chat bubbles.
- **Right: proposal panel.** When Claude returns a deck proposal, this pane
  shows the structured breakdown: deck name + flavor blurb, token package
  (image + count per token type), spell list grouped by category (Anthems /
  Removal & Disruption / Bombs / Utility) with mana curve strip and card
  thumbnails (hover/click = full card), difficulty estimate, and Claude's
  design notes ("the deck escalates via Bad Moon effects; watch out for turn
  6+").
- **Accept / Deny bar** pinned under the proposal:
  - **Accept** → app resolves + downloads all images (progress bar), saves the
    deck, lands on Home with the new deck highlighted.
  - **Deny** → focus returns to the chat box, pre-hinted: "Tell Claude what to
    change…". The revision request goes back to the same Claude session with
    full context.
- Status states the panel must handle: *generating* (Claude thinking, streamed
  status), *validating* (Scryfall resolution + legality lint, doc 03),
  *needs-repair* (Claude auto-fixing rejected cards — shown, not hidden),
  *ready for review*, *error* (CLI missing / offline) with a readable message.

## 3. Game Setup

One compact screen after picking a horde:

- Number of survivors (default **2**), team life (auto: 20 × survivors,
  editable).
- Difficulty preset: Easy / Normal / Hard / Nightmare, mapping to the knobs in
  doc 01 §4, with an "Advanced" expander exposing each knob directly.
- Horde library size for this game (full 100 / scaled 25-per-survivor).
- Big **Begin the Assault** button.
- Setup is remembered per-deck (last-used settings preload).

## 4. Game Board — the main event

Single screen, no scrolling during play. Layout regions:

```
┌───────────────────────────────────────────────────────────────────┐
│ TOP BAR: deck name · turn counter · phase indicator · undo · log  │
├────────────┬──────────────────────────────────────────────────────┤
│  HORDE     │   HORDE BATTLEFIELD                                  │
│  STATUS    │   ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐            │
│            │   │token│ │token│ │token│ │creat│ │ench │  …         │
│  Library   │   └─────┘ └─────┘ └─────┘ └─────┘ └─────┘            │
│  ▓▓▓▓ 73   │   (auto-grid; identical tokens stack with ×N badge;  │
│  (HP bar)  │    tap = action sheet: destroy/exile/tap/-X-X/zoom)  │
│            │                                                      │
│  Graveyard │──────────────────────────────────────────────────────│
│  (23) tap  │   REVEAL STRIP: this turn's flipped cards, in order  │
│  to browse │──────────────────────────────────────────────────────│
│            │   SURVIVORS: ❤ 34 / 40   [−] [+] [take attack dmg]   │
├────────────┴──────────────────────────────────────────────────────┤
│ ACTION BAR:  [⚔ DEAL DAMAGE TO HORDE]   [▶ HORDE TURN]   [phase…] │
└───────────────────────────────────────────────────────────────────┘
```

Key interactions:

- **HORDE TURN button** runs the doc 01 §3 algorithm as a stepped sequence with
  animation: flip… flip… flip (tokens sliding to the battlefield), non-token
  slams center-stage with its auto-rule text, then the combat assist flow
  (attackers line up → mark blocked/unblocked → confirm damage). Every step has
  a visible "Next ▸" so the humans control pacing; nothing auto-advances while
  they're resolving paper cards.
- **DEAL DAMAGE TO HORDE**: opens a number pad (and quick +1/+2/+3/+5 chips);
  confirming mills that many cards with a quick flip animation into the
  graveyard pile. Also reachable by clicking the library itself.
- **Creature cards** on the horde battlefield: single click opens a radial /
  action sheet — Destroy · Exile · Bounce · Tap · Mark damage · −X/−X · Zoom.
  Identical tokens stack (one image, ×12 badge); actions on a stack ask "how
  many?".
- **Anthem math is automated**: each creature/stack shows its *current* P/T
  including static buffs, so nobody does mental arithmetic at 11pm.
- **Log drawer** (top bar): scrollable event history; every entry has
  "↩ undo to here".
- **Zoom**: any card anywhere click-and-holds (or right-clicks) to full-size.

## 5. Game Over

- Survivors win → triumphant full-screen ("The Horde is vanquished — 14 turns,
  87 damage dealt"), stats pulled from the log (damage dealt, biggest single
  turn, closest call on life).
- Horde wins → suitably ominous equivalent.
- Buttons: Rematch (same settings) · Change difficulty · Home.

## 6. Deck Viewer / Manager

- Full decklist view: token package with counts, spells sorted by mana value,
  each row with thumbnail; click for full card + its auto-rule text.
- Edit: metadata (name, blurb, cover art choice, difficulty stars) is freely
  editable. **BUILDER'S CHOICE:** manual card add/remove is nice-to-have; the
  primary editing path is "Deny/revise via chat", so a v1 without manual card
  editing is acceptable.
- "Re-download images" and "Verify against Scryfall" maintenance actions.

## Cross-cutting

- **Offline-first during play**: once a deck's images are cached, the game
  board must never issue a network request. Deck *building* requires network
  (Claude + Scryfall) and should say so when offline.
- **Persistence**: auto-save the full game state after every action; on
  launch, offer "Resume game in progress?" if one exists. Kitchen-table games
  get interrupted.
- **Input**: mouse-first; full keyboard shortcuts (Space = advance horde turn
  step, D = damage dialog, U = undo) as a bonus. If the chosen stack makes
  touch easy, hit targets are already sized for it.
- **No accounts, no cloud, no telemetry.** Local files only (doc 06).
