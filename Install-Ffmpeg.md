**ffmpeg is optional.** threewright needs it only for `tw video`, which records a page to a video file. Without it, `tw video --frames-dir` still saves PNG frames. `tw` looks for `ffmpeg` on the PATH, or at the path in `TW_FFMPEG`.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
ffmpeg -version
ffprobe -version
```

If each first line starts `ffmpeg version` or `ffprobe version`, any version works; skip to [Getting started](Getting-Started). If it prints `'ffmpeg' is not recognized` or `command not found`, install it below.

## Windows

The ffmpeg project does not publish Windows installers itself; its download page, <https://ffmpeg.org/download.html>, links to builds by gyan.dev, which is what winget installs:

```sh
winget install --id Gyan.FFmpeg --exact
```

Then close the terminal and open a new one, so it sees the new PATH.

## macOS

Not tested on macOS; written from <https://ffmpeg.org/download.html>, read 2026-12-06. With [Homebrew](https://brew.sh) installed:

```sh
brew install ffmpeg
```

## Linux

These steps are for Debian and Ubuntu.

```sh
sudo apt update
sudo apt install ffmpeg
```

## Check the install

```sh
ffmpeg -version
```

```text
ffmpeg version 9.0.1-full_build-www.gyan.dev Copyright (c) 2000-2026 the FFmpeg developers
```

That is the first line on Windows 11 on 2026-12-23; `ffprobe -version` prints the same with `ffprobe` in front.

## If something goes wrong

- `'ffmpeg' is not recognized` right after installing: open a new terminal. If it persists, sign out of Windows and back in.
- `tw video` says ffmpeg is missing after you installed it: the agent was started before the install. Restart the agent.
- More in [Troubleshooting](Troubleshooting).
