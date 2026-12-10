---
type: How-to Guide
title: Install in Pi
description: Install this repository's skills in Pi as a Pi package or from a local plugin folder.
tags: [install, pi]
status: stable
---

# Install in Pi

Root `package.json` declares this repository as a Pi package (`"keywords": ["pi-package"]`) and exposes the shared skills under `plugins/*/skills` (excluding `deprecated` and `issue-loop`).

## Install the package

```bash
pi install git:github.com/pgoell/pgoell-claude-tools
```

To try it for one session without adding it to your Pi settings:

```bash
pi -e git:github.com/pgoell/pgoell-claude-tools
```

Use `pi config` after installing to enable or disable individual skills.

## Install one plugin from a local clone

Each skill-bearing plugin ships a `skills/` directory, so Pi discovers it directly from a local path:

```bash
git clone https://github.com/pgoell/pgoell-claude-tools.git
pi install ./pgoell-claude-tools/plugins/<name>
```

## Check it worked

Start Pi and run `/skill:research` (or any other installed skill name) or ask the model for a task that matches one of the installed skills.
