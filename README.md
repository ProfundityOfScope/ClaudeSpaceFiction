# ClaudeSpaceFiction

A text prototype for **Lightspeed**: a forever cruise on a relativistic worldship. You are the navigator, woken by the ship's Mind when there is something to decide. Arrive, put crews to work, stay as long as it pays, pick the next star, burn.

**Play it here: https://profundityofscope.github.io/ClaudeSpaceFiction/**

Type commands or tap the buttons; `help` lists everything. The voyage saves itself in the browser. Add `#seed-12345` to the address to open a particular galaxy.

The prototype was built to find out what is fun before anything is drawn. It is parked: playable, but not being worked on.

## How it works

- **The game never touches the page.** `Game.exec(line)` takes a command and returns lines of output. The browser page, the terminal player, the bot and the tests all drive that one function.
- **Nothing about the galaxy is stored.** Systems, their bodies and what a survey finds are worked out from the seed and a system's id whenever they are asked for, by integer hashing.
- **History is never stepped.** Who lives at a system in a given year is a function of the seed, the system and the year, so any date costs the same to ask about.
- **A save is small.** It holds the ship, the two clocks and what the navigator has seen and done. The rest is regenerated.
- **Every number that can be tuned is in one file**, `src/core/config.ts`.

TypeScript, no framework, no runtime dependencies.

## Where things are

```
src/core/          the game
  config.ts        every tunable number: galaxy, drive, materials, refits
  rng.ts           integer hashing, one stream per purpose
  galaxy.ts        where systems are and how thick the gas is
  system.ts        stars, bodies, seams, what a survey finds
  features.ts      the catalogue of natural oddities, with their text
  civs.ts          who lives where and when; the space they hold; ruins
  cultures.ts      the tables a culture is invented from
  travel.ts        trip planning: both clocks, fuel, shield
  mind.ts          the Mind's lines, and how one is chosen
  state.ts         what gets saved
  game.ts          the commands
  format.ts hull.ts words.ts    small helpers
src/web/           the page: page.html and main.ts
docs/index.html    the built page that GitHub Pages serves (generated)
tools/             build script, terminal player, bot, census
test/              determinism, calibration, physics, cultures, materials, saves
```

## Running it

Needs a recent Node 22 or later, which runs the TypeScript directly.

```
npm install
npm run play      # play in a terminal
npm run build     # rebuild docs/index.html from src/
npm test          # the tests
npm run check     # typecheck
npm run bot       # a bot flies 150 jumps and reports pacing and repeated lines
npm run census    # who is out there, and where each material is found
```

`docs/index.html` is generated. Edit `src/` and rebuild.

> [!NOTE]
> **AI disclosure.** This is a rapid prototype. The code, the tests and the in-game writing were largely written by Claude, Anthropic's AI model, working through Claude Code. The human role was mainly planning, design direction, play-testing and deciding what to build. It is checked by its own tests and by being played.
