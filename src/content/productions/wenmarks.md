---
title: wenmarks
description: A fast web bookmark manager on top of your Raindrop.io account, organized by path tags.
type: github
tags: [rust, wasm, typescript, bookmarks]
repo: superyngo/wenmarks
featured: true
order: 6
stars: 0
---

## Overview

wenmarks is a personal bookmark manager that works on your own
[Raindrop.io](https://raindrop.io) account. It reads path tags such as
`/dev/web` as a tree, and keeps a local copy so browsing stays fast. I
wrote it for my own use, and it is open for anyone to try.

**Open it: [wenmarks.turkeyang.net](https://wenmarks.turkeyang.net/)**

## Features

- Path tags shown as a tree or as a flat list
- Local copy of your bookmarks in the browser, synced with Raindrop
- Works on desktop and iPhone
- Interface in English, Traditional Chinese, Simplified Chinese, and Japanese
- No wenmarks server, account, or analytics

## Before you start

You need a Raindrop.io account and your own test token, created in
Raindrop under Settings → Integrations and pasted into the app. The token
is stored unencrypted in your browser and sent only to Raindrop, so don't
use it on a shared computer. See the
[privacy notes](https://github.com/superyngo/wenmarks/blob/main/PRIVACY.md).
