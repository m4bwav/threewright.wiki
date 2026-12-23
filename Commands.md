Every output on this page is filled from the threewright 1.47.0 tag-archive verification on Windows, with `tw` standing for `node <plugin>/scripts/tw.mjs`. Paths of the scratch folder are shown as `<work>`, the local server's port as `<port>`, and numbers that change from run to run with timing as `<n>`, `<h>`, `<s>` and the like. Sections marked "recorded" keep their timings, which will differ on your machine. The verification program is `ai-docs/notes/2026-12-23-wiki-verify.py` in the repository.

Add `--json` to any command for machine-readable output. An option that `tw` does not know is an error (since 1.47.0), so a typing error cannot switch a check off without a word:

```sh
tw size site/ --bugdet 300
```

```text
[stderr] tw size: unknown option --bugdet; did you mean --budget?
[exit 2]
```

## The command list

`tw --help` prints every command with its options; that text has [its own page](Command-List). By job:

| Job | Commands | Where |
|---|---|---|
| Does the page work? | `check`, `scene`, `shaders` | below |
| What does it look like? | `shot`, `sheet`, `diff`, `look`, `palette` | below |
| Is it fast and small enough? | `perf`, `size`, `pack` | below |
| Does an explainer show the right numbers? | `explain` | below |
| Is the code current? | `lint`, `deprecations`, `versions` | below |
| Is the model fit for the web? | `glb`, `glb-inspect` | below |
| Does the game hold up? | `play`, `feel`, `clearance`, `score`, `review` | [Testing a game](Testing-a-Game) |
| Record it | `video`, `loopseam`, `pops`, `audio` | [Videos and loops](Videos-and-Loops) |
| Start, look things up, set up | `new`, `templates`, `vendor`, `kb`, `doctor` | below |

## Verify a page

A page is a file, a folder with an `index.html`, or a URL. Local pages are served from 127.0.0.1 (Chrome blocks module imports from `file://`), and a local path may carry a query string or hash (`tw check "page/?model=x.glb"`).

### check

```sh
tw check site/
```

On the `html-importmap` starter (`tw new html-importmap site`) it prints:

```text
page: http://127.0.0.1:<port>/index.html
three: r188 · scenes 2 · render calls <n>
renderer: WebGLRenderer canvas 960x540 dpr 1 · draw calls 3 · tris 15424 · geometries 3 · textures 5 · programs 5 · output srgb · toneMapping ACESFilmic · shadows PCF
gpu: ANGLE (NVIDIA, NVIDIA GeForce RTX 5060 Ti (0x00002D04) Direct3D11 vs_5_0 ps_5_0, D3D11)
cdn: 4 file(s) served locally (three@0.188.0 from cache)
scene: Mesh 2, Scene 1, DirectionalLight 1
  meshes 2 · lights 1 · verts 4091 · tris 7744 · materials 2 · textures 0 · environment true · background #1b1d22
bounds: center 0,0.92,0 size 6,2.28,6
camera: PerspectiveCamera pos 3,2.2,4 fov 45 near 0.1 far 100 aspect 1.78
pixels: 46% differ from the background #1b1d22 · bbox x 0.06-0.94 y 0.21-1 · mean luma 0.46 · <n> colours
result: OK (no exceptions, errors, failed requests, three deprecations or scene warnings)
```

Line by line: `three` is the release tw detected, with how many scenes and `render()` calls it saw. `renderer` gives the main renderer's numbers for the last frame. `cdn` says the pinned jsDelivr or unpkg files were served from `node_modules` or the tw cache. `scene` and `bounds` describe the main scene: the one rendered in most frames, never an environment scene when anything else exists. `pixels` is what the canvas shows, measured against its background colour. `result` is OK or PROBLEMS FOUND. The scene count is 2 here because the starter bakes a `RoomEnvironment`. Exit code 0 on OK, 1 otherwise. What makes it fail is on [Errors and edge cases](Errors-and-Edge-Cases#what-tw-check-reports).

Page options shared by the browser commands: `--size 960x540 --dpr 1 --gl auto|gpu|swiftshader --webgpu --wait 1000 --root dir --reduced-motion --color-scheme light|dark --touch --safe-area t,r,b,l --timeout 60000 --headed --cdn auto|offline|net`. `--touch` (1.25.0) makes Chrome a touch device, so a page that shows its thumb controls only on phones shows them; `--safe-area 47,0,34,0`, together with `--touch`, adds the edges a phone keeps for its notch and home bar.

### check --eval

`--eval` prints the value of one expression after the page settles. `renderer`, `scene` and `camera` are bound to the main ones tw observed, so this works on pages that keep them in module scope:

```sh
tw check site/ --eval "renderer.info.render.calls > 0"
```

The output is the same as above with one line added before `result`:

```text
eval: true
```

```sh
tw check site/ --eval "scene.getObjectByName('knot').material.color.getHexString()"
```

```text
eval: "3fa7ff"
```

Join steps with commas: `"(__tw.setProgress(1), hide())"`. A list of statements with `;` runs as well, but then `scene`, `camera`, `renderer` and `find` are only there if the page itself made them global.

The value is printed and not judged: `false` still ends in `result: OK`. An expression that throws fails the check (since 1.47.0; before that it passed, and a name the scene does not have could print nothing at all):

```sh
tw check site/ --eval "find('nobody').material"
```

```text
CHECK (1):
  --eval failed: TypeError: Cannot read properties of undefined (reading 'material')
result: PROBLEMS FOUND
```

So a claim can be made part of the check: `--eval "score > 0 || (() => { throw new Error('no score') })()"`.

### check --save and --against

```sh
tw check site/ --save before.json
tw check site/ --against before.json
```

The first run adds `saved before.json`; the second compares renderer and scene counts, object types, problems and the changed frame region:

```text
against before.json (<time>): no changes
```

The starter animates, so two runs of the unchanged page can also differ by a few percent of the frame, and the line then names the changed region. A static page always prints `no changes`.

### check --actions

`--actions` sends input before the page is judged. The test page keeps a list of the events it received, which `--eval` prints:

```sh
tw check input/ --actions "key KeyW 50; click 100,80; wheel 240,135 120" --eval "__events"
```

The line before `result`:

```text
eval: ["down KeyW","up KeyW","pointerdown 100,80","wheel 1"]
```

The verbs are `key KeyW 500` (hold for 500 ms), `click 480,270`, `drag 100,100 300,120`, `move 300,120`, `wheel 480,270 -120`, `type hi` and `wait 500`; with `--touch` also `tap`, `swipe`, `pinch` and `rotate WxH`. `shot`, `sheet`, `video`, `feel` and `clearance` take the same option. A page that defines `render_game_to_text()` gets its text printed as `game:`.

### check --cycles

Three.js frees nothing by itself: a scene that is built again and again without `dispose()` fills the graphics memory. `--cycles 4` runs the page's `window.__tw.cycle()` four times and compares the counts:

```sh
tw check input/ --cycles 4
```

```text
cycles 4: geometries 1>1>1>1>1 · textures 1>1>1>1>1 · programs 1>1>1>1>1 · heapMB 6>6.9>5.8>6.4>6.8
result: OK (no exceptions, errors, failed requests, three deprecations or scene warnings)
```

The same page with a cycle that adds a mesh each time and never disposes of it:

```sh
tw check input/ --cycles 4 --cycle "scene.add(new (find('box').constructor)(find('box').geometry.clone(), find('box').material))"
```

```text
cycles 4: geometries 1>2>3>4>5 · textures 1>1>1>1>1 · programs 1>1>1>1>1 · heapMB 6>6.4>6.8>5.6>6.1
CHECK (1):
  geometries grow by about 1 per cycle (1 -> 2 -> 3 -> 4 -> 5): something is created each cycle and never disposed
result: PROBLEMS FOUND
```

Exit code 1 on steady growth of geometries, textures or programs.

Other `check` options: `--strict` also fails on any console warning (three's own deprecation warnings always fail), and `--shot a.png --sheet b.png --tree` makes extra outputs in the same browser launch.

### scene

```sh
tw scene site/
```

```text
Scene
  DirectionalLight · pos 4,6,3 · intensity 2 #ffffff shadow
  Mesh "knot" · pos 0,0.9,0 · TorusKnotGeometry v4025 · MeshStandardMaterial #3fa7ff
  Mesh "ground" · CircleGeometry v66 · MeshStandardMaterial #3a3d45
```

`--depth 6 --max 80` limit the tree; long runs of similar siblings are collapsed.

### shot and sheet

```sh
tw shot site/ --out shot.png
```

```text
view: PerspectiveCamera pos 3,2.2,4 quat -0.1548,0.312,0.0516,0.936 fov 45 t 2799ms
wrote shot.png (960x540, 700 image tokens)
pixels: 46% differ from the background #1b1d22 · bbox x 0.06-0.94 y 0.21-1 · mean luma 0.47 · <n> colours
```

`--canvas` captures the canvas alone, `--alpha` keeps transparency, `.jpg` or `.webp` write that format (`--quality 82`) for a poster, and `--eval "<js>"` sets a state first (`scrollTo(0, 2000)`).

Every shot also writes `shot.png.view.json` with the camera's place (1.14.0). `--view` opens exactly that view again, on a changed page too, so a before and after can be compared:

```sh
tw shot site/ --view shot.png.view.json --out again.png
```

```text
view: PerspectiveCamera pos 3,2.2,4 quat -0.1548,0.312,0.0516,0.936 fov 45 t 3783ms
wrote again.png (960x540, 700 image tokens)
pixels: 45% differ from the background #1b1d22 · bbox x 0.06-0.94 y 0.22-1 · mean luma 0.46 · <n> colours
```

`--metrics` (1.11.0) adds four numbers about the picture. They are hints and never a failure:

```sh
tw shot site/ --out metrics.png --metrics
```

```text
view: PerspectiveCamera pos 3,2.2,4 quat -0.1548,0.312,0.0516,0.936 fov 45 t 3300ms
wrote metrics.png (960x540, 700 image tokens)
pixels: 45% differ from the background #1b1d22 · bbox x 0.06-0.94 y 0.23-1 · mean luma 0.46 · <n> colours
look: entropy=1.8 bits dominant=0.545 edges=0.009 contrast=110 (advisory)
low: colour entropy 1.8 bits < 3 (few colours)
low: edge density 0.009 < 0.04 (little detail)
```

A sheet puts several angles (`--views current,front,right,top`) in one image:

```sh
tw sheet site/ --out sheet.png
```

```text
wrote sheet.png (960x540, 700 image tokens)
```

`--views auto:3` (1.24.0) picks the three angles that show the most of the surface, and says how much:

```sh
tw sheet site/ --views auto:3 --out auto.png
```

```text
wrote auto.png (960x540, 700 image tokens)
coverage: front 7.8%, ~top 86.9%, ~left 93.8% of reachable surface (fixed front,right,top 90.5%)
```

`--sweep "find('knot').material.roughness=0,0.5,1"` makes one tile per value from the current view and puts the old value back afterwards; `--labels` (on `shot` too) draws name tags on objects and prints the legend as text.

### diff

```sh
tw diff shot.png shot.png
```

```text
0 pixel(s) differ (0.000%, budget 0.100%) · largest channel change 0 · PASS
```

`--threshold 0.1` is the per-channel tolerance, `--max 0.001` the share of pixels allowed to differ, `--out d.png` writes the difference. Exit code 1 on FAIL.

### perf

```sh
tw perf site/ --seconds 2
```

```text
perf 2s (headless, uncalibrated): <n> frames · <fps> fps
frame ms: <timings>
per frame: draw calls 3 · triangles 15424
memory: geometries 3 -> 3 · textures 5 -> 5 · JS heap <mb> -> <mb>
```

The frame times are left out here because they change every run. Headless Chrome ran at a 60 fps vsync cap on the test machine, so fps says little: read p95, p99 and max. `--cpu-throttle 4` slows the CPU, `--target-ms 16.7` fails when p95 is above that, and `--fly "<js using u>"` moves the camera during the run (1.3.0).

### perf --ab (recorded)

Is a change faster, or is it noise? `--ab` (1.44.0) runs both pages in turn, each time in a fresh browser: A B, B A, and so on. Here `slow/` does 25 ms of extra work in every frame:

```sh
tw perf fast/ --ab slow/ --seconds 2
```

```text
perf A/B 4 round(s), runs ABBAABBA (headless, uncalibrated), frame ms p95 per run:
  A fast/: 18.1 18.1 18 18.2 · median 18.1
  B slow/: 35.9 36.2 35.8 35.7 · median 35.85
B - A: +17.8 ms (drift taken out) · noise floor 0.31 ms · drift -0.02 ms a run
verdict: B slower
```

A page against itself:

```sh
tw perf fast/ --ab fast/ --seconds 2
```

```text
perf A/B 4 round(s), runs ABBAABBA (headless, uncalibrated), frame ms p95 per run:
  A fast/: 18.1 18.1 18.2 18.3 · median 18.15
  B fast/: 18.1 18.1 18.1 18.1 · median 18.1
B - A: -0.08 ms (drift taken out) · noise floor 0.11 ms · drift +0.02 ms a run
verdict: within noise
no gap larger than the noise floor was seen; to look for a smaller one, add rounds or let the machine settle
```

The noise floor is half the 95% confidence interval of the gap (since 1.46.1; before that, two or three rounds could name a winner between identical pages). More rounds (`--rounds 8`) find smaller gaps. Two rounds only show large ones.

### perf --cull-report

An `InstancedMesh` is drawn whole or not at all. When its instances are spread over the whole world, the camera always sees a corner of it and nothing is ever skipped. The test page has one such mesh and one that is fine:

```sh
tw perf cull-instanced/ --seconds 1 --cull-report
```

```text
scene radius 3635.71, camera far 10000
FAIL InstancedMesh "props-citywide" 10000 instances, radius 3591.27: never culled (bounds radius 3591 is over half the scene radius 3636); split it into spatial cells, hide small props past a size-based distance, give big shadow casters shadow-only proxies
ok   InstancedMesh "props-plaza" 200 instances, radius 7.93
1 never-culled mesh(es)
```

`--strict` makes the exit code 1 (1.20.0).

### video

```sh
tw video site/ --out turn.mp4 --seconds 1 --fps 10
```

```text
wrote <work>\turn.mp4 · 10 frames at 10 fps (1s) · 31 KB · driver virtual clock · took <s>
```

Formats, transparent backgrounds, sound, HDR and the checks for finished frames are on [Videos and loops](Videos-and-Loops).

### shaders

```sh
tw shaders bad-shader/
```

On the repository's `tests/fixtures/pages/bad-shader` page, whose fragment shader uses an undeclared `glowColour`:

```text
programs 2 (WebGL) · 1 FAILED
  #0 MeshNormalMaterial "ok" · linked · used by MeshNormalMaterial "ok" · vertex 521 lines, fragment 289 lines
  #1 ShaderMaterial "glow" · FAILED · used by ShaderMaterial "glow" · vertex 69 lines, fragment 57 lines
FAILED #1 ShaderMaterial "glow":
  program: Fragment shader is not compiled.
  fragment:
    line 57: 'glowColour' : undeclared identifier; 'constructor' : not enough data provided for construction
        54 | 	return dot( weights, rgb );
        55 | }
        56 | 
    >   57 | void main() { gl_FragColor = vec4(glowColour, 1.0); }
[exit 1]
```

`--dump dir` writes each program's `.vert` and `.frag`. It lists WebGL programs only; WebGPU WGSL errors show up in `tw check`.

### explain

An interactive explainer shows numbers that a model computes. `explain` (1.41.0) goes through every step of `window.__explain`, compares each number on the page with the model, and looks at the callouts:

```sh
tw explain explain-clean/
```

```text
explain: 3 snapshots (3 steps x 1 variants), 3 readouts
result: OK
```

On a page with three planted faults (a number typed by hand, two callouts on top of each other, one callout too many):

```sh
tw explain explain-drift/
```

```text
explain: 3 snapshots (3 steps x 1 variants), 3 readouts
  step 1: 3 callouts visible, budget 2
  step 1: callouts pivot and note overlap (656 px2)
  step 2: readout period shows "2.01 s", model 2.837006706885775
result: FAIL
```

What a page has to offer is in [explainers.md](https://github.com/m4bwav/threewright/blob/main/skills/threewright-docs/references/explainers.md). Exit code 1 on a finding.

### look

How close is the colour of a render to a reference picture? `look` compares brightness, tint, chroma, hue, contrast and detail, so the camera does not have to match. The reference here is the starter with a warm floor and background:

```sh
tw look shot.png warm.png --fit warm.cube --sheet look.png
```

```text
look score 18.8/100 · penalties: brightness 21.4 · tint 38.7 · chroma 15.8 · hue 11.6 · contrast 12.7 · detail 0
fitted LUT warm.cube (33^3): score after 39.9/100
wrote look.png (reference | render | render with LUT)
```

`--fit` writes a colour table for three's `LUTPass` and says what the score would be with it. `--min 70` fails below a score. One number can hide a single wrong corner, so `--grid` (1.27.0) judges parts of the picture:

```sh
tw look shot.png warm.png --grid 3x2
```

```text
look score 18.8/100 · penalties: brightness 21.4 · tint 38.7 · chroma 15.8 · hue 11.6 · contrast 12.7 · detail 0
grid 3x2 (dL = render minus reference lightness): r1c1 too grey dL -0.012 chroma x0.44 · r1c3 too grey dL -0.012 chroma x0.44 · r2c1 too grey+too dark dL -0.133 chroma x0.27 · r2c2 too grey+too dark dL -0.18 chroma x0.27 · r2c3 too grey+too dark dL -0.136 chroma x0.27
```

### palette

In a technical picture, colour should mark the one thing to look at. `palette` (1.42.0) counts the groups of strong colours in a page or a picture:

```sh
tw palette colour-heldout-locked/
```

```text
palette: 1 saturated hue families (budget 2), saturated 1.3% of the frame (max 25%)
  #cb572d hue 37.9 share 1.1%
result: OK
```

```sh
tw palette colour-heldout-rainbow/
```

```text
palette: 6 saturated hue families (budget 2), saturated 14.9% of the frame (max 25%)
  #d44949 hue 22.5 share 4.8%
  #315ed1 hue 263.6 share 3.9%
  #3fa169 hue 155.8 share 3.6%
  #8e4db7 hue 312.3 share 1.1%
  #278ea9 hue 219.8 share 0.9%
  #c99f2d hue 87.5 share 0.5%
  6 accent families, budget 2: keep structure grey, colour only the focus part and the forces
result: FAIL
```

`--accents 2` and `--max-share 0.25` are the limits it uses. Exit code 1 on `FAIL`. A page drawn from a brand's own colours needs other limits, or does not need this check.

## Static tools

### lint

```sh
tw lint old/
```

On an r150-era page (`old/index.html`):

```html
<!doctype html>
<script src="https://unpkg.com/three@0.150.0/build/three.min.js"></script>
<script src="https://unpkg.com/three@0.150.0/examples/js/controls/OrbitControls.js"></script>
<script>
  const renderer = new THREE.WebGLRenderer();
  renderer.physicallyCorrectLights = true;
  const controls = new THREE.OrbitControls(camera, renderer.domElement);
  const box = new THREE.BoxBufferGeometry(1, 1, 1);
</script>
```

it prints:

```text
three r150 (pinned URL) · 1 file(s)
old\index.html:2:46 warn umd-build: the UMD builds build/three.js and build/three.min.js were deprecated in r150 and removed in r161 (the cdnjs package "three.js" ships the same UMD files under a different path)
    fix: load the ES module build through an import map ("three": ".../build/three.module.js") or a bundler
old\index.html:3:46 error examples-js: examples/js (global-script addons) was removed in r148
    fix: import addons as modules from three/addons/... (examples/jsm)
old\index.html:6:12 warn physically-correct-lights: physicallyCorrectLights is gone (renamed useLegacyLights in r150); physically based light units are the only mode now
    fix: delete the line and retune light intensities (candela, lux) if the scene looks too dark
old\index.html:7:20 error global-three-addon: addons are not on the THREE namespace; the global-script versions were removed in r148
    fix: import { OrbitControls } from 'three/addons/controls/OrbitControls.js' and call new OrbitControls(...)
old\index.html:8:25 warn buffer-geometry-aliases: the *BufferGeometry aliases (BoxBufferGeometry and so on) were deprecated in r144 and removed in r154
    fix: use BoxGeometry, SphereGeometry and so on (they are BufferGeometry)
2 error(s), 3 warning(s)
[exit 1]
```

Each finding names the rule, the release that changed the API and the fix. The first line is the release lint assumed: here read from the pinned URL; otherwise `--target r186`. Exit code 1 when there is an error; `--strict` also fails on warnings. `--md` also lints the code fences of markdown files found in a folder; a markdown file named on the command line is always linted.

Rules with severity `info` are notes. The 0.6.6 note `composer-without-aa` fires on an `EffectComposer` with no multisampled target and no AA pass (`post/bloom.js`):

```js
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
composer.addPass(new OutputPass());
```

```text
three r188 (latest known (r188)) · 1 file(s)
post\bloom.js:5:18 info composer-without-aa: antialias: true only multisamples the canvas; three.js's EffectComposer renders into its own render targets, created without samples, so edges come out aliased (and alphaToCoverage does nothing) unless the composer gets a multisampled target or an AA pass
    fix: new EffectComposer(renderer, new WebGLRenderTarget(w, h, { type: HalfFloatType, samples: 4 })), or add SMAAPass or FXAAPass before OutputPass
0 error(s), 0 warning(s), 1 note(s)
[exit 0]
```

A note does not change the exit code. Give the composer a multisampled target and the note goes:

```js
import { WebGLRenderTarget, HalfFloatType } from 'three';

const target = new WebGLRenderTarget(innerWidth, innerHeight, { type: HalfFloatType, samples: 4 });
const composer = new EffectComposer(renderer, target);
```

```text
three r188 (latest known (r188)) · 1 file(s)
0 error(s), 0 warning(s)
[exit 0]
```

The 0.6.5 note `typed-buffer-attribute-copies` (`wave/wave.js`):

```js
function makeWave(count) {
  const positions = new Float32Array(count * 3);
  const geometry = new BufferGeometry();
  geometry.setAttribute('position', new Float32BufferAttribute(positions, 3));
  for (let i = 0; i < count; i++) positions[i * 3 + 1] = Math.sin(i);
  return geometry;
}
```

```text
three r188 (latest known (r188)) · 1 file(s)
wave\wave.js:6:37 info typed-buffer-attribute-copies: this typed BufferAttribute was given an array that is written again later, but the typed subclasses copy the array they are given (new Float32Array(array)), so those writes never reach the GPU, silently
    fix: for data you update later, write into the attribute's own array (const a = attr.array) or use new BufferAttribute(typedArray, itemSize), which keeps it
0 error(s), 0 warning(s), 1 note(s)
[exit 0]
```

### glb

```sh
tw glb forest.glb
```

On a model with one tree mesh placed by 150 plain nodes:

```text
forest.glb · 8 KB (JSON 8 KB, binary 1 KB) · glTF 2.0 · wiki-verify
scenes 1 · nodes 150 · meshes 1 (1 primitives, 150 draw calls) · vertices 450 · triangles 150
materials 1 (opaque 1) · textures 0 · images 0
bounds: size 29 x 2 x 18 · center 14.5, 1, 9
warnings (1):
  149 nodes repeat a mesh another node already draws: instance them (gltf-transform instance, gltfpack -mi, or Blender's glTF export with GPU instances)
[exit 0]
```

From 0.6.6, draw calls are counted per node that draws a mesh, and 50 or more nodes that repeat a mesh get the warning. The same 150 trees as one `EXT_mesh_gpu_instancing` node:

```sh
tw glb forest-instanced.glb
```

```text
forest-instanced.glb · 3 KB (JSON 1 KB, binary 2 KB) · glTF 2.0 · wiki-verify
extensions: EXT_mesh_gpu_instancing
scenes 1 · nodes 1 · meshes 1 (1 primitives, 1 draw calls) · vertices 450 · triangles 150
materials 1 (opaque 1) · textures 0 · images 0
bounds: size 1 x 2 x 0 · center 0.5, 1, 0
[exit 0]
```

A double-sided card with `alphaMode` BLEND and a 1000 x 750 texture gets the two other 0.6.6 warnings:

```sh
tw glb cards.glb
```

```text
cards.glb · 4 KB (JSON 1 KB, binary 3 KB) · glTF 2.0 · wiki-verify
scenes 1 · nodes 1 · meshes 1 (1 primitives, 1 draw calls) · vertices 3 · triangles 1
materials 1 (blend 1, double-sided 1) · textures 1 · images 1 (png 1; 3 KB; largest 1000 px)
bounds: size 1 x 2 x 0 · center 0.5, 1, 0
warnings (2):
  1 material(s) are alphaMode BLEND and double-sided: if they are leaf, grass, fence or hair cards, use MASK (alphaTest, or alphaToCoverage with MSAA); blended cards sort per object and swap order as the camera moves
  1 texture(s) with a side that is not a multiple of 4: KTX2 encoding needs multiples of 4, and powers of two (512, 1024, 2048) suit mipmaps and compression best
[exit 0]
```

The exit code is 0 with warnings. `--strict` makes it 1 when there is any warning (`tw --help` does not list `--strict` for `glb`; it is in `scripts/lib/glb.mjs`):

```sh
tw glb cards.glb --strict
```

```text
cards.glb · 4 KB (JSON 1 KB, binary 3 KB) · glTF 2.0 · wiki-verify
scenes 1 · nodes 1 · meshes 1 (1 primitives, 1 draw calls) · vertices 3 · triangles 1
materials 1 (blend 1, double-sided 1) · textures 1 · images 1 (png 1; 3 KB; largest 1000 px)
bounds: size 1 x 2 x 0 · center 0.5, 1, 0
warnings (2):
  1 material(s) are alphaMode BLEND and double-sided: if they are leaf, grass, fence or hair cards, use MASK (alphaTest, or alphaToCoverage with MSAA); blended cards sort per object and swap order as the camera moves
  1 texture(s) with a side that is not a multiple of 4: KTX2 encoding needs multiples of 4, and powers of two (512, 1024, 2048) suit mipmaps and compression best
[exit 1]
```

`--json` gives the full report:

```sh
tw glb forest-instanced.glb --json
```

```text
{
  "file": "forest-instanced.glb",
  "bytes": 2792,
  "jsonBytes": 892,
  "binBytes": 1872,
  "glb": true,
  "version": "2.0",
  "generator": "wiki-verify",
  "extensionsUsed": [
    "EXT_mesh_gpu_instancing"
  ],
  "extensionsRequired": [],
  "needs": [],
  "scenes": 1,
  "nodes": 1,
  "meshes": 1,
  "primitives": 1,
  "drawCalls": 1,
  "vertices": 450,
  "triangles": 150,
  "geometryBytes": 72,
  "materials": 1,
  "alphaModes": {
    "OPAQUE": 1
  },
  "doubleSided": 0,
  "unlit": 0,
  "textures": 0,
  "images": 0,
  "imageBytes": 0,
  "imageTypes": {},
  "largestImage": null,
  "animations": [],
  "skins": [],
  "morphTargets": 0,
  "cameras": 0,
  "lights": 0,
  "variants": [],
  "bounds": {
    "size": [
      1,
      2,
      0
    ],
    "center": [
      0.5,
      1,
      0
    ]
  },
  "warn": []
}
```

Other warnings `glb` gives (from `scripts/lib/glb.mjs`): required extensions GLTFLoader does not handle, files over 5 MB and over 10 MB, over 500k and over 2M triangles, over 200 draw calls, textures over 2048 px, more than 32 MB of uncompressed texture memory without KTX2, primitives without normals, a model over 100 units or under 0.01 units across, and missing external images or `.bin` buffers. `needs:` lines name the decoder an extension needs.

### glb-inspect

`glb` asks whether a model is light enough. `glb-inspect` (1.23.0) asks whether a character can be driven by code: does it stand on its feet, which clips does it have, and does a clip carry the body away by itself?

```sh
tw glb-inspect walker.glb
```

```text
walker.glb
height 1  min [0, 0.5, 0]  max [0.2, 1.5, 0]  grounded: no  (bounds are the bind pose, before skinning)
skinned meshes 1  skins 1  clips 2
  clip Walk  1s  root Hips travel 1.2 net [0, 0, 1.2]  ROOT MOTION
  clip Armature|Idle  1s  root Hips travel 0 net [0, 0, 0]  in place
roles: walk=Walk  idle=Armature|Idle
missing roles: run, jump, attack, hit, die
warning: pivot not at the feet: min Y 0.500 (height 1.000); offset by -minY on load
warning: clip "Walk" moves the root 1.2 (> 10% of height): strip root translation so code moves the character
warning: no run clip: needs a fallback
```

`--strict` exits 1 on any warning.

### size

```sh
tw size site/ --budget 300
```

```text
size: <work>/site · 1 file(s)
  raw 3,399 · gzip 1,448 · brotli 1,159  index.html (inline script 2,892, style 123)
total: raw 3,399 · gzip 1,448 · brotli 1,159 bytes
warning: code from other hosts is not counted: cdn.jsdelivr.net (2 address(es) in index.html). A visitor downloads it too: to measure the whole page, run tw vendor on a copy or tw pack first.
budget: 300 kB by gzip: OK (1,448 of 300,000 bytes, without the code from other hosts)
```

A kB is 1,000 bytes. Without `--by raw` or `--by brotli` the budget counts gzip, and exit code 1 means at or over it. The warning (since 1.46.1) says what is not in the number: this page loads three.js from a CDN, which the visitor downloads too. For a true total, look at a folder after `tw vendor`, or at a packed page.

### pack

`pack` (1.26.0) turns a page with an import map into one HTML file that opens by double-click. It needs `rolldown` or `esbuild` from your project, or from `--bundler-dir`:

```sh
tw pack site/ --out one.html
```

```text
packed 1 module script(s) with rolldown in 133 ms -> <work>\one.html
size: 578,871 bytes, 140,785 gzip
file check: 46.1% content pixels, 0 failed request(s), 0 error(s)
result: OK
```

It opens the result from its `file://` address, where the page has to draw something without a failed request. `--max-kb 800` fails above a size. The packed page with three.js inside, measured:

```sh
tw size one.html
```

```text
size: <work>/one.html · 1 file(s)
  raw 578,871 · gzip 140,785 · brotli 115,686  one.html (inline script 578,413, style 123)
total: raw 578,871 · gzip 140,785 · brotli 115,686 bytes
```

### kb

```sh
tw kb search "transparency sorting"
```

```text
transparency-and-blending  (topic)  Pick the transparency by its cause (coverage, transmission, glow) before touching transparent: alphaTest, alphaHash, alphaToCoverage, transmission, additive blending, and the sorting traps.
spark  (library)  The most capable three.js Gaussian-splat engine, with streaming LoD and a GPU virtual memory pool; WebGL2 only in official releases, versus three's native WebGPU splat renderer.
splat-scenes  (scenario)  Split by scene size: three's native WebGPU splat renderer (r186+) for small to medium scenes, Spark on WebGL2 for large or streamed ones; KHR_gaussian_splatting is ratified.
gaussian-splats  (topic)  The native three.js splat renderer versus Spark, splat file formats, and which one to reach for by scene size.
renderer-choice  (topic)  Which renderer to default to per scenario in r188, why, and what breaks if you pick the wrong one.
gpu-compute-particles  (recipe)  TSL compute particles in storage buffers, size, opacity and colour over lifetime from a 64x1 curve texture, one instanced sprite draw; also runs on the WebGL2 fallback.
post-processing  (topic)  EffectComposer for WebGLRenderer versus RenderPipeline and TSL display nodes for WebGPURenderer, and why they never mix.
games  (scenario)  Plain three.js plus Rapier is the default game stack; a fixed-timestep loop, an action-map input layer, and headless hooks that let a test step the game deterministically.
```

```sh
tw kb show models-for-the-web --section Budgets
```

```text
# 3D models for the web (topics/models-for-the-web.md; current, >=r180)

## Budgets
Guidance for one model on a page, not a spec (whole-scene numbers are in `performance`):

| Target | Triangles | Draw calls | Textures | File |
|---|---|---|---|---|
| Phone, one hero model | 50k to 100k | under 10 | 1024 to 2048 px, KTX2 | 2 to 5 MB |
| Desktop product viewer | 100k to 300k | under 20 | 2048 px (4096 only for a true hero), KTX2 | 5 to 10 MB |
| Game prop in a kit | 500 to 5k | 1 (shared material) | atlas or trim sheet | under 500 KB |

polywright's `web-threejs` check target warns above 150k triangles, 2048 px images and 10 MB.
```

```sh
tw kb list --kind rule
```

```text
current-vs-legacy  (rule)  What counts as current in r188, what is the WebGL path (current, feature-light), what is legacy, and the release each old pattern changed in, for porting and for reading old code.
verification-ladder  (rule)  Prove a three.js page works with the cheapest evidence first; lint, console and scene text, model report, then one small image, and what each rung costs in tokens.
when-3d-is-justified  (rule)  Build a 3D chart only for data with three real axes or real geometry, always rotatable, always paired with an exact-value view; hand decorative 3D back to 2D.
```

`kb index` regenerates `kb/INDEX.md` and `kb/index.json`, `kb validate [--strict]` checks every entry against `kb/SCHEMA.md`, and `kb note <slug> "<text>"` adds a dated note. More on [The knowledge base](Knowledge-Base).

### new, templates and vendor

```sh
tw new html-importmap site
```

```text
copied html-importmap to <work>\site
  next: serve the folder with any static server (module imports do not load from file://)
  next: node <plugin>/scripts/tw.mjs check site
```

`--force` writes into a folder that is not empty; templates marked `"vendor": true` (product-viewer, scroll-hero) are vendored unless `--no-vendor`. `tw templates` lists the starters: see [Templates](Templates).

```sh
tw vendor site/ --dry-run
```

```text
<work>\site\index.html: 4 file(s), 2170 KB (dry run, nothing written)
  three -> ./vendor/three@0.188.0/build/three.module.js
  three/addons/ -> ./vendor/three@0.188.0/examples/jsm/
```

Without `--dry-run` it copies those pinned CDN modules, their own imports and the files they fetch by `new URL(..., import.meta.url)` (the Draco and KTX2 decoders since r186) into `vendor/`, and rewrites the import map. The bytes come from `node_modules`, the tw cache or `npm pack`, never the CDN.

### deprecations and versions

With three installed in `dev/` (`npm ci` there):

```sh
tw deprecations
```

```text
three 0.188.0: 79 deprecation marker(s), 69 covered by lint rules, 10 skipped on purpose, 0 pending
```

```sh
tw versions --check
```

On 2026-12-23 it printed (the list changes as packages release):

```text
@deck.gl/core                  latest 9.4.3        BEHIND  (9.4.2 in 1 place)  also: beta 10.0.0-rc.2
@iwsdk/core                    latest 1.3.0        BEHIND  (1.2.0 in 1 place)
@pixiv/three-vrm               latest 3.7.0        BEHIND  (3.6.1 in 1 place)
@vitejs/plugin-react           latest 6.4.0        BEHIND  (6.3.1 in 1 place)
plotly.js                      latest 4.4.0        BEHIND  (4.3.1 in 1 place)
vite                           latest 8.4.5        BEHIND  (8.4.4 in 2 places)
@dimforge/rapier3d-compat      latest 0.21.0       ok  (0.21.0 in 1 place)
@gltf-transform/cli            latest 4.5.1        ok  (4.5.1 in 1 place)
@google/model-viewer           latest 4.4.0        ok  (4.4.0 in 1 place)
@needle-tools/engine           latest 5.1.16       ok  (5.1.16 in 1 place)
@react-three/a11y              latest 3.0.0        ok  (3.0.0 in 1 place)
@react-three/drei              latest 10.7.9       ok  (10.7.9 in 2 places)  also: alpha 11.0.0-alpha.8
@react-three/fiber             latest 9.8.2        ok  (9.8.2 in 2 places)  also: alpha 10.0.0-alpha.6, beta 10.0.0-beta.1, canary 10.0.0-canary.5818c9e
@react-three/rapier            latest 2.2.0        ok  (2.2.0 in 1 place)
@sparkjsdev/spark              latest 2.4.0        ok  (2.4.0 in 1 place)
@theatre/core                  latest 0.7.2        ok  (0.7.2 in 1 place)
@threlte/core                  latest 8.7.0        ok  (8.7.0 in 1 place)
@tresjs/core                   latest 5.13.0       ok  (5.13.0 in 1 place)
@types/react                   latest 19.3.4       ok  (19.3.4 in 1 place)
@types/react-dom               latest 19.3.0       ok  (19.3.0 in 1 place)
@types/three                   latest 0.188.0      ok  (0.188.0 in 2 places)
3d-tiles-renderer              latest 0.5.5        ok  (0.5.5 in 1 place)
camera-controls                latest 3.1.2        ok  (3.1.2 in 1 place)
cannon-es                      latest 0.20.0       ok  (0.20.0 in 1 place)
globe.gl                       latest 2.46.2       ok  (2.46.2 in 1 place)
gltfpack                       latest 1.3.0        ok  (1.3.0 in 1 place)
gsap                           latest 3.15.1       ok  (3.15.1 in 1 place)  also: beta 4.0.0-beta.6
jolt-physics                   latest 1.1.2        ok  (1.1.2 in 1 place)
lenis                          latest 1.3.32       ok  (1.3.32 in 1 place)  also: dev 2.0.0-dev.10
lil-gui                        latest 0.21.0       ok  (0.21.0 in 1 place)
postprocessing                 latest 6.39.6       ok  (6.39.6 in 1 place)  also: alpha 7.0.0-alpha.4, beta 7.0.0-beta.16
react                          latest 19.3.1       ok  (19.3.1 in 1 place)
react-dom                      latest 19.3.1       ok  (19.3.1 in 1 place)
stats-gl                       latest 4.2.3        ok  (4.2.3 in 1 place)
three                          latest 0.188.0      ok  (0.188.0 in 14 places)
three-mesh-bvh                 latest 0.10.1       ok  (0.10.1 in 1 place)
three-stdlib                   latest 2.36.1       ok  (2.36.1 in 1 place)
troika-three-text              latest 0.54.0       ok  (0.54.0 in 1 place)
typescript                     latest 7.1.2        ok  (7.1.2 in 2 places)  also: next 7.2.0-dev.20261217.1
6 package(s) behind: refresh those kb entries and templates (threewright-curate), then tw kb validate
```

Exit code 1 when anything is behind.

### doctor

`tw doctor` checks Node, Chrome, ffmpeg, npm, CDN reach, and WebGL and WebGPU in headless Chrome; its output is on [Getting started](Getting-Started#check-the-machine).
