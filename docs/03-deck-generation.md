# 03 — Deck Generation: Headless Claude Pipeline

The app builds new horde decks by shelling out to a **headless Claude Code CLI**
on the user's machine. The user experience is a plain chat with an accept/deny
gate (doc 02 §2). This doc specifies the pipeline, the prompt contract, and the
validation loop that turns a free-text request into a legal, image-resolved,
saved horde deck.

## Overview

```
user prompt ("red goblin horde, aggressive, gets scarier over time")
      │
      ▼
[1] claude -p  (headless, JSON out, system prompt = generator contract)
      │  produces: deck-proposal JSON (doc 06 schema)
      ▼
[2] APP VALIDATION
      a. schema check (shape, counts: ~100 cards, ~60/40 token split)
      b. Scryfall resolution (every card name → real card, doc 05)
      c. legality lint (oracle-text heuristics from doc 04)
      │
      ├─ problems found ──▶ [3] repair round-trip: problems sent back to the
      │                        SAME Claude session (--resume) → revised JSON
      │                        → back to [2]  (max 3 repair loops, then show
      │                        residual problems to the user honestly)
      ▼
[4] PROPOSAL RENDERED in the UI (breakdown + images + design notes)
      │
      ├─ DENY + feedback ──▶ back to [1] via --resume (same session, full context)
      ▼
[5] ACCEPT → download & cache all images → write deck file → done
```

## [1] Invoking Claude

- Command shape (verify flags against the installed CLI version at build time):

  ```
  claude -p "<user request>" \
    --system-prompt-file <generator-contract.md> \
    --output-format json \
    --max-turns 1
  ```

- **Conversation continuity** matters for Deny/revise: capture the `session_id`
  from the JSON result and use `claude --resume <session_id> -p "<feedback>"`
  for revisions, so Claude remembers the deck it proposed. If resume proves
  awkward, fall back to replaying the transcript into the prompt — an
  implementation detail, **BUILDER'S CHOICE**.
- Show streamed/status output in the UI if the CLI supports it
  (`--output-format stream-json`); otherwise a spinner with rotating flavor
  text ("Raising the dead…").
- **Network note:** by default give the generator Claude *no tools* — it
  designs from its own card knowledge and the app does all verification via
  Scryfall. This makes the contract simple and deterministic. (Letting Claude
  query Scryfall itself via bash is a possible upgrade; not required.)
- Timeouts and failure UX: 120s soft timeout → "still working" notice; hard
  failure → readable error with retry. Handle "claude CLI not installed /
  not logged in" as a first-class setup screen with instructions.

## The generator contract (system prompt)

Ship a version-controlled system-prompt file containing, in this order:

1. **Role**: "You design Horde Magic decks — a 100-card automated PVE deck…"
   plus a compressed statement of the format rules (doc 01 §1–3: free casting,
   no choices, library-as-life, all-attack).
2. **The full card-suitability ruleset** (doc 04) — the ban list logic, the
   allowed templates, and the auto-resolution rules the app supports (doc 01
   §5), so Claude only picks cards the engine can actually run.
3. **Composition requirements**:
   - exactly 100 cards: **60 token-card slots** (2–4 distinct token types,
     weighted — e.g. 40× Goblin 1/1, 15× Goblin Warrior 1/1, 5× Beetleback
     Chief-style token) and **40 non-token slots** (duplicates allowed and
     encouraged, typically 15–25 distinct cards);
   - a difficulty curve: cheap swarm early, anthems and escalation mid, a few
     haymakers ("bosses") late — and note that reveal order is random, so
     power must come from density, not sequencing;
   - theme fidelity: match the request's tribe/colors/flavor; every non-token
     card should make sense in the theme;
   - real, existing card names only — exact Oracle names, and for each token a
     Scryfall-identifiable token spec (name + P/T + colors + type line, e.g.
     "Zombie" 2/2 black creature token).
4. **Per-card metadata Claude must supply** (schema in doc 06): count, category
   (token/anthem/removal/bomb/utility), and **auto_rule** — one sentence of
   plain English the app displays when the card resolves ("Each Survivor
   sacrifices a creature of their choice"). For the handful of allowed
   template-choice cards, the auto_rule states the fixed resolution ("attaches
   to the strongest Horde creature").
5. **Output format**: "Respond with ONLY a JSON object matching this schema"
   + the schema + one worked example. Also require a short `design_notes`
   field (chat-visible explanation of how the deck plays) and `chat_reply`
   (the conversational text shown in the transcript).
6. **Repair mode instructions**: "If the user message is a VALIDATION REPORT,
   return the full corrected JSON, changing only what's needed."

## [2] App-side validation (never trust, always verify)

Claude will occasionally hallucinate a card name or slip in an illegal card.
Validation is the app's job:

- **Schema check** — parse JSON strictly; reject with specifics.
- **Count check** — 100 total, 55–65 tokens, warn outside.
- **Scryfall resolution** — resolve all non-token names via
  `POST /cards/collection` (batch, doc 05); resolve tokens via token search.
  Misses → repair report.
- **Legality lint** — run the resolved **oracle text** through the doc 04
  heuristic linter (regex-level checks: `\bchoose (one|two)\b` → modal, `{X}`
  in cost → X-spell, `target creature\b` without "you control" whitelist
  patterns, `search your library`, `you draw`, planeswalker type line, etc.).
  Each hit → `{card, rule_violated, severity: reject|warn}` in the repair
  report. `warn`-level items surface in the proposal UI as amber flags but
  don't block.
- **Color/theme sanity** — cheap check: card color identity ⊆ declared deck
  colors; violations are warnings.

## [3] Repair loop

Send the machine-readable validation report back to the same session:

```
VALIDATION REPORT (fix and resend full JSON):
- "Goblin Warchief of Krenko" — not found on Scryfall (closest: "Krenko, Mob Boss" — illegal: legendary with activated ability)
- "Fireball" — REJECTED: X cost (rule B3)
- "Goblin Grenade" — WARN: targets 'target creature or player'; allowed only with auto-rule 'always hits the Survivors' (rule A2). Confirm auto_rule.
```

Max 3 automatic loops. If problems remain, show the proposal anyway with the
unresolved issues clearly flagged and let the user Deny-with-feedback or accept
a hand-fixed subset (drop the bad cards, backfill with extra copies of legal
ones — offer this as a one-click "auto-fix by substitution").

## [4] The proposal UI & [5] Accept

Covered in doc 02 §2. On **Accept**:

1. Freeze the JSON into a deck file (doc 06 schema) with resolved Scryfall IDs.
2. Download all card images (normal size + art_crop for the cover) into the
   local image cache with the doc 05 etiquette (rate-limited, resumable,
   progress bar).
3. Register the deck in the local library; return to Home.

On **Deny**: the user's typed feedback goes to the same session; the new
proposal replaces the panel (keep the previous one reachable via a "versions"
dropdown — cheap and occasionally wanted).

## Sample end-to-end exchange (for testing)

> **User:** "A red goblin horde. Fast and stupid. It should throw its own
> guys at us sometimes."
>
> **Claude (chat_reply):** "Here's *The Krenkin' Crew* — 60 Goblin tokens in
> three flavors, 40 spells full of anthem effects (Goblin Chieftain-style),
> mass haste, and 'each opponent' burn. Instead of targeted sacrifice effects
> (illegal — the Horde can't choose), I used symmetrical blowouts like
> Goblin War Strike-style face damage counted off the Horde's own board.
> Difficulty ~3/5. Watch the anthem count: 4 lords online turns the 1/1s
> into a real clock."

This exchange, plus the starter zombie deck in doc 06, is the acceptance test
for the whole pipeline.
