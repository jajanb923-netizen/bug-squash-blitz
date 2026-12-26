# Bug Squash Blitz

A 60-second, booth-ready aim-trainer mini game. You are the junior analyst on
booth duty: the codebase is crawling, and you have one minute to squash as many
bugs as you can. Chain hits to raise your combo multiplier, catch the golden
bug to freeze the swarm, and earn your analyst **scout report** at the end of
the round.

Built for **Category 3 — Event Mini Game** of the Cloud9 x JetBrains
"Sky's The Limit" Hackathon 2026.

**Play it:** open `index.html` in any modern browser, or use the hosted demo
linked from the hackathon submission. No install, no account, no network
needed — the whole game is one static HTML file.

## How to play

- **Mouse or touch.** Click / tap the bugs. That is the entire tutorial.
- A round lasts **60 seconds**. Difficulty escalates every 15 seconds: bugs
  spawn faster, move faster, and expire sooner.
- **Combo multiplier:** every 5 hits in a row raises your multiplier, up to
  ×5. One empty click — or one bug escaping — resets it to ×1.
- Beat the fictional coach's benchmark of **2,000 points** to earn the
  PROSPECT stamp on your scout report.

| Bug | Points | Behaviour |
| --- | --- | --- |
| Green bug | 10 | Standard target, ambles around the arena |
| Cyan fast bug | 30 | Small and quick — a real flick-shot test |
| Violet splitter | 15 | Splits into two fast mini-bugs when squashed |
| Golden bug | 100 | Rare. Squashing it freezes the whole swarm for 2 seconds |

## Why it works at a booth

- **Complete loop in about a minute:** attract screen → 60-second round →
  scout report (score, accuracy, average reaction time, best combo) →
  next player.
- **Self-resetting:** the report screen counts down and returns to the attract
  screen on its own, so the booth never sits on a dead screen between fans.
- **Offline leaderboard:** top-5 scores with arcade initials are stored in
  `localStorage` on the booth device — no Wi-Fi, no server, no sign-in.
  Open the same page on a second monitor to show the board.
- **Forgiving hardware:** vanilla HTML/CSS/JavaScript and a 2D canvas. No
  build step, no external assets, fonts, or libraries; sound is synthesised
  with WebAudio (mutable with the button or the `M` key). The round pauses
  automatically if the tab loses focus, so a player never loses time to the
  booth PC.
- **Original everything:** every bug, particle, and background detail is
  drawn in code. No third-party artwork, music, or game assets.

## Scout report

At the end of each round the game grades the run (S/A/B/C/D) and reports
accuracy, average reaction time in milliseconds, best combo streak, and bugs
squashed — a playful nod to the analyst reports a coaching staff reads after
a match, and a reason for the next fan in line to try to beat it.

## Tech notes

- Single file: `index.html` (markup, styles, and game logic).
- Canvas 2D rendering with device-pixel-ratio scaling; respects
  `prefers-reduced-motion`.
- Spawn engine with four difficulty phases, lifetime rings so players can
  read urgency, particle bursts, floating score text, and splat decals.
- A tiny `window.BugSquashBlitz` hook (`start()`, `state`, `version`) is
  exposed for booth diagnostics and automated smoke tests.

## JetBrains tooling

IntelliJ IDEA 2026.3.2 (free core) was used for a headless
code-inspection pass during the polish iteration; the findings that were
fixed, and the ones deliberately kept, are documented in
[`AI_SHOWCASE.md`](AI_SHOWCASE.md).

## License

MIT — see [`LICENSE`](LICENSE).
