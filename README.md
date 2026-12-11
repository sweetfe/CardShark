# CardShark

**[▶ Play it here](https://sweetfe.github.io/CardShark/)**

**A blackjack card counting trainer that runs entirely in your browser.**

CardShark teaches card counting progressively, from the simple Hi-Lo shortcut up to full deck-composition tracking. It's a personal brain-training project: no accounts, no backend, no tracking. Open `index.html` and play.

## Try it

No install or server needed. Download or clone the repo and open `index.html` in any modern browser. It works on desktop and phone-sized screens.

## Features (Phase 1, built and working)

- **Four counting systems:** Hi-Lo, KO (Knock-Out), Hi-Opt I, and Hi-Opt II, with live running count and true count
- **Real blackjack play:** deal, hit, stand, and double down, with a configurable shoe of 1, 2, 6, or 8 decks
- **Basic strategy hints** for hard totals, soft totals, and pairs, correct for the current hand
- **Count deviation hints** (count-adjusted plays such as 16 vs 10) as a separate toggle, so you can learn basic strategy first and layer in deviations later
- **Bet signal** (bet more / bet minimum / neutral) keyed to the true count
- **Four training modes:** Count Drill, Strategy Drill, Full Simulation, and Shark (no help at all)
- **Bottom hint dock** that slides up on hover or touch, with the strategy hint, deviation hint, and running/true count
- **Reference screens** for counting systems, hard totals, soft totals, pairs, and deviations
- **Session stats and history** saved locally in the browser
- **Casino-style design:** green felt, gold accents, and fluid card sizing that adapts to small phone screens, landscape mode, and touch targets

## Roadmap (Phase 2, planned)

- Split hand support
- Full deck-composition tracker for Shark mode
- Pure Count Drill mode
- Progress and leveling system with accuracy gates
- Session review screen
- Android APK via Capacitor (the same workflow used for [GameClock](https://github.com/sweetfe/GameClock))

## How it's built

Vanilla HTML, CSS, and JavaScript in a single file. There are no frameworks and no dependencies. All game logic runs client-side, and stats and settings are stored in the browser's `localStorage`. No personal data is collected or sent anywhere.

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the full design: counting systems, strategy tables, settings, and build phases.

## Built with AI

I designed the concept and feature set, specified how the training should progress, and tested it as I went. The code was written in collaboration with Claude (Anthropic), working from my requirements and the architecture document, which I used to keep the project on track from the start.

## Note

This is a training and brain-exercise tool. Card counting isn't illegal, but casinos can ask counters to leave.
