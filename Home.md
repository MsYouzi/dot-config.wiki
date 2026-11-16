# dot-config Wiki

English | [简体中文](Home-zh-CN)

This Wiki is the full guide for this repository.

The source is the flat `wiki/` folder. GitHub Actions publishes it to the GitHub Wiki. A browser edit will be replaced by the next publish from `main`.

## Start

- [Getting started](Getting-Started) — install the files and run the main tools.
- [Repository operations](Repository-Operations) — learn the folders, manifest, links, and safe update flow.
- [Customization](Customization) — add your own files in `local/` without upstream merge conflicts.

## Tools

- [Claude Code](Claude-Code) — relay setup, models, settings, agents, and fixes.
- [Copilot CLI](Copilot-CLI) — model defaults, global rules, status line, and WakaTime.
- [RMUX](RMUX) — sessions, panes, resume, clipboard, and Claude teams.
- [RMUX keymap](RMUX-Keymap) — all 278 active bindings.
- [Tmux](Tmux) — native tmux beside RMUX, with the same Apollo style and separate sessions.
- [Tmux keymap](Tmux-Keymap) — native tmux bindings and prompt behavior.
- [SonicTerm and shell](SonicTerm-and-Shell) — terminal files, zsh helpers, and launch wrappers.
- [Editors](Editors) — Zed and Neovide settings, and `nv` to open files in Neovide.

## Work

- [Services and automation](Services-and-Automation) — installer jobs, relay health, MCP, WakaTime, and cache cleanup.
- [Development and releases](Development-and-Releases) — checks, Wiki publish, issues, tags, and releases.
- [Apollo theme](Apollo-Theme) — pinned upstream releases and local runtime adapters.
- [Firefox](Firefox) — managed `user.js` prefs and the oh-my-firefox theme, kept current by `uu`.
- [Herdr](Herdr) — the Apollo layout for Apollo.app (which replaced Herdr.app) from the herdr-config submodule, agent hooks, and the Dock icon.

## Main folders

| Folder | Meaning |
|---|---|
| `config/` | Config used now |
| `scripts/` | Code that runs and external release pins |
| `wiki/` | Full help |
| `local/` | Your own files; upstream never tracks it |

`install.sh` stays at the root. It links tracked files from `config/manifest.tsv` and installs verified Apollo runtime assets.

## Quick start

```sh
git clone git@github.com:MOSconfig/dot-config.git ~/Public/dot-configs
cd ~/Public/dot-configs
./install.sh
npx copilot-relay auth
./install.sh
```

Update later with `uu`. Run `scripts/check.sh all` before a push.

This is a public repository. Never add tokens, keys, auth files, logs, or runtime state.
