Twelve starters ship in `templates/`. Each passed `tw check` when it was made, and its `template.json` records where and how (`verified`). Copy one with `tw new <template> <dir>`; list them with:

```sh
tw templates
```

```text
chart-3d-scatter   3D scatter chart for docs: seeded data, axes with ticks and labels, legend with shape and colour per series, pause and reset buttons, reduced-motion aware, no build [webgl, three 0.188.0]
                   verified 2026-12-21: three 0.188.0: tw check OK, also with --reduced-motion; tw lint clean; tw shot looked at next to 0.186.1: same picture, animation phase aside
game-starter       Game starter on Vite + TypeScript + Rapier: deterministic fixed-step simulation with no DOM (runs in Node tests), kinematic character controller, pickups, lives, HUD, pause and restart, keyboard and gamepad, window.__game hooks to step, inject input, replay and hash [webgl, three 0.188.0]
                   verified 2026-12-22: test hooks refuse unknown actions, fields and numbers: typecheck and build, 15 Node tests, tw check dist with --eval holding right for 30 ticks (x 0 to 2.733, the same as before), then with hold('up'), which now names the five actions
globe              Globe for docs with no downloads beyond three.js: land drawn from a coarse inline outline into a CanvasTexture, 15 degree graticule, real city coordinates, great-circle route arcs (TubeGeometry), latLonToVector3 helper, CSS2D city labels hidden on the far side and when they collide, hover or keyboard tooltips, OrbitControls with min and max distance, auto-rotation that stops for reduced motion, route table with great-circle distances, no build [webgl, three 0.188.0]
                   verified 2026-12-21: three 0.188.0: tw check OK, also with --reduced-motion; tw lint clean; tw shot looked at next to 0.186.1: same picture, animation phase aside
html-importmap     One HTML file, no build: WebGLRenderer, import map pinned to three 0.188.0, OrbitControls, RoomEnvironment lighting, shadows, Timer-driven animation [webgl, three 0.188.0]
                   verified 2026-12-21: three 0.188.0: tw check OK, also with --reduced-motion; tw lint clean; tw shot looked at next to 0.186.1: same picture, animation phase aside
html-webgpu        One HTML file, no build: WebGPURenderer (WebGL 2 fallback), a TSL node material, RenderPipeline with bloom, await renderer.init() before PMREM [webgpu, three 0.188.0]
                   verified 2026-12-21: three 0.188.0: tw check --webgpu OK on the real WebGPU backend, tw check --gl swiftshader OK on the WebGL 2 fallback; tw lint clean; tw shot looked at next to 0.186.1: same picture, animation phase aside
product-viewer     Product viewer for one GLB, no build: GLTFLoader with Draco and Meshopt wired, RoomEnvironment light, soft shadow on an invisible floor, camera fitted on load, OrbitControls with damping and limits, loading and error states, colour buttons, keyboard orbit, reduced motion (no auto-rotate, no inertia); Draco and KTX2 decoders load from next to their loaders, so tw new vendors three and both decoders into vendor/ [webgl, three 0.188.0]
                   verified 2026-12-21: three 0.188.0: tw check OK with the CDN import map; vendored by tw new (21 files, 4387 KB, no CDN URL left): --cdn offline OK with model.glb and with a Draco, a Meshopt and an ETC1S KTX2 model (?model=), --reduced-motion OK, ?model=missing.glb shows the error text; tw lint clean; shots looked at
r3f                React Three Fiber + drei on Vite + TypeScript: <Canvas> with dpr [1, 2] and PCF shadows, drei OrbitControls (makeDefault), an offline <Environment> built from <Lightformer> panels, useFrame animation, window.__tw.ready from inside the Canvas [webgl, three 0.188.0]
                   verified 2026-12-21: three 0.188.0, fiber 9.8.2, react 19.3.1: typecheck and build with no warnings, tw check dist OK with no console warnings; tw lint clean; tw shot looked at next to 0.186.1: same picture, the underside of the knot a little different
scroll-hero        Scroll-driven hero, no build: GSAP 3.15.1 ScrollTrigger scrubs one timeline over four text sections, Lenis 1.3.32 smooths the scroll through GSAP's ticker, one fixed three.js canvas rendered on demand behind a poster image, WebGL started after first paint; reduced motion means no Lenis and the final view held still; ?progress=0..1, #progress= or window.__tw.setProgress(p) jumps to any point; tw new vendors three, GSAP and Lenis into vendor/ [webgl, three 0.188.0]
                   verified 2026-12-21: three 0.188.0, gsap 3.15.1, lenis 1.3.32: vendored by tw new (9 files, 2542 KB, no CDN URL left), tw check OK with --cdn offline, with --reduced-motion and at 390x844; tw lint clean; shots at progress 0, 0.333, 0.667 and 1 looked at
splats             Gaussian splat viewer on three's native GaussianSplat (WebGPURenderer, WebGL 2 fallback): SPLATLoader, a generated 24,000-splat scene, load and error states, backend readout, auto-rotate off for reduced motion [webgpu, three 0.188.0]
                   verified 2026-12-21: three 0.188.0: tw check OK with --webgpu, with --gl swiftshader (WebGL 2 fallback) and with --webgpu --reduced-motion; tw lint clean; with antialiased: false the shot matches 0.186.1 pixel for pixel, with the new default 0.06% of the pixels change at splat edges
surface            3D surface chart z = f(x, y) for docs: indexed BufferGeometry grid with viridis vertex colours (unlit), contour lines at the z ticks, axes with ticks and CSS2D labels, colour bar legend, hover readout of x, y and z, keyboard orbit, pause and reset, reduced-motion aware, render on demand, tables of extremes and a coarse grid, no build [webgl, three 0.188.0]
                   verified 2026-12-21: three 0.188.0: tw check OK, also with --reduced-motion; tw lint clean; tw shot looked at next to 0.186.1: same picture, animation phase aside
video-turntable    Product turntable for video: procedural studio model, neutral tone mapping, soft shadows, window.__tw.renderFrame(i, fps) so tw video captures exact frames and a seamless loop [webgl, three 0.188.0]
                   verified 2026-12-21: three 0.188.0: tw check OK, also with --reduced-motion; tw lint clean; tw shot looked at next to 0.186.1: same picture, animation phase aside
vite-ts            Vite + TypeScript bundler starter: WebGLRenderer, OrbitControls from three/addons, RoomEnvironment lighting, shadows, Timer-driven animation, window.__tw.ready after the first frame [webgl, three 0.188.0]
                   verified 2026-12-21: three 0.188.0: typecheck and build with no warnings, tw check dist OK with no console warnings; tw lint clean; tw shot looked at next to 0.186.1: same picture, animation phase aside
```

## Notes on using them

- `html-importmap`, `html-webgpu`, `chart-3d-scatter`, `surface`, `globe`, `product-viewer`, `scroll-hero`, `splats` and `video-turntable` are single pages with no build. Their import maps pin three 0.188.0 on jsDelivr; `tw check` serves those files from `node_modules` or the tw cache when it can (`cdn:` line).
- `product-viewer` and `scroll-hero` are marked `"vendor": true`, so `tw new` copies three (and the Draco and KTX2 decoders, or GSAP and Lenis) into `vendor/` and rewrites the import map; `--no-vendor` keeps the CDN. `tw new` also writes product-viewer's sample `model.glb` with `make-model.mjs` and splats' `scene.splat` with `make-splat.mjs` (since 0.6.3, the binaries are not in the repository).
- `vite-ts`, `r3f` and `game-starter` need a build: run `npm ci` in the new folder, build, then `tw check dist/`. The browser tests build and check them only when their own `node_modules` exists.
- `html-webgpu` and `splats` run on WebGPU where the browser has an adapter and fall back to WebGL 2 otherwise; `tw check --webgpu` and `tw check --gl swiftshader` check each path.
- Headless Chrome reports `prefers-color-scheme: dark`; use `--color-scheme light` to see a light palette.
- `game-starter` has the hooks that [`tw play`](Testing-a-Game) reads, and they refuse an action they do not know (since 1.46.0).

The [Recipes](Recipes) page has a copy, check and record walk-through.
