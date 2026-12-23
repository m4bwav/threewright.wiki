Errors a missing or wrong prerequisite gives, and their fixes. For errors from `tw` itself, see [Errors and edge cases](Errors-and-Edge-Cases).

## Node

- **`'node' is not recognized`** (Windows) or **`node: command not found`** (macOS, Linux). Node is missing or not on the PATH. See [Install Node](Install-Node), then open a new terminal.
- **`Node 22 or newer is required (global WebSocket). Found ...`.** Install the current LTS version ([Install Node](Install-Node)).

## Chrome

- **`Chrome or Chromium not found. Set TW_CHROME to the browser executable.`** See [Install Chrome](Install-Chrome), or set `TW_CHROME` to the browser you have.
- **WebGPU has no adapter in `tw doctor`.** Pages run on the WebGL 2 fallback. Update the graphics driver if you need WebGPU.

- **`... no answer from Chrome within 120 s`** (longer for some commands). The page, or Chrome itself, stopped answering: an endless loop in the page, or a very busy computer. Try again; if it stays, open the page in a normal browser window.
- **`Chrome did not start within 60 s.`** The computer is very busy, or the browser at `TW_CHROME` does not run. Close other programs and try again.

## ffmpeg

- **`ffmpeg not found on PATH (set TW_FFMPEG)`.** Only `tw video` needs it. See [Install ffmpeg](Install-Ffmpeg), or use `--frames-dir` to save PNG frames instead.

## npm

- **`npm` errors from `tw vendor` or `tw versions`.** npm comes with Node; check `npm --version`. Behind a proxy or private registry, set `npm_config_registry`.
