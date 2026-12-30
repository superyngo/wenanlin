---
title: sshi
description: SSH-config-based cross-platform remote management tool with an interactive TUI.
type: github
tags: [rust, ssh, tui, cli]
repo: superyngo/sshi
featured: true
order: 2
stars: 0
version: v1.7.0
---

## Overview

sshi manages fleets of remote hosts straight from your `~/.ssh/config`.
It collects system snapshots, synchronizes files across machines, runs
commands in parallel, and ships an interactive terminal UI for browsing
results and configuring checks.

## Features

- Host discovery from `~/.ssh/config` with shell-type detection
- System snapshots for historical tracking
- File sync across hosts (collect → decide → distribute)
- scp-style file copy to many hosts at once, streaming with no size cap
- Parallel remote command and script execution, with SSH keepalives
- Interactive TUI with passphrase-protected key support and Emacs-style input editing
- Scrollable Help/Info/Export popups with an in-app About panel; honors `NO_COLOR`

## Screenshot

![sshi TUI](/productions/sshi/tui.png)

## Install

```bash
# via Wenget
wenget install sshi
```

```bash
# macOS / Linux
cargo install --git https://github.com/superyngo/sshi
```

```powershell
# Windows
$env:APP_NAME="sshi"; $env:REPO="superyngo/sshi"; irm https://gist.githubusercontent.com/superyngo/a6b786af38b8b4c2ce15a70ae5387bd7/raw/gpinstaller.ps1 | iex
```
