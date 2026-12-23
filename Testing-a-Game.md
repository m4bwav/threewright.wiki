`tw check` says that a page loads and draws. The five commands on this page say whether a game holds up while somebody plays it: `play`, `feel`, `clearance`, `score` and `review`. The first three open the page in headless Chrome; `score` and `review` only read files.

The examples run on the repository's own test pages (`tests/fixtures/pages`). Most have a planted fault, so you can see what a finding looks like. Sections marked "recorded" hold times that change a little from run to run.

| Question | Command | Since |
|---|---|---|
| Can it be played for a minute without a crash or a dead end? | [`play`](#play) | 1.10.0 |
| Does it answer input fast, and are flashes and shakes in bounds? | [`feel`](#feel) | 1.11.0 |
| Do moving things pass through each other? | [`clearance`](#clearance) | 1.46.0 |
| How good does it look, category by category? | [`score`](#score) | 1.18.0 |
| What does somebody see who did not build it? | [`review`](#review) | 1.40.0 |

## What the page should offer

`play` reads the game's state from the first of these that exists: the expression you pass with `--state`, `__game.snapshot()`, `__game.state()`, or `render_game_to_text()`. With none of them it compares frames instead. Position is read from `x`, `y`, `z`, from `pos` or from `position`, and score from `score` or `points`, also inside a `player` object. The `game-starter` [template](Templates) has all the hooks.

## play

### A bot with a goal (recorded)

A bot is a module that exports `decide(state, ctx)`. It gets the state on every tick and answers with an action, with `done <why>`, with `fail <why>`, or with nothing. This one jumps once, checks that the jump arrived, and walks right until it has passed `x` 200:

<!-- outputs: skip (a file, tests/fixtures/pages/play-bot/bot.mjs) -->
```js
export function init(ctx) { ctx.jumped = false; }

export function decide(state, ctx) {
  if (!ctx.jumped) { ctx.jumped = true; return 'key Space 30'; }
  if (state.jumps < 1) return 'fail Space did not register';
  if (state.x > 200) return 'done reached x ' + state.x;
  if (ctx.t > 8) return 'fail never reached x 200';
  return 'key KeyD 200';
}
```

```sh
tw play play-clean/ --bot goal-bot.mjs --seconds 15 --out run1
```

```text
play: http://127.0.0.1:<port>/index.html · bot goal-bot.mjs · seed 1 · 0.538 s · 4 ticks · 3 actions · state from __game.state()
result: DONE reached x 208
wrote <work>\run1\trace.jsonl, <work>\run1\result.json
```

Actions use the grammar of `--actions`: `key KeyD 200` holds a key for 200 ms, `click 480,270` clicks. `trace.jsonl` has one line per decision and `result.json` the outcome.

### A random player (recorded)

`--monkey` presses random keys and clicks. The same `--seed` gives the same actions. The page below throws an error on the tenth jump, which nobody notices in a short try:

```sh
tw play play-throw/ --monkey --keys Space --tick 50 --seconds 25 --stuck 0 --seed 1 --out run2
```

```text
play: http://127.0.0.1:<port>/index.html · monkey · seed 1 · 1.773 s · 16 ticks · 15 actions · state from render_game_to_text()
result: CRASH uncaught exception: Error: jump buffer overflow at press 10 (tick 14)
exception:
  Error: jump buffer overflow at press 10
      at jump (http://127.0.0.1:<port>/index.html:12:35)
      at http://127.0.0.1:<port>/index.html:14:66
wrote <work>\run2\trace.jsonl, <work>\run2\result.json, <work>\run2\fail.png
```

`--keys` limits the keys it presses, `--tick` is the time between decisions in milliseconds, and `--stuck 0` switches off the check for a state that never changes. `fail.png` shows the moment of the fault.

### Walking against a wall (recorded)

A softlock is a game that still runs and still takes input while nothing moves on. The bot below holds the right arrow, and the page has a wall in the way:

```sh
tw play "play-track/?wall" --bot play-track/bot.mjs --seconds 4 --softlock 1 --out run3
```

```text
play: http://127.0.0.1:<port>/index.html?wall · bot play-track/bot.mjs · seed 1 · 1.831 s · 16 ticks · 15 actions · state from __game.state()
progress: score 0 -> 2 · first score at tick 3 (0.399 s) · softlock windows 1 (from 0.744 s)
result: SOFTLOCK frames advance and input is sent, but position and score have not changed for 1.082 s (tick 15)
wrote <work>\run3\trace.jsonl, <work>\run3\result.json, <work>\run3\fail.png
```

Every run reports softlock windows of three seconds; `--softlock S` makes one of S seconds end the run as a failure.

### The same run with slower hands (recorded)

`--delays 0,300` plays once with an instant reaction and once with 300 ms between decision and input. If both runs end alike, the difficulty may be decoration:

```sh
tw play play-hazard/ --bot play-hazard/bot.mjs --seconds 5 --delays 0,300 --out run4
```

```text
play: http://127.0.0.1:<port>/index.html · bot play-hazard/bot.mjs · seed 1 · 5.069 s · 47 ticks · 3 actions · state from __game.state()
progress: score 0 -> 2 · first score at tick 15 (1.613 s)
result: TIMEOUT ran 5 s
wrote <work>\run4\delay-0\trace.jsonl, <work>\run4\delay-0\result.json
play: http://127.0.0.1:<port>/index.html · bot play-hazard/bot.mjs · seed 1 · delay 300 ms · 1.539 s · 13 ticks · 1 actions · state from __game.state()
progress: score 0 -> 0 · score never rose
result: FAIL hit a hazard (tick 12)
wrote <work>\run4\delay-300\trace.jsonl, <work>\run4\delay-300\result.json, <work>\run4\delay-300\fail.png
difficulty: reaction delay matters: 300 ms ends fail at 1.539 s (score +0), 0 ms ends timeout at 5.069 s (score +2)
```

### How a run can end

| Status | Meaning | Exit code |
|---|---|---|
| `done` | the bot said so | 0 |
| `timeout` | the run lasted its full time | 0 |
| `fail` | the bot said so | 1 |
| `crash` | an uncaught error, or the tab died | 1 |
| `stuck` | the state (or the picture) did not change for `--stuck` seconds, no animation frame came for 2 s, or the page stopped answering | 1 |
| `softlock` | with `--softlock S`: input goes in and nothing moves for S seconds | 1 |

An uncaught error makes the exit code 1 whatever the status is. With `--delays`, a slower run that ends in `fail` is a reading and not a fault: the exit code is 1 only when the fastest run fails, or when any run crashes, gets stuck or ends in a softlock.

## feel

`feel` steps the page on a virtual clock and reads every frame, so the numbers do not depend on how fast the machine is. The example is a chase camera with a pillar that hides the player for a second:

```sh
tw feel feel-3d/ --seconds 5 --actions "wait 3000; key KeyP 50" --player "find('player')"
```

```text
feel: http://127.0.0.1:<port>/index.html · camera mode · 300 frames at 60 fps (5 s, virtual clock)
response key KeyP @3000 ms: frame 1 f / 17 ms · camera 0.05: 1 f / 17 ms, 0.5: 1 f / 17 ms
freezes: none
flashes: none
shake (units, threshold 0.01): @1967 ms 14 f (233 ms) peak 0.75 = 41.3 px at depth 6.5, 0 deg
fov: 60-74
camera hides player: 20% of frames, longest 1000 ms (@3967 ms 1000 ms)
result: FAIL camera hides the player 20% of frames (limit 2%)
```

- `response` is the time from the key press to the first change in the picture, in frames and milliseconds. On a three.js page it also gives the time until the camera has left its path by 0.05 and by 0.5 units. No change within a second fails.
- `freezes` are identical frames in the middle of motion, which is how a hit-stop shows. `flashes` fail above three in any second.
- `shake` gives each burst its length and its size, in the scene's units and in pixels.
- `camera hides player` needs `--player`. It fails above 2% of the frames, or when one stretch lasts longer than a second.

Exit code 1 here, because of the pillar. For a Canvas 2D game use `--box name=x,y,w,h` for the parts of the picture to watch and `--pixels` for the shake. `--out dir` writes every frame's numbers to `feel.json`.

## clearance

`clearance` steps the page's clock and measures, in every frame, how close moving things come to each other or how deep they overlap. Name each one with `--body`: a name in the scene, or an expression that returns the object. Every body is also measured against every other mesh.

```sh
tw clearance clearance/ --body frog --body a="find('duck-a')" --body b="find('duck-b')" --body c="find('duck-c')" --seconds 4
```

```text
clearance: http://127.0.0.1:<port>/index.html · 4 bodies, 6 other parts · 120 frames at 30 fps (clock)
  frog + a: closest 1.60 at 2.97 s
  frog + b: closest 1.60 at 1.43 s
  frog + c: closest 2.30 at 1.13 s
  a + b: OVERLAP 0.367 deep at 2.47 s, 12 frame(s) from 2.3 s, a centred at -0.02, 0.5, 2
  a + c: closest 0.300 at 2.1 s
  b + c: closest 0.300 at 2.1 s
not listed, found in the scene:
  frog + hinge: OVERLAP 0.150 deep at 1.2 s, 5 frame(s) from 1.17 s, frog centred at -0.13, 0.45, 0
  c + gate: OVERLAP 0.100 deep at 3.5 s, 16 frame(s) from 3.5 s, c centred at 0, 0.5, 2.7
largest step: frog 2.00 at 3 s · a 0.0333 at 0.07 s · b 0.0333 at 0.07 s · c 0.00 at 0 s
note: one inside the other in every frame, read as a room and not judged: frog and room, a and room, b and room, c and room
note: frog moves 2.00 in one frame at 3 s, over half its size: raise --fps, a pass between samples would not show
result: FAIL frog overlaps hinge by 0.150 at 1.2 s (not a listed pair); a overlaps b by 0.367 at 2.47 s; c overlaps gate by 0.100 at 3.5 s (not a listed pair)
```

It found three planted faults, two of them in pairs nobody had listed: the frog sinks into a hinge, and a duck passes through a gate. The page's corrected version:

```sh
tw clearance "clearance/?clean" --body frog --body a="find('duck-a')" --body b="find('duck-b')" --body c="find('duck-c')" --seconds 4
```

```text
clearance: http://127.0.0.1:<port>/index.html?clean · 4 bodies, 6 other parts · 120 frames at 30 fps (clock)
  frog + a: closest 1.60 at 3.1 s
  frog + b: closest 0.800 at 1.43 s
  frog + c: closest 2.30 at 1.33 s
  a + b: closest 0.400 at 2.3 s
  a + c: closest 0.300 at 2.1 s
  b + c: closest 1.10 at 2.1 s
largest step: frog 0.353 at 1.47 s · a 0.0333 at 0.07 s · b 0.0333 at 0.07 s · c 0.00 at 0 s
note: one inside the other in every frame, read as a room and not judged: frog and room, a and room, b and room, c and room
note: frog moves 0.353 in one frame at 1.47 s, over half its size: raise --fps, a pass between samples would not show
result: OK (at the sampled frames)
```

- An overlap fails when it is deeper than 2% of the body (`--depth` sets another limit). `--gap 0.1` also asks for that much air, and `--max-step` limits how far a body may move in one frame.
- `--allow frog+ground,water` leaves out a pair, or everything called `water`.
- It judges the frames it sampled. When a body moves more than half its size in one frame, a note says so: raise `--fps`.
- A closest distance is measured between convex hulls, so a hollow shape counts as filled and the true gap can be larger.

## score

`score` reads a scorecard that somebody filled in: ten categories from 0 to 3, judged on pictures of active play.

<!-- outputs: skip (a file you write) -->
```json
{
  "categories": {
    "art-direction": 2, "hero": 3, "obstacles": 2, "interactables": 2, "world": 2,
    "materials": 2, "lighting": 3, "vfx": 1, "ui": 2, "performance": 3
  },
  "failures": []
}
```

```sh
tw score scores.json --min premium
```

```text
tier: below-premium · mean 2.2 · 3 at 3
blocks next tier: vfx 1 < 2
blocks next tier: mean 2.2 < 2.3
no look numbers: add "look" to the card or pass --look with tw shot --metrics --json output
```

`premium` needs a 2 or better everywhere and a mean of 2.3. `showcase` needs six threes, a mean of 2.7 and performance numbers from before and after. A name in `failures` (a placeholder hero, a debug HUD, a UI that covers the play path and four more) overrides the scores. With `--look shot.json`, from `tw shot --metrics --json`, it also names scores above 2 that the picture's own numbers contradict. Exit code 1 below `--min`.

## review

Whoever built a scene is a poor judge of it. `review brief` writes two tasks for two fresh readers who have not seen the work:

```sh
tw review brief views --code site/index.html --subject "a blue knot on a round floor" --out review
```

```text
wrote <work>\review: concept.md, visual.md, review.json (round 1)
send concept.md and visual.md to two fresh read-only agents at once (a different model when you can),
put their JSON in review.json as "concept" and "visual", then run: tw review check <work>\review\review.json
```

`concept.md` gives the code and two pictures and asks for facts about the real thing first. `visual.md` gives only the four pictures (`light`, `dark`, `mid`, `final`), without the code or the subject. Both readers answer in `review.json`. Before they have answered:

```sh
tw review check review/review.json
```

```text
result: INVALID
blockers: 0  nits: 0
  concept verdict missing
  visual verdict missing
```

With both answers in, one of them naming a knot that hangs above the floor:

```text
result: FIX (round 1 of 2): fix, re-shoot, run brief --round 2
blockers: 1  nits: 1
```

The result is `OK`, `FIX`, `STOP` after the second round, or `INVALID` when an answer is missing or malformed, or when a picture or the code changed after the brief was written. Exit code 0 only for `OK`.

## A reasonable order

1. `tw check dist/` first. A page with errors is not worth playing.
2. `tw play dist/ --monkey --seconds 60 --seed 1`, and again with seeds 2 and 3.
3. A bot that finishes a level: `tw play dist/ --bot bot.mjs --delays 0,300 --softlock 2`.
4. `tw feel` with the moves that matter, then `tw clearance` for the things that move.
5. `tw shot dist/ --metrics` in active play, then `score` and `review`.

`threewright-games` keeps this as a checklist, with the evidence each line needs: [done-checklist.md](https://github.com/m4bwav/threewright/blob/main/skills/threewright-games/references/done-checklist.md).
