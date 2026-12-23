New to this? Do these in order, skipping any you already have. `tw doctor` shows what is found at any point.

1. Node.js 22 or newer ([Install Node](Install-Node)).
2. Chrome or Chromium, for every command that opens a page ([Install Chrome](Install-Chrome)).
3. Optional: ffmpeg, only for `tw video` ([Install ffmpeg](Install-Ffmpeg)).
4. The plugin, as in [Install](#install) below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

In Claude Code (not run by the verification program):

<!-- outputs: skip (Claude Code slash commands) -->
```text
/plugin marketplace add m4bwav/threewright
/plugin install threewright@threewright
```

Other agents (Copilot CLI, Cursor, Codex): copy `skills/*` into the agent's skill folder and keep the plugin folder where the skills can find `scripts/`, `kb/` and `templates/`, two levels up from each `SKILL.md`. The root `plugin.json` (added in 0.6.5) is the manifest GitHub Copilot CLI reads; Claude Code reads `.claude-plugin/plugin.json`.

Installing the plugin installs no npm packages. The development `package.json` lives in `dev/` and is only needed for the tests and for serving pinned CDN files offline.

## What `tw` needs

| Need | For | Notes |
|---|---|---|
| Node 22 or newer | every command | no npm dependencies |
| Chrome or Chromium | every command that opens a page: `check`, `scene`, `shot`, `sheet`, `perf`, `shaders`, `video`, `play`, `feel`, `clearance`, `explain`, `palette`, `pack`, `doctor` | Playwright and Puppeteer browsers are found too; `TW_CHROME` points at one |
| ffmpeg | `video` | on the PATH, or `TW_FFMPEG` |
| rolldown or esbuild | `pack` | from your project's `node_modules`, or `--bundler-dir` |
| npm | `tw vendor`, `--cdn offline`, `tw new` for templates that vendor, `tw versions` | runs `npm pack` for exact pinned versions |

`lint`, `glb`, `glb-inspect`, `size`, `kb`, `templates`, `diff`, `look`, `loopseam`, `pops`, `audio`, `score`, `review` and `deprecations` need no browser.

## Check the machine

```sh
tw doctor
```

On the Windows 11 test machine (RTX 5060 Ti) it printed:

```text
node v24.18.0 ok
chrome C:\Program Files\Google\Chrome\Application\chrome.exe (Chrome/159.0.0.0)
ffmpeg ok
headless default: WebGL ANGLE (NVIDIA, NVIDIA GeForce RTX 5060 Ti (0x00002D04) Direct3D11 vs_5_0 ps_5_0, D3D11) · WebGPU adapter ok (nvidia blackwell)
headless --gl swiftshader: WebGL ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver) · WebGPU adapter ok (google swiftshader)
cdn.jsdelivr.net from the browser: reachable (200)
```

The two `headless` lines matter most: the first is what `tw check` uses by default, the second is the software fallback (`--gl swiftshader`), which is slow and good only for "does it draw". With Chrome 159 the fallback has a WebGPU adapter too. With Chrome 157 it had none, and pages ran on WebGL 2 there.

## First commands

Copy a starter, then check it:

```sh
tw new html-importmap site
tw check site/
```

`tw new` prints where it copied the files and what to run next:

```text
copied html-importmap to <work>\site
  next: serve the folder with any static server (module imports do not load from file://)
  next: node <plugin>/scripts/tw.mjs check site
```

`<work>` is the folder you ran it in. `tw check` serves the folder itself, so no other server is needed for it. Its output is explained on [Commands](Commands#check).

Then lint the code and look at one picture:

```sh
tw lint site/
tw shot site/ --out shot.png
```

`shot` prints the camera, the image's size with what it costs an agent to look at it, and what is in the picture:

```text
view: PerspectiveCamera pos 3,2.2,4 quat -0.1548,0.312,0.0516,0.936 fov 45 t 2799ms
wrote shot.png (960x540, 700 image tokens)
pixels: 46% differ from the background #1b1d22 · bbox x 0.06-0.94 y 0.21-1 · mean luma 0.47 · <n> colours
```

Image costs use Claude's formula, ceil(w/28) x ceil(h/28); `TW_IMAGE_TIER=standard` switches to the older one for models before Claude 4.7 (`tw --help`).

## Where files go

`tw` keeps downloaded packages in its cache, `%LOCALAPPDATA%\threewright\cache` on Windows and `~/.cache/threewright` elsewhere (`TW_CACHE` moves it), until you delete it. Each browser run uses a throwaway Chrome profile in the temp folder.

Next: [Commands](Commands), or [The skills](The-Skills) to see what the agent does with them.
