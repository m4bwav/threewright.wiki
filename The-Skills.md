threewright has ten skills. The hub, `threewright`, takes any three.js build, fix or upgrade and routes to the others. Each skill reads the [knowledge base](Knowledge-Base) and proves its work with [`tw`](Commands) before calling it done.

| Skill | Owns | `tw` commands its skill files name |
|---|---|---|
| `threewright` | any three.js build, fix or upgrade with current r188 APIs, from one HTML file to a Vite or React app | `check`, `lint`, `video`, `kb`, `glb` |
| `threewright-docs` | 3D charts, figures and interactive explainers for READMEs, reports, wikis, Office files, notebooks and Claude artifacts, with a fallback (GLB, turntable GIF or MP4, PNG plus a data table) where three.js cannot run | `check`, `explain`, `palette` |
| `threewright-video` | frame-exact videos, GIFs and stills: turntables, explainers, social clips, transparent overlays | `video` |
| `threewright-games` | browser games on Vite, TypeScript and Rapier with a fixed timestep, input actions and test hooks, and a checklist for "done" | `check`, `play`, `feel`, `clearance`, `shot`, `sheet`, `perf`, `score`, `size`, `glb`, `glb-inspect`, `lint`, `video` |
| `threewright-web` | product viewers, scroll heroes, landing pages, globes, with a poster-first load and reduced motion | `check` |
| `threewright-assets` | find, make, convert, optimize and license glTF models, textures, HDRIs and splats | `glb` |
| `threewright-shaders` | TSL node materials, compute, node post-processing, GLSL where it still fits; game hit effects, clay and pencil looks, lighting, transparency, ray tracing and sampling, each on its own reference page | `check`, `shaders`, `shot`, `diff`, `feel`, `lint` |
| `threewright-r3f` | React Three Fiber and drei apps, built and then checked | `check` |
| `threewright-debug` | black, blank, slow or wrong-looking pages, diagnosed with text first | `check`, `scene`, `lint`, `glb`, `shot`, `diff`, `video`, `kb` |
| `threewright-curate` | grow and correct the knowledge base; add lint rules after a three.js release | `kb`, `deprecations`, `versions` |

## threewright-assets and polywright

Since 0.6.6, when the [polywright](https://github.com/m4bwav/polywright) plugin is installed too, a model that must be made, found, captured or fixed comes from polywright: threewright-assets asks for it through polywright's asset folder with the `web-threejs` target, then loads the files in `out/` that `manifest.json` lists. Without polywright, threewright-assets uses its own steps. Its Step 2 links the kb topic `models-for-the-web`, which says what a glTF model must be for three.js.

## Evergreen units

Each skill is an evergreen unit under the [evergreen protocol](https://github.com/m4bwav/evergreen-protocol): next to its `SKILL.md` it keeps `RESEARCH.md`, `CHANGELOG.md`, `LEARNINGS.md`, `TESTS.md`, `evergreen.json` (when its research is next due) and an `evals/` suite.

## How well they fire

The last full headless pass (`evals/results/headless-latest.md`, 69 runs) passed every skill's action and outcome cases 3 of 3 through the Skill tool. Baselines without the plugin also passed most outcome cases, so the plugin's measurable difference is the verified `tw` step in the action cases. A trigger and decoy regression run for threewright, r3f and shaders on 2026-10-11 went 13 of 13 (pull request #8). How to rerun them is on [Development](Development#evals).
