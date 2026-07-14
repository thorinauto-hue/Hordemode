# 04 — Card Suitability Ruleset (the research)

The defining constraint of Horde Magic deck-building, straight from the format's
creators and every community guide since: **cards in the Horde deck must not
require the Horde to make choices.** The Horde has no pilot. It also has
infinite mana, no hand, never blocks, and its library is its life — each of
those properties bans whole categories of otherwise-normal Magic cards.

This ruleset is used twice: it is embedded in the Claude generator's system
prompt (doc 03) so illegal cards are rarely proposed, and it drives the app's
oracle-text lint (doc 03 §[2]) so the ones that slip through get caught.

The user's example is exactly right: in a "red goblin horde" deck, a card like
*"destroy target creature"* or *"Lightning Bolt any target"* is broken in PVE —
either the Horde must choose among the Survivors' creatures (it can't), or a
human has to puppet the Horde (defeats the point). What works instead:
effects that hit **everyone**, **every opponent**, or **the strongest/weakest by
fixed rule**, or that **hand the decision to the Survivors**.

---

## A. ALLOWED — the backbone of every horde deck

| Template | Why it works | Examples of the shape |
|---|---|---|
| **Token generators** | No choices; more bodies | "Create three 2/2 black Zombie creature tokens" |
| **Anthems / lords (global static pump)** | Choice-free, scales the whole board, the classic horde difficulty ramp | "Creatures you control get +1/+1", "Other Zombies you control get +1/+1 and have deathtouch" |
| **Mass keyword grants** | Static, symmetric over the Horde's board | "Creatures you control have haste/menace/trample" |
| **"Each opponent" effects** | No target selection — hits the team | "Each opponent loses 2 life", "Each opponent discards a card" |
| **Symmetric mass effects** | No choices (and wiping the Horde's own board is a legitimate, dramatic horde card in small doses) | "Each player sacrifices a creature", "All creatures get -1/-1 until end of turn" |
| **Survivor-choice effects** | The format explicitly blesses cards that *impose the decision on the Survivors* | "Each opponent sacrifices a creature", "…unless that player discards a card" |
| **Attack / combat-damage triggers** | The Horde always attacks, so these always fire, choice-free if the trigger itself is choice-free | "Whenever a Zombie you control attacks, defending player loses 1 life" |
| **ETB triggers (choice-free)** | Fire automatically on the reveal step | "When ~ enters, each opponent mills three cards" |
| **Death triggers (choice-free)** | Punish the Survivors for doing their job | "When ~ dies, each opponent loses 2 life" |
| **Big dumb creatures ("bosses")** | A 7/7 with menace needs no decisions | Vanilla/french-vanilla fatties on theme |
| **Curses / "enchant player" auras** | Survivors share a team, so "enchanted player" = the team; no real choice | "Enchanted player can't gain life" |
| **Coin flips / pure randomness** | Random ≠ choice; adds chaos the format loves | "Flip a coin. If heads, ~ deals 3 damage to each opponent" |
| **"Can't block" / "must be blocked" statics** | Choice-free combat warping | "Creatures you control can't be blocked except by two or more creatures" |

## B. BANNED — and exactly why

| # | Category | Why it breaks | Lint signal (oracle text / fields) |
|---|---|---|---|
| B1 | **Targeted removal / targeted anything among multiple options** | The Horde can't pick which Survivor creature to kill or which of its own creatures to pump | `target creature`, `target artifact`, `target permanent`, `target spell` — *except* whitelisted shapes in §C |
| B2 | **Modal spells** | "Choose one —" is a choice by definition | `choose one`, `choose two`, `choose up to` |
| B3 | **X costs** | The Horde has infinite mana → X = ∞ → instant kill or absurdity | `{X}` in `mana_cost`; `X` referenced in cost text |
| B4 | **Mana-activated abilities** | Infinite mana → infinitely activatable; also requires choosing when/target | `{`…`}:` activation costs containing mana symbols |
| B5 | **Counterspells & reactive instants** | The Horde never has priority off-turn and holds no hand; nothing to react with | `counter target spell`; instant-speed "when an opponent…" responses |
| B6 | **Card draw / hand-matters** | The Horde has no hand; "draw a card" is meaningless or requires new rules | `draw a card` (for the Horde), `discard` costs, `madness`, hand-size references |
| B7 | **Tutors / library search & shuffle** | The library is the Horde's life total — searching stalls the game and shuffling erases the Survivors' mill progress | `search your library`, `shuffle your library` |
| B8 | **Lifegain (for the Horde)** | The Horde has no life total; "gain N life" has no defined meaning (some variants convert it to un-milling — too fiddly, ban it) | `you gain` N `life` |
| B9 | **Planeswalkers** | Every turn is a choice of ability; loyalty targets | `type_line` contains `Planeswalker` |
| B10 | **Equipment** | Needs equip targets and mana | `type_line` contains `Equipment` |
| B11 | **Auras that enchant the Horde's own creatures** | Needs a target on cast and on every re-cast | `Enchant creature` (see §C3 exception) |
| B12 | **"You may" decision chains** | Optional choices with no fixed answer; the app's "always yes" rule (doc 01 §5) covers a stray one, but decks shouldn't lean on them | dense `you may` usage — `warn`, not hard reject |
| B13 | **Alternative win/lose conditions & game-warping statics** | "You win the game", "players can't cast spells" style effects break the PVE frame | case-by-case; keep a literal denylist |
| B14 | **Defensive/blocking cards** | The Horde never blocks; Fog effects, "defender" walls are dead cards | `defender`, `prevent all combat damage` on the horde's side |
| B15 | **Cards referencing specific opponents' properties needing evaluation** | "Destroy the creature with the highest power an opponent controls" is *fine* (deterministic!), but "choose a creature type" etc. is not | `choose a creature type`, `name a card` |

*(Lint signals are heuristics for the doc 03 validator — regex over Scryfall
oracle text plus type_line/mana_cost fields. Severity: B1–B11 = reject,
B12/B14 = warn, B13/B15 = denylist + judgement.)*

## C. CONDITIONALLY ALLOWED — legal only with a fixed auto-rule

These templates *look* like choices but resolve deterministically under the
app's auto-resolution rules (doc 01 §5). The generator may use them **only** if
it attaches the matching `auto_rule` string:

| # | Template | Fixed resolution |
|---|---|---|
| C1 | "**Target opponent/player** loses N life / discards / mills" | The Survivor team — survivors share a life total, so no real choice exists |
| C2 | "Deals N damage to **any target**" | Always the Survivor team's face |
| C3 | Aura with strong horde flavor (rare, e.g. a "monster gets angrier" enchant) | Attaches to the **strongest** Horde creature (highest power, then newest); re-attach rule stated on the card entry |
| C4 | "Sacrifice a creature" as a cost/effect on the Horde | The **weakest** Horde creature (doc 01 §5 rule 3) |
| C5 | "Destroy the creature **with the greatest power** among opponents' creatures" and similar superlative-selectors | Deterministic — ties broken by Survivors' choice |
| C6 | "**Each opponent** sacrifices a creature / discards a card" | Survivors choose their own — explicitly good horde design |

Guidance to the generator: C-class cards should be a seasoning, not the base —
aim for ≤8 of the 40 non-token slots, because each one adds a beat where the
app must display and players must apply an auto-rule.

## D. Design-quality guidance (not legality — deck *goodness*)

Also baked into the generator prompt:

1. **Escalation curve.** The classic horde experience: chaff early, anthems
   stacking mid-game, a couple of terrifying non-token "bosses" that make the
   table groan. Since reveal order is random, escalation comes from *density*
   (many anthems = later turns statistically scarier as more are out).
2. **Tokens carry the deck.** 60 token slots in 2–4 shapes; mostly one cheap
   staple shape (the "goblin" of the deck) plus a scarier minority shape.
3. **Every non-token should do something the turn it flips.** The Horde can't
   hold cards; slow value engines (investigate, sagas needing choices) whiff.
4. **Symmetric board wipes: at most 1–2**, as dramatic reset valves — they're
   the Horde nuking its own board along with the Survivors'.
5. **Theme discipline.** A red goblin horde should read like a goblin warren
   fell on the table: tribal lords, haste, face burn ("each opponent"),
   recklessness. Color identity stays inside the requested colors.
6. **Difficulty levers the generator can pull** (and should report in
   `design_notes`): token P/T, anthem count, boss count/size, "each opponent
   loses life" density, death-trigger density.
7. **Fun beats optimal.** The format is explicitly casual — coin flips,
   goofy-on-theme cards, and flavor text-worthy bosses are encouraged. The
   Horde should feel like a movie monster, not a tuned netdeck.

## E. Worked example: "red goblin horde" — right vs wrong

| Wrong (and why) | Right replacement |
|---|---|
| Lightning Bolt — "any target" is fine per C2, but 4 copies of face-only burn is boring | "~ deals 2 damage to each opponent" shapes |
| Fireball — X cost (B3) | Fixed-number "each opponent" burn |
| Goblin Grenade — targets + sacrifice choice (B1+C4 stack) | Death-trigger goblins ("When ~ dies, it deals 2 damage to each opponent") |
| Krenko, Mob Boss — mana-activated tap ability (B4-adjacent, tap choice) | "At the beginning of combat, create two 1/1 Goblins" shapes |
| Shared Animosity — "creatures you control of the chosen type…" wait, it's attack-scaled and choice-free — **legal and great** | ✓ keep |
| Goblin Chieftain — pure lord, no choices | ✓ keep — this is the archetypal horde card |

---

### Where this ruleset comes from

Synthesised from the format's founding documents and the community consensus
that followed: Peter Knudson's original Horde Magic rules ("cards included in
the deck should not cause the Horde to have to make choices… this excludes
almost any card that targets individual objects"; "global effects, lord
effects, token generators and cards that impose the decision on the Survivors
are appropriate"; "be wary of any cards with X costs or activated abilities
that cost mana"), the MTG Wiki's format page, hordemagic.com's rules summary,
and later deck-building guides. Sources are linked at the bottom of doc 01.
The B/C-class split and the auto-rule mechanism are this project's
formalisation of those guidelines so that software (and a generator LLM) can
apply them mechanically.
