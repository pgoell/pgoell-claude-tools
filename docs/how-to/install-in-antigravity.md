---
type: How-to Guide
title: Install in Antigravity
description: Install plugins from this repository in Antigravity via agy plugin install or workspace discovery.
tags: [install, antigravity]
status: stable
---

# Install in Antigravity

Each supported plugin ships a generated `.antigravity-plugin/plugin.json` manifest (and `pstack` ships a root `plugin.json`), and `.agents/plugins.json` at the repository root registers `plugins/` for workspace discovery while excluding `deprecated` and Claude-Code-only plugins.

## Install one plugin with agy

```bash
agy plugin install https://github.com/pgoell/pgoell-claude-tools/tree/master/plugins/<name>
```

Or from a local clone:

```bash
agy plugin install ./pgoell-claude-tools/plugins/<name>
```

## Use from a local workspace

Clone the repository and open it in Antigravity. `.agents/plugins.json` registers the supported plugins automatically.

## Check it worked

```bash
agy plugin list
```

The installed plugin appears in the list with its skills enabled.
