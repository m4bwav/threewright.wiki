You need **Chrome or Chromium** for the `tw` commands that open your page, among them `check`, `shot`, `perf`, `video`, `play` and `doctor` ([the full list](Getting-Started#what-tw-needs)). `tw` starts it headless with a throwaway profile. `lint`, `glb`, `kb`, `templates`, `diff` and `deprecations` work without a browser. Browsers that Playwright or Puppeteer downloaded are found too.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
node scripts/tw.mjs doctor
```

Run it in the threewright folder. If the `chrome` line shows a path, you are set; skip to [Getting started](Getting-Started). If `tw` says `Chrome or Chromium not found`, install it below or point `TW_CHROME` at the browser you have.

## Windows

1. Go to <https://www.google.com/chrome/> and click **Download Chrome**.
2. Run the installer. It installs to `C:\Program Files\Google\Chrome\Application`, where `tw` looks.

Or with winget:

```sh
winget install --id Google.Chrome --exact
```

## macOS

Not tested on macOS; written from <https://support.google.com/chrome/answer/95346>, read 2026-12-06. Download Chrome from <https://www.google.com/chrome/>, open the `.dmg` and drag Chrome to Applications.

## Linux

Tested in a Linux container with Chromium 141 (README, "Tested where"); the install steps below were not run for this wiki. On Debian and Ubuntu, install Chromium from your distribution, or Chrome's `.deb` from <https://www.google.com/chrome/>:

```sh
sudo apt update
sudo apt install chromium
```

If `tw` does not find it, set `TW_CHROME` to the path that `which chromium` prints.

## Check the install

```sh
node scripts/tw.mjs doctor
```

```text
chrome C:\Program Files\Google\Chrome\Application\chrome.exe (Chrome/159.0.0.0)
```

That line is from Windows 11 on 2026-12-23; the full output is in [Getting started](Getting-Started#check-the-machine).

## If something goes wrong

- `Chrome or Chromium not found. Set TW_CHROME to the browser executable.`: install it, or set `TW_CHROME` to the full path of `chrome.exe`, `chromium` or `Google Chrome.app/Contents/MacOS/Google Chrome`.
- The `headless default` line says WebGPU has no adapter: the GPU or driver offers none, and pages fall back to WebGL 2. That is fine for `check`.
- More in [Troubleshooting](Troubleshooting).
