threewright teaches an AI coding agent current three.js (r186, three 0.186.1) and gives it a way to prove a page works before it says so. It is a plugin of ten agent skills, a knowledge base of 91 entries, twelve verified starter templates and one command-line tool, `tw` (`node scripts/tw.mjs`, Node 22+, no dependencies). `tw` serves a page from 127.0.0.1 to a headless Chrome and reports what happened as text: errors, failed requests, renderer and scene numbers, and what the canvas shows.

The smallest real example copies a starter and checks it:

```sh
tw new html-importmap site
tw check site/
```

The check ends with this line when the page rendered and nothing went wrong (the full output is on [Commands](Commands#check)):

```text
result: OK (no exceptions, errors, failed requests, three deprecations or scene warnings)
```

On these pages `tw` stands for `node <plugin>/scripts/tw.mjs`, where `<plugin>` is the folder the plugin is installed in.

## Pages

- [Getting started](Getting-Started): install the plugin, what `tw` needs, the first commands.
- [The skills](The-Skills): what each of the ten skills owns.
- [Commands](Commands): every `tw` command with real output.
- [The knowledge base](Knowledge-Base): kinds, release ranges, searching, the lint rules.
- [Templates](Templates): the twelve starters and how each was verified.
- [Errors and edge cases](Errors-and-Edge-Cases): what `check`, `lint` and `glb` report, exit codes, known limits.
- [Recipes](Recipes): check a page, upgrade an old project, inspect a model, make a video, catch a leak.
- [Versions and upgrading](Versions-and-Upgrading): the releases and what changed, 0.6.7 included.
- [FAQ](FAQ): GPUs, WebGPU, offline use, privacy, other agents.
- [Development](Development): tests, evals, how a release is made.

Elsewhere: the [README](https://github.com/m4bwav/threewright#readme), the [CHANGELOG](https://github.com/m4bwav/threewright/blob/main/CHANGELOG.md), the [releases](https://github.com/m4bwav/threewright/releases) and the [issues](https://github.com/m4bwav/threewright/issues). The current release is [0.6.7](https://github.com/m4bwav/threewright/releases/tag/v0.6.7) (2026-10-26).

## Works with other plugins

polywright, sfxwright, askwright: see [Works with](Works-with) for what each pairing does.
