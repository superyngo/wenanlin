---
title: wappman
description: A user-level service manager for Linux and macOS, written in Bash.
type: github
tags: [bash, linux, macos, service-manager, cli]
repo: superyngo/wappman
featured: false
order: 9
stars: 0
version: v1.4.0
---

## Overview

wappman is a user-level service manager for Linux and macOS. It runs
the lifecycle of multiple services — start, stop, restart — with optional
health checking and file watching for auto-restart. It's a Bash script
that needs only Perl besides the standard tools, plus `inotify-tools` for
file watching on Linux. macOS has everything built in.

## Features

- Service lifecycle management for multiple services at once
- Periodic health monitoring with configurable intervals
- File watching with auto-restart on config changes
- Custom lifecycle hooks (start/restart/crash) with full event context via env vars
- Real-time status and uptime reporting
- Centralized logging with automatic rotation
- Crash recovery with retry limits and crash notifications

## Install

```bash
# via Wenget
wenget install wappman
```

```bash
git clone https://github.com/superyngo/wappman.git
cd wappman
chmod +x wappman
```
