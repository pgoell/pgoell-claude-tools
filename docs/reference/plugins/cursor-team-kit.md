---
type: Reference
title: The cursor-team-kit plugin
description: The three Cursor Team Kit skills that pstack's playbooks call, mirrored from upstream.
tags: [plugin, cursor-team-kit, upstream, mirror, pstack, review]
status: stable
---

# cursor-team-kit

The three skills that [pstack](/reference/plugins/pstack.md) calls and does not ship. Upstream's plugin has 18 skills; this mirror holds only these.

**Runtimes:** Claude Code, Codex, Cursor, Pi, Antigravity, and the skills CLI

**Source:** a mirror of three skills in [cursor/plugins](https://github.com/cursor/plugins/tree/main/cursor-team-kit) (MIT, copyright 2026 Cursor). `mise run sync-pstack` writes them together with the `pstack` mirror, every Monday. Never edit the mirrored files. Why a mirror: [External and vendored plugins](/explanation/external-and-vendored-plugins.md).

**Setup:** None beyond install. In Claude Code the plugin adds about 140 tokens to every session.

## Skills

| Invocation                     | What it does                                                                  |
| ------------------------------ | ----------------------------------------------------------------------------- |
| `/cursor-team-kit:deslop`      | Removes needless comments, defensive checks and casts from the branch's diff. |
| `/cursor-team-kit:control-ui`  | Drives a local web, IDE or Electron UI and captures what it shows.            |
| `/cursor-team-kit:control-cli` | Drives a CLI or TUI in a terminal session and captures or profiles it.        |
