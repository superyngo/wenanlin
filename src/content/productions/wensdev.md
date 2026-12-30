---
title: wensdev
description: Agent skills for software development, drawn from building and shipping real projects.
type: github
tags: [ai, agent-skills, workflow]
repo: superyngo/wensdev
featured: false
order: 10
stars: 0
---

## Overview

wensdev is a set of skills for AI coding agents such as Claude Code and
Codex. They are opinionated: rules and workflows collected while building
the other productions here, written down so an agent can follow them.

## What's inside

- Principles for UI, CLI, debugging, performance, and handling user files
- Repo documentation layout and agent conduct
- Rust cross-platform app structure and ratatui TUI components
- Design-first UI mock-ups
- GitHub release workflows and app store publishing
- VS Code extension debugging
- Design models for tag-based organizers and tag naming

The TUI component skill has a runnable demo:
[wens-tui-lab](https://github.com/superyngo/wens-tui-lab).

## Install

```bash
# any agent, with the skills CLI (Node.js)
npx skills add superyngo/wensdev
```

```bash
# Claude Code plugin
claude plugin marketplace add superyngo/wensdev
claude plugin install wensdev@wensdev
```
