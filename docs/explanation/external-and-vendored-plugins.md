---
type: Explanation
title: External and vendored plugins
description: The difference between plugins kept in this repository and entries that point at an upstream repository, and what each means for you as a user.
tags: [upstream, licensing, ports, ponytail, emil, taste-skill, vercel, evals]
status: stable
---

# External and vendored plugins

The marketplace lists two kinds of plugin. Most live in this repository under `plugins/<name>/`. Six are only an entry in the marketplace file that points at someone else's repository.

## Vendored plugins

A vendored plugin's files sit in this repository. Every change to it goes through a pull request here, bumps its version, and passes the checks in CI. When you install it you get the files as they were at the commit your marketplace points to.

## External plugins

`ponytail`, `emil`, `taste-skill`, `vercel`, `unslop`, `evals` and `cursor-team-kit` have no folder under `plugins/`. Their marketplace entries hold a git URL:

| Plugin            | Upstream                                                                        | Runtimes              |
| ----------------- | ------------------------------------------------------------------------------- | --------------------- |
| `ponytail`        | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)           | Claude Code and Codex |
| `emil`            | [emilkowalski/skill](https://github.com/emilkowalski/skill)                     | Claude Code           |
| `taste-skill`     | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)                 | Claude Code and Codex |
| `vercel`          | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)         | Claude Code           |
| `unslop`          | [heydamir/unslop](https://github.com/heydamir/unslop)                           | Claude Code           |
| `evals`           | [ai-evals-course/evals-skills](https://github.com/ai-evals-course/evals-skills) | Claude Code and Codex |
| `cursor-team-kit` | [cursor/plugins](https://github.com/cursor/plugins/tree/main/cursor-team-kit)   | Claude Code           |

The first four are MIT licensed; `unslop` is CC BY 4.0, whose credit stays in the upstream files this repo links to; `evals` is Apache 2.0; `cursor-team-kit` is MIT. This shape fits when an upstream is permissive and you want its whole surface (skills, commands, hooks) as its author ships it, not a copy of the skill text.

None of the entries pins a commit or a version. When you refresh the marketplace you get whatever the upstream's `main` holds that day. That has three consequences:

- You get fixes and new skills without waiting for a release here.
- Code you have not reviewed runs on your machine after a refresh. `ponytail`, for example, ships hooks that run in every session. If that matters to you, read the upstream change before you update.
- This repository's rules (the dash lint, the version lockstep, the frontmatter checks) do not cover upstream files, because none are copied here.

`emil`, `vercel` and `unslop` are Claude Code only: they ship no plugin manifest at all. `taste-skill` shipped no Codex manifest when it was added; upstream added one on 2026-10-13, and the Codex marketplace has listed it since 2026-10-18.

`cursor-team-kit` takes three skills of a larger upstream plugin, because `pstack` names them and does not ship them. They cannot go into the `pstack` mirror: a change there needs a version above upstream's, which the next sync would undo. The entry points `git-subdir` at upstream's `skills/` folder and lists the three. With the path one level up, Claude Code loads all 18 skills, because the `skills` list adds to the default `skills/` folder and does not replace it.

## Synced mirrors

`pstack` has a folder under `plugins/` that no one edits by hand except for its runtime adapters. `mise run sync-pstack` copies [cursor/plugins](https://github.com/cursor/plugins) `harness/pstack/claude-code` (the Claude Code tree upstream generates from `pstack/`, MIT, copyright Lauren Tan) into `plugins/pstack/` at a commit, adds the `.codex-plugin/plugin.json` upstream lacks, preserves the Codex and Antigravity adapters (`docs/harness/codex.md`, `docs/harness/antigravity.md`, `rules/AGENTS.md`), writes `NOTICE` with the commit, sets the version and skill count from upstream in `.claude-plugin/marketplace.json` and `AGENTS.md`, and regenerates the Cursor manifests. The `Sync pstack mirror` workflow runs it every Monday and opens or updates one pull request when upstream changed.

A git-URL entry was tried first (2026-11-22) and reached Claude Code only: Codex installs a git folder only when it holds a Codex manifest, and the skills CLI offers only local entries. A mirror reaches all four (Claude Code, Codex, Cursor, the skills CLI), and the owner asked that every entry support all of them. The cost:

- The mirror lags upstream by up to a week, or until the sync pull request merges.
- The bytes are upstream's, so this repo's text rules skip `plugins/pstack/`: file size, fan-out, dprint and typos exclude it, and the model-invocation check passes over it (most pstack skills are slash-command only). It still holds U+2014 dashes, accepted as upstream debt.
- The version lockstep still applies. A sync pull request whose upstream changed files without a new version fails the version check, which is the cue to read the change.
- The skills CLI and Codex copy skills only, so the `comment-sicko` and `poteto-agent` subagents exist only in Claude Code and Cursor.

## Ports with attribution

A port copies upstream files into this repository and records where they came from. The upstream license decides the paperwork: a `LICENSE`, a `NOTICE` that maps each copied file to its source and commit, and a Credits section in the plugin's README.

- [`diagrams`](../../plugins/diagrams/NOTICE): vendors the archify engine (MIT) and adapts design values from Cocoon AI's architecture diagram generator (MIT).
- [`agent-system-management`](../../plugins/agent-system-management/NOTICE): `improving-instructions` and `capturing-session-learnings` from Anthropic's claude-md-management plugin, and `creating-skills`, with its eval viewer, from Anthropic's skill-creator skill, both Apache 2.0. Smaller parts of `creating-skills` adapt MIT skills by Matt Pocock, Jesse Vincent and swyx.
- [`writing`](../../plugins/writing/NOTICE): the cases and protocol of the skill comparison in `judge/`, from Addy Osmani's Clarity, MIT. The rewrite and review routes of `ghostwrite` adapt Clarity's ideas in this repository's own words.

Ports also replace em-dashes and en-dashes with other punctuation, and each `NOTICE` lists the substitutions made, so a later diff against upstream can be repeated.

When a ported skill's upstream later becomes a permissive repository with its own plugin, the port gives way to an external entry. That happened with `emil`.

Which files each license shape needs, and why, is in [Ports and licenses](/explanation/ports-and-licenses.md). [External and deprecated plugins](/reference/conventions/external-and-deprecated-plugins.md) states the rules in short.

## External plugins are referenced by git URL, not vendored

A marketplace entry may point at an upstream repo instead of a local `plugins/<name>/` folder. Both runtimes support this. Claude Code accepts `github`, `url`, `git-subdir`, and `npm` source objects; Codex accepts `url` (plugin at the repo root) and `git-subdir` (plugin in a subfolder); each takes optional `ref` and `sha` pins.

`ponytail` (2026-08, `DietrichGebert/ponytail`, MIT) was the first: `{"source": "url", "url": "https://github.com/DietrichGebert/ponytail.git"}` in both marketplace files, unpinned on purpose so `/plugin marketplace update` tracks upstream `main`. Choose this shape over a port when the upstream is permissively licensed, ships a plugin manifest at its repo root for both runtimes, and you want its whole surface (skills, commands, hooks), not just the skill bodies.

Four consequences:

1. Both CI checks skip the entry. `check-plugin-versions` builds its work list from `git diff -- plugins/`, and `validate-plugin-schema` globs `plugins/*/.codex-plugin/plugin.json`. So no version lockstep applies, and the marketplace entry carries no `version` field (a pinned number would go stale on every upstream release).
2. This repo's conventions do not govern upstream bytes. The dash lint, the shipped-code rule, and the frontmatter rules apply only to files vendored here.
3. The port attribution files (`LICENSE`, `NOTICE`, README Credits) do not apply, because nothing is copied. The plugin's page under `docs/reference/plugins/` still names the upstream and its license.
4. Unpinned means upstream code runs on refresh without review. That is a supply-chain choice to make on purpose; pinning with `sha` is the remedy when it matters.

The docs sites for a new plugin still apply, minus any `plugins/<name>/README.md`, since there is no local folder.

Two later entries (2026-10) broke the both-runtimes condition and went into `.claude-plugin/marketplace.json` only, with [Runtimes](/reference/runtimes.md) saying why, the same shape `prose-styles` uses. `taste-skill` (`Leonxlnx/taste-skill`, MIT, added for trial) shipped only `.claude-plugin/plugin.json`. Upstream added `.codex-plugin/plugin.json` on 2026-10-13, so on 2026-10-18 it joined `.agents/plugins/marketplace.json` as well. `emil` (`emilkowalski/skill`, MIT) ships no manifest at all, so its entry sets `"strict": false`: the marketplace entry serves as the manifest and Claude Code finds `skills/` by convention. A third, `vercel` (`vercel-labs/agent-skills`), has the same no-manifest shape. Its license is MIT per the repo README and skill frontmatter, with no `LICENSE` file; that is fine for a linked plugin because nothing is vendored, but a port would need the LICENSE file read first. `unslop` (`heydamir/unslop`, CC BY 4.0, license read from its `LICENSE`) followed on 2026-11-02 in the same no-manifest shape, after it beat `taste-skill` on one trial screen by keeping the existing brand; both stay, because `taste-skill` also builds new pages. `evals` (`ai-evals-course/evals-skills`, Apache 2.0, by Shreya Shankar and Hamel Husain) joined on 2026-11-22 in the `ponytail` shape: its root holds both manifests, read with its `LICENSE` at commit `80d5f7b`, so it is in both marketplace files. Its entry keeps the upstream plugin name `evals`.

Claude Code names a plugin skill after its folder, not its frontmatter `name:`. This was checked at install: taste-skill's `skills/taste-skill/` with `name: design-taste-frontend` loads as `taste-skill:taste-skill`. So docs name external skills by folder. Codex takes the frontmatter `name:` instead: an install on 2026-10-18 showed the same skill as `taste-skill:design-taste-frontend`. So the taste-skill page lists the Codex names beside the Claude Code ones. Upstream skills with `disable-model-invocation: true` (three in `emil`) run only as slash commands.

`emil` replaced a vendored copy of `emil-design-eng` in the `frontend-design` plugin, which then retired; its Anthropic skill went to `deprecated` 0.4.0, superseded by `taste-skill:taste-skill` (in Codex, `taste-skill:design-taste-frontend`). Prefer this swap whenever a vendored port's upstream becomes a permissively licensed repo.
