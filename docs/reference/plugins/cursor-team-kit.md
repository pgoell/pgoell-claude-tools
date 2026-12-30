---
type: Reference
title: The cursor-team-kit plugin
description: The three Cursor Team Kit skills that pstack's playbooks call, tracked from upstream.
tags: [plugin, cursor-team-kit, upstream, pstack, review]
status: stable
---

# cursor-team-kit

The three skills that [pstack](/reference/plugins/pstack.md) names and does not ship. Upstream's plugin has 18 skills; this entry offers only these.

**Runtimes:** Claude Code

Not in Codex: the upstream ships a Cursor manifest only, so the Claude Code entry sets `strict: false` and supplies one. In Cursor, install the full plugin from Cursor's own marketplace. See [Runtimes](/reference/runtimes.md).

**Source:** upstream, not vendored: tracks `cursor-team-kit/skills` in [cursor/plugins](https://github.com/cursor/plugins/tree/main/cursor-team-kit) `main` unpinned (MIT, copyright 2026 Cursor).

**Setup:** None beyond install. In Claude Code the plugin adds about 140 tokens to every session.

## Skills

| Invocation                     | What it does                                                                  |
| ------------------------------ | ----------------------------------------------------------------------------- |
| `/cursor-team-kit:deslop`      | Removes needless comments, defensive checks and casts from the branch's diff. |
| `/cursor-team-kit:control-ui`  | Drives a local web, IDE or Electron UI and captures what it shows.            |
| `/cursor-team-kit:control-cli` | Drives a CLI or TUI in a terminal session and captures or profiles it.        |
