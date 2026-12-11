# CardShark — Blackjack Card Counting Trainer
*Personal project. Brain exercise. Better than endless Spider Solitaire.*

---

## What It Is

A blackjack card counting trainer app that teaches multiple counting systems
progressively, from simple shortcuts to full deck composition tracking.
Designed for solo personal use — no accounts, no backend, no cloud.

Inspiration: Felice was taught card counting playing pinochle and spades as a
teenager. The cognitive skill is already there. This app trains it in a
blackjack context and adds progressively harder counting systems as a brain
workout.

---

## Platform

- **Primary:** Web app (HTML/JS, runs in browser, no install required)
- **Secondary:** Android APK via Capacitor (same workflow as GameClock/Task-Kitty)
- **No backend needed** — all logic runs client-side, state in localStorage

---

## Current Status: Phase 1 COMPLETE ✓

Phase 1 is fully built and working at `/Users/felice/VibeCode/CardShark/index.html`.
Open directly in browser — no server needed.

### What's working right now:
- Full casino aesthetic — deep green felt texture, gold accents, proper card faces
- Deal, Hit, Stand, Double Down with correct blackjack logic
- All four counting systems in the engine (Hi-Lo, KO, Hi-Opt I, Hi-Opt II)
- Running count and true count updating live as cards are dealt
- Shoe progress bar showing decks remaining
- Bet signal (▲ BET MORE / ▼ BET MIN / NEUTRAL) keyed to true count
- **Bottom dock** — slides up when cursor moves to bottom edge of screen
  (or touch on mobile). Contains:
  - 💡 STRATEGY HINT section — labeled clearly, shows best action as large
    letter + full word + "vs dealer X" context
  - Count Deviation section (when enabled)
  - Running and True count
  - Nav buttons: Reference, Settings, Stats, Home
- Basic strategy hints correct for current hand — bug fixed (was showing
  "deal a hand" even mid-hand; now correctly reads game phase)
- Deviation hints as separate toggle layer
- All four training modes selectable from mode screen
- Settings screen grouped by section — deck count, system, assistance level,
  training aids, display
- **Hints Enabled toggle** in Settings — hides/shows hint area in dock
- Reference screen with all five tabs: counting systems, hard totals, soft
  totals, pairs, deviations
- Session stats saved to localStorage, history screen working
- **Centered layout** — cards, totals, labels, action buttons all centered
- **Android/mobile responsive:**
  - Fluid card sizing via clamp() — shrinks gracefully on small screens
  - Small phone breakpoint (<400px) — tighter padding, smaller fonts
  - Landscape phone breakpoint — shorter cards, compressed layout
  - Touch targets — all interactive elements minimum 44-48px tap area
    (pointer: coarse media query)
  - Bottom dock trigger 32px tall on touch devices for easier activation

---

## Visual Design — Casino Aesthetic

- Deep green felt table background with texture overlay
- Warm radial gradient lighting feel — not flat/clinical
- Cards: proper casino-style faces, fluid size via clamp()
- Gold / cream accent colors throughout
- **Bottom hover dock:** Fixed at screen bottom, slides up smoothly on
  hover (desktop) or touch (mobile). Dark near-black background with
  gold border. Contains hint area + nav. Pull tab visible at screen edge.
- Toggle switches: OFF = dark crimson red with "OFF" label, ON = bright
  gold with "ON" label — high contrast, unmistakable

---

## Core Concept: Progressive Counting Systems

### Hi-Lo
- Cards 2-6: +1 | 7-9: 0 | 10/J/Q/K/A: -1
- Pairs cancel — see a low and high together, count neither
- Betting signal: count ≥+2 bet more, ≤0 bet minimum
- True count = running ÷ decks remaining

### KO — Knock Out
- Same as Hi-Lo except 7s count as +1
- No true count conversion needed — running count sufficient

### Hi-Opt I
- 3,4,6,7: +1 | 10,J,Q,K: -1 | 2,5,8,9,A: 0
- Aces tracked separately as side count

### Hi-Opt II
- 2,3,6,7: +1 | 4,5: +2 | 10,J,Q,K: -2 | 8,9,A: 0
- Highest accuracy, highest difficulty

### Full Composition — Shark Mode
- Track every card played by value across entire shoe
- Composition tracker panel (Phase 2) shows cards played to verify
  mental model; hidden in full Shark mode

---

## Basic Strategy — Hit/Stand/Double/Split Reference

Mathematically derived optimal play. Not opinion — solved math.

### Hint Display (Bottom Dock)
Slides up when cursor moves to bottom of screen (hover) or touch on mobile.
Clearly labeled "💡 STRATEGY HINT" so there's no ambiguity about what it is.

Shows:
- **Best Action** — large letter (H/S/D/SP) + full word + "vs dealer X"
- **Count Deviation** — if count changes the correct play
- **Running / True count**

Toggle in Settings → Training Aids → Hints Enabled (ON/OFF)
Also: Basic Strategy Hints toggle, Deviation Hints toggle (separate layers)

### Strategy Tables (6-deck, dealer stands soft 17 — adjusts per deck/rules)

**Hard Totals:**
| Player | 2  | 3  | 4  | 5  | 6  | 7  | 8  | 9  | 10 | A  |
|--------|----|----|----|----|----|----|----|----|----|----|
| 8-     | H  | H  | H  | H  | H  | H  | H  | H  | H  | H  |
| 9      | H  | D  | D  | D  | D  | H  | H  | H  | H  | H  |
| 10     | D  | D  | D  | D  | D  | D  | D  | D  | H  | H  |
| 11     | D  | D  | D  | D  | D  | D  | D  | D  | D  | H  |
| 12     | H  | H  | S  | S  | S  | H  | H  | H  | H  | H  |
| 13-14  | S  | S  | S  | S  | S  | H  | H  | H  | H  | H  |
| 15     | S  | S  | S  | S  | S  | H  | H  | H  | H  | H  |
| 16     | S  | S  | S  | S  | S  | H  | H  | H  | H  | H  |
| 17+    | S  | S  | S  | S  | S  | S  | S  | S  | S  | S  |

**Soft Totals:**
| Player    | 2  | 3  | 4  | 5  | 6  | 7  | 8  | 9  | 10 | A  |
|-----------|----|----|----|----|----|----|----|----|----|----|
| Soft 13-14| H  | H  | H  | D  | D  | H  | H  | H  | H  | H  |
| Soft 15-16| H  | H  | D  | D  | D  | H  | H  | H  | H  | H  |
| Soft 17   | H  | D  | D  | D  | D  | H  | H  | H  | H  | H  |
| Soft 18   | S  | D  | D  | D  | D  | S  | S  | H  | H  | H  |
| Soft 19+  | S  | S  | S  | S  | S  | S  | S  | S  | S  | S  |

**Pairs:**
| Pair  | 2  | 3  | 4  | 5  | 6  | 7  | 8  | 9  | 10 | A  |
|-------|----|----|----|----|----|----|----|----|----|----|
| 2-2   | SP | SP | SP | SP | SP | SP | H  | H  | H  | H  |
| 3-3   | SP | SP | SP | SP | SP | SP | H  | H  | H  | H  |
| 4-4   | H  | H  | H  | SP | SP | H  | H  | H  | H  | H  |
| 5-5   | D  | D  | D  | D  | D  | D  | D  | D  | H  | H  |
| 6-6   | SP | SP | SP | SP | SP | H  | H  | H  | H  | H  |
| 7-7   | SP | SP | SP | SP | SP | SP | H  | H  | H  | H  |
| 8-8   | SP | SP | SP | SP | SP | SP | SP | SP | SP | SP |
| 9-9   | SP | SP | SP | SP | SP | S  | SP | SP | S  | S  |
| 10-10 | S  | S  | S  | S  | S  | S  | S  | S  | S  | S  |
| A-A   | SP | SP | SP | SP | SP | SP | SP | SP | SP | SP |

Strategy table adjusts for deck count and house rules.

---

## Deviation Hints — Count-Adjusted Strategy

Key indices implemented:
- 16 vs 10: normally Stand, Hit at TC < 0
- 15 vs 10: normally Hit, Stand at TC ≥ +4
- 12 vs 2: normally Hit, Stand at TC ≥ +3
- 12 vs 3: normally Hit, Stand at TC ≥ +2
- 9 vs 2: normally Hit, Double at TC ≥ +1
- 10 vs A: normally Hit, Double at TC ≥ +4
- 10 vs 10: normally Hit, Double at TC ≥ +4
- Insurance: never take normally, take at TC ≥ +3

Separate toggle from basic strategy hints — off by default.
Learn the table first, then layer in deviations.

---

## Deck Count Selection

- 1 deck — count swings fast, good for learning
- 2 decks
- 6 decks — standard Vegas (default)
- 8 decks — some casinos

True count = running count ÷ decks remaining.
A +6 running count means very different things with 5 decks vs half a deck left.
App surfaces true count in multi-deck modes.

---

## Progress & Leveling System (Phase 2)

- Hi-Lo → KO: 95% count accuracy over 50 hands in Shadow mode
- KO → Hi-Opt I: 95% over 75 hands
- Hi-Opt I → Hi-Opt II: 95% over 100 hands
- Hi-Opt II → Full Composition: sustained accuracy at high deal speed
App suggests advancement, never forces it.

---

## Split Hand Tracking (Phase 2)

Both hands count toward running count as cards are dealt.
Hint system applies independently to each hand.

---

## Session History & Replay (Phase 2)

After session: review hands where decision differed from basic strategy,
count drift over time, hands where deviation would have changed the play.

---

## House Rules Selector

In Settings:
- Dealer soft 17: Hits (H17) or Stands (S17) — default S17
- Double after split: allowed or not
- Surrender: available or not
- Blackjack pays: 3:2 or 6:5

Strategy hints adjust automatically.

---

## Settings — Grouped by Relationship

### Game Setup
- Number of decks: 1 / 2 / 6 / 8
- Deal speed: Slow / Medium / Fast / Brutal
- House rules: soft 17, double after split, surrender, BJ payout

### Counting System
- Hi-Lo / KO / Hi-Opt I / Hi-Opt II / Full Composition

### Assistance Level
- **Assist** — app counts for you, count always visible
- **Shadow** — app counts silently, check it anytime (default)
- **Solo** — feedback at end of round only
- **Shark** — no help, no confirmation, no hints

### Training Aids
- Hints Enabled: On/Off (shows/hides hint dock area)
- Basic Strategy Hints: On/Off
- Deviation Hints: On/Off
- Hi-Lo Assist Counter: On/Off
- Count Confirmation: Immediate / Per Round / Never

### Display
- Show Shoe Progress: On/Off
- Show True Count: On/Off
- Show Bet Signal: On/Off

---

## Training Modes

**Mode 1: Count Drill** — Pure counting practice, no decisions
**Mode 2: Strategy Drill** — Decisions only, hints always on
**Mode 3: Full Simulation** — Real blackjack with counting, all toggles available
**Mode 4: Shark Mode** — All hints locked off, no help

---

## Screens

1. **Home** — mode selector, quick-start
2. **Mode Select** — choose training mode
3. **Settings** — full settings, grouped
4. **Game** — main table, bottom dock for hints/nav
5. **Reference** — counting systems, hard totals, soft totals, pairs, deviations
6. **Stats** — lifetime stats, session history, accuracy trends

---

## Point Math Reference (hint engine foundation)

Single deck: 52 cards
- Cards 2-9 (32 cards): sum = 176 points
- Cards 10/J/Q/K (16 cards): 160 points
- Aces (4 cards): 4 pts (low) or 44 pts (high)
- Total range per deck: 340 (all aces low) to 380 (all aces high)

Ace dual value is why soft hand logic is a distinct category.
Hint engine handles hard totals, soft totals, and pairs separately.

---

## Data / State

Everything local. No accounts. No server.
- localStorage for stats, settings, progress, personal bests
- Remembers last used settings
- No PII, no tracking, no analytics

---

## Tech Stack

- HTML/CSS/JS (vanilla)
- Capacitor for Android packaging (same as GameClock)
- Same keystore workflow: gameclock.keystore or new CardShark keystore TBD

---

## Build Phases

### Phase 1 — COMPLETE ✓
- Casino aesthetic (green felt, gold, proper cards, bottom hint dock)
- Hi-Lo, KO, Hi-Opt I, Hi-Opt II counting engines
- Basic strategy hints (correct for current hand)
- Deviation hints (separate toggle)
- Deck count selector (1, 2, 6, 8)
- All four training modes
- Settings screen grouped by section
- Reference screen with all five tabs
- Session stats in localStorage
- Centered layout
- Android/mobile responsive (clamp(), touch targets, breakpoints)
- Hints Enabled toggle in Settings

### Phase 2 — NEXT
- Full Composition / Shark mode with composition tracker panel
- Split hand support (currently shows "Split coming in Phase 2!")
- Count Drill pure mode (no decisions, just count cards flipping)
- Progress / leveling system with accuracy gates
- Session review screen (hand-by-hand notable decisions)
- Bet sizing advisor (more explicit guidance keyed to count)
- Animation polish — card dealing sequence, count bump effects
- Android APK via Capacitor

### Phase 3 — FUTURE
- Android APK polish (touch optimization, home screen icon, splash screen)
- Streak tracking and personal bests per counting system
- OpenClaw/API skill integration (Phase 3 stretch)

---

## Notes

- Felice has pinochle and spades card counting background — this is
  training transfer, not starting from scratch
- Pairing shortcut (pairs cancel to zero) emphasized early — how
  experienced counters actually process tables
- Basic strategy is solved math — hints are correct info, not a crutch.
  Turning them off is the challenge layer.
- Deviation hints bridge counting and decision-making — the feature that
  makes the count actually matter in play
- Bottom dock hover UX: cursor to bottom edge (desktop) or touch (mobile)
  — slides up with labeled hint area + nav. Stays up while hovering dock.
- This is a PERSONAL training tool. Casino card counting is not illegal
  but casinos can remove counters. App is for brain exercise and fun.

---

*Project started: March 2026*
*Phase 1 completed: March 2026*
*Phase 2: in queue*
