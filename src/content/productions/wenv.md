---
title: wenv
description: A cross-platform TUI for managing multiple shell configuration files.
type: github
tags: [rust, tui, shell, cli]
repo: superyngo/wenv
featured: false
order: 7
stars: 0
version: v0.22.1
---

## Overview

wenv is a terminal UI for managing multiple shell config files —
`.bashrc`, `.zshrc`, PowerShell profiles — from a single tree view.
It understands aliases, functions, environment variables, and source
statements, and lets you move entries between files safely.

## Features

- Multi-file tree view across all your shell configs
- Inline editing for single-line entries; `$EDITOR` for the rest
- Visual copy/move placement flow — mark sources, steer a target, drop
- Real-time fuzzy search across every file
- Undo support for any operation
- Smart parsing with confirm-before-save safety
- Safe saves that keep a backup and preserve encoding and line endings
- English and Traditional Chinese (zh-TW) UI
- Scrollable in-app Help/About panel; honors `NO_COLOR`

## Screenshot

![wenv TUI](/productions/wenv/tui.png)

## Install

```bash
# via Wenget
wenget install wenv
```

```bash
cargo install --git https://github.com/superyngo/wenv
```
