# pstack in Antigravity

pstack skills use Cursor names. In Antigravity (`agy` CLI or T3 Code's Antigravity provider), read this file once per session, then map each Cursor name in a skill with the tables below. `<pstack>` means the installed pstack plugin directory that holds `skills/` and `docs/` (for example `~/.gemini/config/plugins/pstack`). If a Cursor field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| Cursor | Antigravity |
| --- | --- |
| `Task` | `invoke_subagent` for native Antigravity subagents. In T3 Code, use `delegate_task` when targeting another provider, a non-Gemini model, or `isolation: "worktree"`. |
| `AskQuestion` | `ask_question` for multiple-choice questions; ask trivial yes/no questions in plain text. |
| Open a todolist, or copy steps into the todolist tool | `update_steps`. |
| Run another pstack skill (`/name` or "the **name** skill") | `read_file` `<pstack>/skills/<name>/SKILL.md` and follow it. Most pstack skills set `disable-model-invocation: true`, so they appear as user slash commands rather than auto-loaded entries in `<skills>`. |
| `Grep`, `Glob` | `grep_search` and `find_by_name` when declared; otherwise `run_command` with `rg` and `find`. |
| Multi-agent swarm (`/swarm`) | Only call the native `swarm` tool when the user explicitly invoked `/swarm` or a skill explicitly requires it. Otherwise use `invoke_subagent` (or `run_workflow` for large fan-outs). |

## Subagent fields

| Cursor | Antigravity |
| --- | --- |
| `subagent_type: generalPurpose` | `TypeName: "self"` with a distinct `Role`. |
| `poteto-agent`, `comment-sicko` | Antigravity loads plugin agents from `<pstack>/agents/` (for example `comment-sicko` is registered directly as `TypeName: "comment-sicko"`). If an agent (such as `poteto-agent`) is not listed in `<subagents>`, read `<pstack>/agents/<name>.md` and pass its instructions in `Prompt` with `TypeName: "self"`, or register it with `define_subagent`. |
| The `model:` line in `poteto-agent`'s file | It holds a Cursor slug. Map it with the Models table before passing `Model` on `invoke_subagent`, so that slug never reaches the API. |
| `readonly: true` | `TypeName: "research"` (read-only sandbox, no network). If shell or network inspection is needed, use `TypeName: "self"`, instruct "do not edit files" in `Prompt`, and check `git status` afterward. |
| `readonly: false` | `TypeName: "self"`. |
| `environment: "cloud"` | `Workspace: "share"` (or `"branch"` for an isolated clone) on `invoke_subagent`, or `isolation: "worktree"` on `delegate_task` in T3 Code. |
| `environment: "local"` | `Workspace: "inherit"` (default). |
| `cloud_base_branch: <b>` | Instruct the subagent to check out `<b>` inside its isolated workspace before editing. |
| `run_in_background: true` | `invoke_subagent` always runs in the background and notifies you on completion; do not poll. |
| `resume` | `send_message` with the live subagent's `conversationId`, or invoke a new subagent with the prior result pasted into `Prompt`. |
| `file_attachments` | List absolute file paths in `Prompt`. |

## Models

| Cursor | Antigravity |
| --- | --- |
| `gemini-*` slugs with a trailing effort, such as `gemini-4-neon-xhigh` | Map to the `Model` enum on `invoke_subagent` (for example `"Gemini Neon (XHigh)"`, `"Gemini Neon (High)"`, `"Gemini Neon (Medium)"`, `"Gemini Neon (Low)"`, or shorthand `"inherit"`, `"pro"`, `"flash"`, `"flash_lite"`). |
| `claude-*`, `gpt-*`, or other non-Gemini slugs | In T3 Code, run the real cross-provider seat via `delegate_task` using a model listed by `orchestrator_capabilities`. In standalone Antigravity, use `Model: "inherit"` and say so. |
| `auto` or `inherit-parent` | `Model: "inherit"` (default). |
| The `pstack-models.mdc` rule, `~/.cursor/rules/pstack-models.mdc` | `~/.gemini/config/rules/pstack-models.md` (when `GEMINI_HOME` is set, `$GEMINI_HOME/config/rules/pstack-models.md`, which T3 Code setups symlink to `~/.gemini/config/`). If absent, check `~/.claude/rules/pstack-models.md` as a fallback; if neither exists or the role line is missing, use the skill default mapped through this table. |
| A role value `<model> <effort>` | Map to `Model` on `invoke_subagent`, or to `target.model` and `target.options` on `delegate_task` in T3 Code. |

## setup-pstack

Follow `setup-pstack` with these changes:

- Detect. Use the Gemini models listed by `agy models` and the `invoke_subagent` `Model` schema. When running inside T3 Code, also call `orchestrator_capabilities` once so real cross-provider models (Claude, Codex, Gemini) are detected for panel roles.
- Defaults. Map Cursor slugs with the Models table. For standalone Antigravity, map non-Gemini panel slots to available Gemini models or `inherit-parent`; inside T3 Code, keep multi-provider panels using the detected provider slugs.
- Write. Write `~/.gemini/config/rules/pstack-models.md` with no frontmatter, then the comment lines, the `# defaults: 3` line, the `# budget` line, and one line per role. Overwrite the whole file. Never put role lines in `AGENTS.md` or `GEMINI.md`.

## Paths

| Cursor | Antigravity |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.agents/skills/`, `~/.gemini/config/skills/` |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `~/.gemini/config/plugins/`, `plugin.json` (or `.antigravity-plugin/plugin.json`) |
| `.cursor/rules/*.mdc`, always-applied rules | `AGENTS.md`, `GEMINI.md`, `.agents/rules/*.md`, or plugin `rules/AGENTS.md`. Antigravity never reads `.mdc` files. |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | `<pstack>/<path>` when that file exists. Read the local copy and never fetch it. Give the user the URL when they need a link. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` (compact) and `transcript_full.jsonl`, where `<appDataDir>` defaults to `~/.gemini/antigravity-cli` or `$ANTIGRAVITY_APP_DATA_DIR` in T3 Code. |

## Cursor-only features

Antigravity has no Cursor Automations, Bugbot, Cursor cloud agents, or built-in PR tool. When a step needs one, put one line in your reply, `Skipped in Antigravity: <step>. <reason>.`, then continue to the next step. Do not stop, ask, or retry. When a later step needs what the skipped step made, such as a URL or a key, leave a placeholder and name it in the line.

| Cursor | Antigravity |
| --- | --- |
| Cursor Automations: routines, `update_state` routine calls, `api2.cursor.sh/automations` webhooks, routine wakes, and `SendToUser` secret requests | Skip with the line. |
| Bugbot | Bugbot comments on a GitHub PR are ordinary review threads, so triage them with `gh` or T3 Code PR tools. Skip a step that starts, waits for, or configures Bugbot when the PR has no Bugbot check or comment. |
| Cursor cloud agents | `environment: "cloud"` maps to `Workspace: "share"` / `"branch"` or `delegate_task` with `isolation: "worktree"`. Skip a step that needs the cloud agent dashboard or remote machine itself. |
| A built-in PR tool | Use `gh` or T3 Code `pull_request_*` tools when available. That is not a skip, so write no line. |
