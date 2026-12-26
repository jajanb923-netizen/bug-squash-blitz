# AI Workflow Showcase — Bug Squash Blitz

## The game
Bug Squash Blitz is a 60-second, booth-ready aim trainer built for
Category 3 (Event Mini Game) of the Cloud9 x JetBrains "Sky's The Limit"
Hackathon 2026. One static HTML file, canvas rendering, synthesised
WebAudio sound, offline localStorage leaderboard, self-resetting attract
loop. Play: https://jajanb923-netizen.github.io/bug-squash-blitz/

## JetBrains tooling used
- **IntelliJ IDEA 2026.3.2 (build IU-263.9005.84), free core** — used on
  26 Dec 2026 for a headless code-inspection pass over the project
  (`inspect.sh`, Project Default profile) during the polish iteration.
  No account, licence code, or payment was needed for this use.
- Concrete examples (inspection finding → change → result):
  - `CssNonIntegerLengthInPixels` flagged three fractional font sizes
    (13.5px / 15.5px / 12.5px) → rounded to integer pixels → finding
    gone on re-inspection.
  - `UnnecessaryLocalVariableJS` flagged the scout-report `grade`
    variable → inlined into the DOM assignment → finding gone on
    re-inspection.
  - Remaining findings were reviewed and kept deliberately:
    `CssUnusedSymbol` (`.danger`, `.empty` are applied from JavaScript),
    `JSUnresolvedReference` (`webkitAudioContext` is the Safari
    fallback), and `JSJQueryEfficiency` (the `$` helper is a plain
    `getElementById` wrapper, not jQuery).

## AI-assisted workflow notes
- Difficulty was tuned with a Monte Carlo simulation of the exact
  spawn/type/combo/escape rules (300 rounds per player profile) plus
  headless-browser auto-play. After tuning (golden-bug rate 4.5% →
  3.5%, fast-bug rate 13% → 11%, spawn interval 800 ms → 850 ms base),
  simulated medians were roughly: strong player (380 ms clicks, 90%
  accuracy) ≈ 2,450 pts — above the fictional 2,000-point coach
  benchmark; casual player (650–800 ms, 70–78% accuracy) ≈
  1,150–1,455 pts. The PROSPECT stamp stays aspirational for booth
  players while a strong human round can reach it.
- Booth robustness passes: focus-loss pause, auto-reset countdown that
  pauses while initials are typed and re-arms afterward, keyboard
  pause (P/Esc) and mute (M), reduced-motion support, a compact card
  layout for short (≤880 px) booth/laptop screens so the leaderboard
  and Play again button stay above the fold, and a golden-bug freeze
  that also pauses bug ageing and spawning.
