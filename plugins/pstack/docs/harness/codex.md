# pstack in Codex

pstack skills use Cursor names. In Codex, read this file once per session, then map each Cursor name in a skill with the tables below. `<pstack>` means the installed pstack plugin directory that holds `skills/` and `docs/` (for example `~/.codex/plugins/cache/pgoell-claude-tools/pstack/<version>`). If a Cursor field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| Cursor | Codex |
| --- | --- |
| `Task` | `spawn_agent` for native Codex subagents (collect results with `wait`). In T3 Code, use `delegate_task` when targeting another provider, a non-OpenAI model, or an isolated worktree. |
| `AskQuestion` | `request_user_input` when the session offers it. Otherwise ask directly in plain text. |
| Open a todolist, or copy steps into the todolist tool | `update_plan` when available. Otherwise keep the checklist in your reply and update it at each phase. |
| Run another pstack skill (`/name` or "the **name** skill") | Read `<pstack>/skills/<name>/SKILL.md` and follow it. When you tell the user to invoke one in Codex, write `$<name>`. |
| `Grep`, `Glob` | Shell command (`exec_command`) with `rg` and `fd` (or `find`). |

## Subagent fields

| Cursor | Codex |
| --- | --- |
| `subagent_type: generalPurpose` | `agent_type: "default"` (or omit `agent_type`). |
| `poteto-agent`, `comment-sicko` | Codex plugins install skills only, not agent definitions. Read `<pstack>/agents/<name>.md` and paste its instructions into the `spawn_agent` prompt (or `delegate_task` brief in T3 Code). |
| The `model:` line in `poteto-agent`'s file | It holds a Cursor slug. Map it with the Models table before passing `model` and `reasoning_effort`, so that slug never reaches the API. |
| `readonly: true` | `agent_type: "explorer"`, plus "do not edit files" in the prompt, and verify `git status` afterward. |
| `readonly: false` | `agent_type: "worker"` or `"default"`. |
| `environment: "cloud"` | In T3 Code, use `delegate_task` with `isolation: "worktree"`. In standalone Codex, create a git worktree under `~/Code/.worktrees/<repo>/<name>` and pass its path in the brief. |
| `environment: "local"` | Omit (`isolation: "shared"` in T3 Code). |
| `cloud_base_branch: <b>` | Instruct the worker to check out `<b>` in its worktree before editing. |
| `run_in_background: true` | `spawn_agent` runs asynchronously; launch parallel calls in one turn and wait for them with `wait`. In T3 Code, `delegate_task` defaults to `mode: "async"`. |
| `resume` | `send_input` to a live child agent, or spawn a new agent with the earlier output pasted into its prompt. |
| `file_attachments` | List absolute file paths in the prompt. |

## Models

| Cursor | Codex |
| --- | --- |
| `gpt-*` slugs with a trailing effort, such as `gpt-6.3-astra-high` | Split into `model` and `reasoning_effort` (`low`, `medium`, `high`, `xhigh`) accepted by `spawn_agent` or `config.toml`. |
| `claude-*`, `gemini-*`, or other non-OpenAI slugs | In T3 Code, run the real cross-provider seat via `delegate_task` using a model listed by `orchestrator_capabilities`. In standalone Codex, omit `model` so the agent runs on the session model and say so. |
| `auto` or `inherit-parent` | Omit `model` and `reasoning_effort`. |
| The `pstack-models.mdc` rule, `~/.cursor/rules/pstack-models.mdc` | `~/.codex/pstack-models.md`. Read it on demand at the start of a pstack workflow. If absent, check `~/.claude/rules/pstack-models.md` as a fallback; if neither exists or the role line is missing, use the skill default mapped through this table. Never write markdown into `~/.codex/rules/`, which holds Codex Starlark exec-policy rules. |
| A role value `<model> <effort>` | Pass `model` and `reasoning_effort` on `spawn_agent`, or map to `target.model` and `target.options` on `delegate_task` in T3 Code. |

## setup-pstack

Codex does not auto-load `~/.codex/rules/*.md` as prompt instructions (`~/.codex/rules/` is for Starlark exec policies). Follow `setup-pstack` with these changes:

- Detect. Use the OpenAI models available in `~/.codex/models_cache.json` (or `codex` config). When running inside T3 Code, also call `orchestrator_capabilities` once so real cross-provider models (Claude, Gemini, Codex) are detected for panel roles.
- Defaults. Map Cursor slugs with the Models table. For standalone Codex, map non-OpenAI panel slots to available Codex models or `inherit-parent`; inside T3 Code, keep multi-provider panels using the detected provider slugs.
- Write. Write `~/.codex/pstack-models.md` with no frontmatter, then the comment lines, the `# defaults: 3` line, the `# budget` line, and one line per role. Overwrite the whole file. Never put role lines in `AGENTS.md` or `~/.codex/rules/`.

## Paths

| Cursor | Codex |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.agents/skills/`, `~/.codex/skills/` |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `~/.codex/plugins/`, `.codex-plugin/plugin.json` |
| `.cursor/rules/*.mdc`, always-applied rules | `AGENTS.md` (project root or `~/.codex/AGENTS.md`). Codex never reads `.mdc` files. |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | `<pstack>/<path>` when that file exists. Read the local copy and never fetch it. Give the user the URL when they need a link. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | `~/.codex/sessions/` (rollout JSONL files, indexed in `~/.codex/session_index.jsonl`). Read only sessions matching the current workspace. |

## Cursor-only features

Codex has no Cursor Automations, Bugbot, Cursor cloud agents, or built-in PR tool. When a step needs one, put one line in your reply, `Skipped in Codex: <step>. <reason>.`, then continue to the next step. Do not stop, ask, or retry. When a later step needs what the skipped step made, such as a URL or a key, leave a placeholder and name it in the line.

| Cursor | Codex |
| --- | --- |
| Cursor Automations: routines, `update_state` routine calls, `api2.cursor.sh/automations` webhooks, routine wakes, and `SendToUser` secret requests | Skip with the line. |
| Bugbot | Bugbot comments on a GitHub PR are ordinary review threads, so triage them with `gh` or T3 Code PR tools. Skip a step that starts, waits for, or configures Bugbot when the PR has no Bugbot check or comment. |
| Cursor cloud agents | `environment: "cloud"` maps to a worktree, as in Subagent fields. Skip a step that needs the cloud agent dashboard or remote machine itself. |
| A built-in PR tool | Use `gh` or T3 Code `pull_request_*` tools when available. That is not a skip, so write no line. |
