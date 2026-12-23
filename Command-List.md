<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

The options of `tw.mjs` 1.47.0, printed from the tool's own help.

## Usage

```text
threewright CLI (tw)  usage: node scripts/tw.mjs <command> [options]

Verify a page (file, folder with index.html, or URL); text first, images on request:
  check <page>          errors, warnings, failed requests, renderer and scene summary, runtime warnings,
                        pixel evidence (coverage, bounds, brightness of what the canvas shows)
  scene <page>          compact scene-graph tree (--depth 6 --max 80)
  check <page> --eval "<js>"   also print the value of an expression after the page settles
                        (renderer, scene and camera are bound to the main ones tw observed); an expression
                        that throws fails the check
  check <page> --strict        also fail on any console warning (three's own deprecation warnings always fail)
  check <page> --save run.json ; check <page> --against run.json   what changed since a saved run:
                        renderer and scene counts, object types, new or gone problems, changed frame region
  check <page> --cycles 5 [--cycle "<js>"]   run window.__tw.cycle() (or the js) N times and fail on
                        steady growth of geometries, textures or programs (a leak)
  check <page> --shot a.png --sheet b.png --tree   extra outputs from the same browser launch
  review brief <shots-dir> --code model.js,config.json [--subject "..."] [--out dir] [--round 1]
                        two disjoint briefs for fresh read-only verifiers: concept.md (code + light/mid shots,
                        3-5 real-world facts first, then falsify) and visual.md (only light, dark, mid, final
                        shots); review.json pins every input by sha256
  review check <review.json>   OK | FIX (round n of 2) | STOP | INVALID: schema, blockers vs nits,
                        3-5 facts, no shot or code changed since the brief; exits 1 unless OK
                        (pages defining render_game_to_text() get its text printed as game:)
  shaders <page> [--dump dir]   WebGL programs, their materials and link status; a failing
                        shader's error lines with source context; --dump writes .vert/.frag files
  perf <page> [--seconds 5] [--cpu-throttle 4]   frame time p50/p95/p99/max, frames over 33 ms,
                        draw calls and triangles per frame, geometry, texture and heap growth
                        --fly "<js using u>" moves the camera each frame (u runs 0 to 1 over the run);
                        bare --fly calls the page's window.flyThrough(u); --target-ms 16.7 fails when p95 is over
  perf <pageA> --ab <pageB> [--rounds 4] [--key p95]   A/B frame time: runs A B, B A, ... in fresh
                        browsers; per-run p95, the gap with a steady drift fitted out, a noise floor
                        (half the gap's 95% interval), and B faster, B slower or within noise;
                        more rounds see smaller gaps, 2 rounds only large ones
  perf <page> --cull-report [--strict]   instanced and batched meshes whose bounds span the scene
                        or the far plane, so frustum culling never drops them (chunk them into cells)
  audio <module.js> --export <Class> --set k=v,... [--set ...] [--seconds 1] [--rate 48000] [--wav f.wav]
                        render a DSP class (new C(sampleRate); process(buf, n, ...params)) offline in
                        Node: rms, peak, zero crossings per second, CPU ms per second of audio
  play <page|dist> [--bot bot.mjs | --monkey] [--seconds 60] [--seed 1] [--stuck 5] [--out dir]
                        closed-loop play: each tick read the state (--state "<js>", __game.snapshot(),
                        __game.state() or render_game_to_text(); a frame hash when none), the bot's
                        decide(state, ctx) or a seeded random monkey picks an action (--actions grammar),
                        tw sends it; writes trace.jsonl, result.json (done, fail, timeout, crash, stuck)
                        and fail.png at the failure tick; exits 1 on crash, stuck, fail or an exception
                        --keys KeyW,Space (monkey keys) --tick 100 (ms) --ticks N (cap, for determinism)
                        --delays 0,300 runs once per reaction delay (ms between decision and input) and
                        reads the difficulty; --softlock S fails a run whose frames advance and input is
                        sent but position and score stay put for S s (always reported, 3 s window);
                        result.json has firstScore (tick and time the score first rose)
  feel <page> [--actions "..."] [--seconds 5] [--fps 60] [--box name=x,y,w,h ...] [--player "<js>"]
                        game feel as numbers, on the virtual clock frame by frame: input to response
                        (per box or frame; camera path on three.js pages), freezes (hit-stop), flashes
                        (hold, fade, shape; FAIL over 3 in 1 s), shake bursts (camera units and px, or
                        --pixels: phase correlation on --band, for Canvas 2D), FOV range, box rise and
                        decay times with curve shape, update periods, camera-hides-player share with
                        --player (FAIL over 2% or a run over 1 s), --probe "<css>" class spans;
                        --subject-depth D for px, --out dir writes feel.json with every frame
  clearance <page> --body frog --body duck="<js>" [--seconds 5] [--fps 30] [--gap 0.1] [--allow frog+ground,water]
                        do moving things overlap? each pair of bodies, and each body against every other mesh; FAIL on
                        an overlap over --depth (2% of the body), a gap under --gap, a step over --max-step
  shot <page> --out f.png [--canvas] [--alpha]   one screenshot; prints its token cost (.jpg or .webp
                        write that format, --quality 82, e.g. for a poster image); --metrics adds
                        advisory look numbers: colour entropy, dominant colour share, edge density, contrast
                        (shot and sheet take --eval "<js>" to set a state first, e.g. scrollTo(0, 2000))
                        every shot also writes <file>.view.json (camera pose, fov, page time); --view
                        <file>.view.json reopens that exact view, so before/after and bug reports match
  sheet <page> --out f.png [--views current,front,right,top]   several angles in one image
      --views auto:N picks N views by newly seen surface (front first, ~nearest name), prints coverage %
  sheet <page> --sweep "find('knot').material.roughness=0,0.5,1"   one tile per value, current view
                        (shot and sheet take --labels: name tags on objects, legend printed as text)
  video <page> --out f.mp4|.webm|.gif|.mov --seconds 5 --fps 30 [--alpha] [--frames-dir d] [--hdr10 [--max-cll 1000,180]]
                        deterministic capture via ffmpeg (alpha: .webm or .mov, page cleared transparent;
                        --capture canvas reads the canvas alone, without HTML overlays; a page's
                        __tw.renderFrame(i, fps) or advanceTime(ms) drives the frames when defined;
                        --audio file.wav muxes a file, --audio page muxes the page's offline
                        __tw.renderAudio(seconds, sampleRate) WAV [--sample-rate 48000 --keep-wav])
  --actions "key KeyW 500; click 480,270; drag 100,100 300,120; wheel 480,270 -120; type hi; wait 500"
                        input sent before check, shot, sheet or video measures or captures
      page options: --size 960x540 --dpr 1 --gl auto|gpu|swiftshader --webgpu --wait 1000 --root dir
                    --reduced-motion --color-scheme light|dark --touch --safe-area t,r,b,l --timeout 60000 --headed
                    --cdn auto|offline|net   pinned jsDelivr/unpkg files come from node_modules or the
                                             npm cache (auto: CDN when absent, npm if the CDN fails)
Static tools (no browser):
  diff <a.png> <b.png> [--threshold 0.1] [--max 0.001] [--out d.png]   pixel comparison, PASS/FAIL
  lint <files|dirs> [--target r188] [--md] [--strict]   stale or risky three.js API use, with the
                        release that changed it and the fix (rules: kb/rules/lint-rules.json)
  look <render.png> <reference.png> [--min 70] [--sheet s.png] [--fit look.cube] [--grid 4x3]   colour-grade match
                        0-100 from OKLab statistics (brightness, tint, chroma, hue, contrast, detail);
                        camera need not match; --fit writes a .cube LUT for LUTPass and re-scores;
                        --grid flags regions too grey, dark or bright
  loopseam <frames-dir> [--max 2] [--min 0.25] [--json]   does a rendered loop close: wrap step (last to first frame) against the median step; JUMP or DUPLICATE exit 1
  explain <page> [--max-callouts 2] [--pad 0] [--rel 0] [--json]   interactive explainer: seeks every step (and variant) of
                        window.__explain, fails when a [data-readout] number differs from model(), or callouts
                        go over budget, overlap or leave the viewport
  palette <page|shot.png> [--accents 2] [--max-share 0.25] [--json]   colour lock: counts saturated hue families
                        (OKLCh --chroma 0.08 and up, over --min-share 0.003 of the frame); FAIL when more than the accent budget or when colour covers
                        the structure; structure stays grey, colour marks only the focus part and the forces
  pops <frames-dir> [--ratio 2] [--floor 0.004] [--skip a-b] [--json]   single-frame pops: a frame unlike both neighbours while they agree; POP exits 1
  score <scores.json> [--look shot.json] [--min premium|showcase]   visual scorecard: ten categories
                        0-3 from active-play shots, automatic failures, tier (below-premium, premium,
                        showcase), what blocks the next tier, and scores above 2 that the look numbers
                        (tw shot --metrics) contradict; exits 1 below --min
  size <dir|file> [--budget <kB>] [--by raw|gzip|brotli]   raw, gzip 9 and brotli 11 bytes per file and
                        in total, inline script and style bytes of HTML, embedded base64 data URIs by media type
                        (warns over half the file); exits 1 at or over the budget
                        (1 kB = 1000 bytes, gzip unless --by); warns on a packed (self-extracting) payload
  glb <file.glb|.gltf> [--strict]   model report: size, draw calls, triangles, textures in px,
                        extensions and their decoders, animations, world bounds, web-budget warnings
                        --strict exits 1 on any warning
  glb-inspect <file.glb> [--json] [--strict]   rigged character readiness: height, min Y (feet at origin?),
                        clips with duration, roles by keyword (idle walk run jump attack hit die) and missing roles,
                        root-bone travel per clip (root motion), skinned mesh count; --strict exits 1 on any warning
  kb search <words>     find knowledge-base entries (top 8, one line each)
  kb show <slug> [--section name ...]   print an entry or only some sections
  kb list [--kind topic|scenario|library|recipe|rule] ; kb index ; kb validate [--strict]
  kb note <slug> "<text>"   add a dated note to an entry
  new <template> <dir> [--force] [--no-vendor]   copy a verified starter (tw templates lists them);
                        site templates vendor their CDN modules unless --no-vendor
  pack <page|dir> [--out one.html] [--max-kb 800] [--no-check]   one self-contained HTML: module scripts
                        bundled to a minified IIFE (rolldown or esbuild from the project; --bundler-dir),
                        import map resolved offline like vendor, local CSS inlined; then opened from its
                        file:// URL, where it must show content with no failed requests
  vendor <dir|page.html> [--offline] [--dry-run]   copy the pinned CDN modules the page imports
                        (and their own imports) into vendor/ and point the import map at them
  templates             list starters and where each was verified
  versions [--check]    latest npm versions vs the knowledge base and templates
  deprecations [--src node_modules/three] [--all]   @deprecated markers no lint rule covers yet
  doctor                node, chrome, ffmpeg, npm, CDN reach, WebGL and WebGPU in headless Chrome
Global: --json for machine output; an option tw does not know is an error (exit 2). Image costs use Claude's 28 px patches (TW_IMAGE_TIER=standard
for models before Claude 4.7).
```
