---
title: tagy
description: A tree editor for XML, HTML, and Markdown, in the terminal and the browser.
type: github
tags: [rust, tui, wasm, editor, xml]
repo: superyngo/tagy
featured: true
order: 5
stars: 0
---

## Overview

tagy opens tag-based markup — XML, HTML, and Markdown — as one kind of
tree, so you can browse and edit structure instead of raw text. It is the
sibling of [confy](/productions/confy), which does the same for key–value
config files. The file changes only when you save.

**Try it: [tagy.turkeyang.net](https://tagy.turkeyang.net/)**

## Features

- Browse, edit, move, wrap, and unwrap elements in a tree, by keyboard or mouse
- Checks as you edit, with one-key fixes where the fix is certain
- XML checked against its DTD, including built-in ones for `.plist` and SVG 1.1
- HTML shown with its tags as written, mistakes included
- Markdown with GitHub tables, task lists, strikethrough, and footnotes
- Search, filter, undo/redo, and a raw-text pane

## Run

Use the web version at [tagy.turkeyang.net](https://tagy.turkeyang.net/).
There is no packaged release yet; the terminal version runs from source:

```bash
git clone https://github.com/superyngo/tagy.git
cd tagy
cargo run --release -p tagy-tui -- file.xml
```
