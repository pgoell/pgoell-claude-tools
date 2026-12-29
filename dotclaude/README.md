# dotclaude

My global agent instructions, kept under version control. Not a plugin, and no marketplace lists it.

Link the file into place for Claude Code, and optionally for Codex and Gemini CLI so all CLIs share one canonical global instruction file:

```sh
ln -sf ~/Code/pgoell-claude-tools/dotclaude/CLAUDE.md ~/.claude/CLAUDE.md
mkdir -p ~/.codex ~/.gemini/config
ln -sf ~/Code/pgoell-claude-tools/dotclaude/CLAUDE.md ~/.codex/AGENTS.md
ln -sf ~/Code/pgoell-claude-tools/dotclaude/CLAUDE.md ~/.gemini/config/AGENTS.md
```

This repo is public, so private sections (work accounts, hosts, credentials paths) go in `~/.claude/CLAUDE.private.md`. `CLAUDE.md` imports that file on its last line, and it stays out of git.

Hooks do not belong here. Put them in the [`guards`](../plugins/guards/) plugin.
