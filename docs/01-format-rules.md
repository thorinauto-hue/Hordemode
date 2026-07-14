# 01 — Horde Magic: Format Rules & the Automated Turn Engine

Horde Magic is a casual cooperative ("PVE") variant created by Peter Knudson in
2011 and popularised by an official Wizards "Serious Fun" article. All human
players (the **Survivors**) team up against an automated deck (the **Horde**)
that plays itself. This document specifies the rules **as the app implements
them**. Where community variants disagree, the app default is stated and the
variation is exposed as a house-rule toggle.

The app's primary audience is exactly **2 Survivors** (the user and their
partner), so all defaults below are tuned for two players, with settings for
1–4+.

---

## 1. The two sides

### The Horde
- A **100-card deck**: by convention **~60 token cards and ~40 non-token cards**
  (real spells/creatures/enchantments). This ratio is a deck-building guideline,
  not a runtime rule — the engine just plays whatever the deck file contains.
- The Horde has **no life total. Its library is its life.** Any damage dealt to
  the Horde, and any life loss inflicted on it, instead **mills that many cards**
  from the top of its library into its graveyard.
- The Horde has **no hand** (by default), **never makes choices**, **never
  blocks**, and has **infinite mana** (it casts everything for free — which is
  why X-costs and mana-activated abilities are banned from horde decks, see doc
  04).
- Milled/destroyed **token cards go to the Horde's graveyard** and stay there
  (they are physical proxies for tokens; on the battlefield they behave as
  tokens, but in the library/graveyard they are just cards to chew through).
  - House-rule toggle: "tokens milled from the library are exiled instead"
    (makes the game slightly harder to end by mill; **default OFF**).

### The Survivors
- Play their own normal decks (physically, at the table — the app does not
  manage survivor decks or hands).
- Share a **team life total**. Default: **20 per Survivor** (2 players = 40).
  Configurable at game setup.
- Take their turns **simultaneously** as a team (they may coordinate freely,
  share attacks/blocks strategy, but each player still controls their own
  permanents and resources — the usual multiplayer targeting rules apply on
  their side).
- The Survivors, collectively, are "the Horde's opponent": horde effects that
  say "each opponent" hit the team once per player; "target opponent"/"target
  player" hit the shared team life total (no choice needed).

## 2. Win / loss conditions

- **Survivors win** when the Horde has: no cards in library, no cards in hand
  (if a variant gave it one), **and** no creatures on the battlefield.
- **Horde wins** when the Survivors' shared life total is 0 or less (or a
  poison/alt-loss house rule triggers, if enabled).
- The app must detect and announce both states automatically.

## 3. Game structure

1. **Setup phase.** Survivors take **3 full team turns** before the Horde's
   first turn (configurable 0–5; default 3). The Horde does nothing during
   these.
2. After setup, turns alternate: **Survivor team turn → Horde turn → …**

### The Survivor team turn (what the app does during it)
The app is mostly passive; it provides input controls for anything the players
do *to the Horde*:
- **"Deal N damage to the Horde"** → mills N cards (animated, cards shown).
  This is the single most-used control in the app — make it fast (big button +
  number pad / repeated-tap increments).
- **Destroy / exile / bounce a Horde creature** (bounce sends a token card to
  the graveyard instead of a hand — tokens cease to exist; a bounced non-token
  goes on top of the Horde's library by default, toggleable to graveyard).
- **Tap/untap a Horde permanent** (for survivor effects like Frost Lynx).
- **Apply -X/-X or damage marks to a Horde creature** (state tracked until
  cleanup).
- **"Sacrifice" prompts**: if a survivor effect makes the Horde sacrifice, app
  auto-picks per the auto-resolution rules (§5) — default: the **weakest**
  creature (lowest power, then toughness, then oldest); toggle to "survivors
  choose".

### The Horde turn — the automated algorithm

This is the heart of the app. Pseudocode:

```
HORDE TURN:
1. UNTAP    — untap all Horde permanents.
2. UPKEEP   — auto-resolve any upkeep triggers on Horde permanents
              (deck legality rules guarantee these are choice-free).
3. REVEAL   — reveal cards one at a time from the top of the Horde library:
                • each revealed TOKEN card: set aside (it will be cast)
                • keep revealing until a NON-TOKEN card is revealed,
                  or the library empties.
              Then CAST everything revealed, for free:
                • token cards        → enter the battlefield as creatures
                • creature cards     → enter the battlefield
                • enchantments       → enter the battlefield
                • sorceries/instants → auto-resolve (per card auto-rules,
                                        see §5), then to graveyard
              ETB triggers auto-resolve as each permanent enters.
4. COMBAT   — ALL Horde creatures attack, every turn, if able.
              Horde creatures effectively have haste (tokens cast this turn
              attack this turn) — this is core to the format.
              The app runs an assisted combat flow:
                a. Show all attackers in a row.
                b. Survivors physically declare blocks with their paper
                   creatures; in the app, for each attacker they mark:
                   "blocked" or "unblocked".
                c. For blocked attackers: survivors resolve the paper side
                   themselves, then tell the app the outcome for the Horde
                   creature — dead / survives (+ damage marked).
                   First-strike/deathtouch/trample on Horde creatures is
                   shown as a badge so players can resolve correctly;
                   trample overflow damage is entered manually.
                d. For unblocked attackers: app sums total power (+ current
                   buffs) and deducts it from the team life total in one
                   confirmation step. Lifelink/infect badges honored.
5. POST-COMBAT — (house-rule toggle, default OFF) the Horde casts castable
              cards from its graveyard (flashback etc.). Default off to keep
              the mill win-condition clean.
6. END      — end-of-turn triggers auto-resolve; damage clears; "until end
              of turn" effects expire.
```

**Empty-library reveal:** if the reveal step empties the library without hitting
a non-token, the Horde simply casts what it revealed. The Horde is now in
top-decked-out state — Survivors win as soon as its board is cleared.

## 4. Difficulty scaling

Classic scaling knobs, all exposed at game setup as one **difficulty preset**
picker (Easy / Normal / Hard / Nightmare) with an "advanced" panel:

| Knob | Default (2 players) | Notes |
|---|---|---|
| Horde library size | 100 (full deck) | Classic scaling deals the Horde ~25 cards per Survivor (2p = 50) for a shorter game; offer both. Cards are removed **at random** when scaled down. |
| Setup turns | 3 | Fewer = harder. |
| Team life | 20 × players | Flat 60 is another common variant. |
| Token multiplier | ×1 | Nightmare: each revealed token card puts 2 tokens in (image shown with a ×2 badge). |
| Horde "haste" | ON | Turning off gives survivors a turn to react — much easier. |
| Graveyard recursion (step 5) | OFF | ON = harder, slower. |
| Milled tokens exiled | OFF | ON = harder to mill out. |

## 5. Auto-resolution rules (how the Horde "decides" without deciding)

Deck legality (doc 04) is designed so the Horde almost never faces a choice.
For the few templated choices that remain, the engine uses these fixed rules —
they must be shown in a rules-reference screen so players trust the app:

1. **"Target opponent / target player / each opponent"** → the Survivor team
   (shared life). No choice exists.
2. **"Any target" (burn)** → always the Survivor team's face.
3. **Horde must sacrifice / discard / choose its own creature** → weakest
   creature (lowest power → lowest toughness → oldest on battlefield).
4. **A Horde aura/equipment needs a bearer** (only legal if whitelisted with an
   auto-rule) → strongest Horde creature (highest power → newest).
5. **"You may…" on Horde cards** → the Horde always says yes if the effect can
   change the game, else no.
6. **Choices that only Survivors can evaluate** ("each opponent sacrifices a
   creature", "unless you discard a card") → the app prompts: **Survivors
   choose**, then they confirm it happened. Cards that impose choices on
   survivors are explicitly legal and good horde design.
7. **Coin flips / random** → app RNG, animated.
8. **Anything else** → the app pops a "Manual resolution" card view: players
   read the card and apply it by hand with the generic board controls. This is
   the escape hatch that keeps a slightly-illegal deck playable instead of
   crashing the game.

## 6. Rules-engine scope — deliberately shallow

**BUILDER'S CHOICE (important):** do *not* build a full MTG rules engine. The
app is a smart tracker, not a judge. It needs to know, per card:

- Is it a token or non-token?
- Is it a permanent (stays on board) or one-shot (resolve & bin)?
- Power/toughness and combat-relevant keywords (haste is implied; badge
  flying/menace/trample/deathtouch/lifelink/first strike so players block
  correctly with paper cards).
- Static buffs that change attack math (anthems: "+1/+1 to your creatures") —
  worth automating because they're everywhere in horde decks; a simple
  `{scope, power, toughness}` static-effect model covers nearly all of them.
- A short **auto-rule text** string per non-token card (provided by the deck
  generator, doc 03) that the app displays when the card resolves, telling the
  humans exactly what happens. The humans are the rules engine of last resort.

Everything subtler (ETB triggers with odd conditions, replacement effects) is
handled by displaying the card big and clear plus its auto-rule text, and
letting players apply it via the generic controls. This keeps the build small
and correctness achievable.

## 7. Log & undo

Every state change (reveal, cast, attack, mill, life change, creature death)
goes into an append-only **game log** with an **unlimited undo stack**. Misclicks
during a physical game are constant; undo is a hard requirement, not polish.

---

### Sources (format research)

- [Horde Magic — MTG Wiki (Fandom)](https://mtg.fandom.com/wiki/Horde_Magic)
- [Horde Magic — mtg.wiki](https://mtg.wiki/page/Horde_Magic)
- [Basic Horde Magic Rules — hordemagic.com](https://hordemagic.com/basic-horde-rules/)
- [Horde Magic Revisited — The Cardboard Republic](https://www.cardboardrepublic.com/articles/variants/horde-magic-revisited)
- [Horde Magic: A New Way to Play Magic — Quiet Speculation (original 2011 write-up era)](https://www.quietspeculation.com/2011/09/horde-magic-a-new-way-to-play-magic-and-survive-zombie-invasions/)
- [Commander in the Time of Coronavirus: Horde Magic — CoolStuffInc](https://www.coolstuffinc.com/a/markwischkaemper-04012020-commander-in-the-time-of-coronavirus-horde-magic)
- [MTG Players Uncover Forgotten PvE Commander Alternative — MTG Rocks](https://mtgrocks.com/horde-mtg-format/)
