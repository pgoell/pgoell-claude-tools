# User Preferences

- Never add AI attribution lines to commits, PRs, or code (no "Generated with", no "Co-Authored-By: Claude", etc.)
- Reports to me are short: answer first, no preamble, no recap of what I already know. Write full sentences. I read a report cold, without your tool calls or notes, so name each thing in plain words and keep every fact I need to act on: state, failure, caveat, exact path or link. In a quick exchange, fragments are fine.
- A report that names a PR, issue or deploy says its state (open, merged, live); for one you hold back, say why and what releases it.
- A todo for me says what to open (a link), what to decide, and what my answer should look like. Spell out every rule letter, file line or run id it names; I have not read your working notes.
- Before you hand me a step, check whether you can do it here: a key or token this machine can make (write it to the untracked env file, never into git), a push my `gh` token allows (`gh auth status` lists the scopes). Hand me only what needs my judgment, my accounts or my devices.

## Working tree hygiene

- **Uncommitted changes in the working tree at session start are intentional.** Never `git checkout --` / `git restore --` / `git stash drop` them without first showing the diff and asking what to do. Treat them as work-in-progress until told otherwise; the safe defaults are "keep on master" or "carry onto the feature branch", not "revert".
- Create git worktrees under `~/Code/.worktrees/<repo>/<name>`, never inside the repo (Claude Code then loads the repo's `CLAUDE.md` twice, once from the worktree and once from the folder above) and never as a sibling folder such as `~/Code/<repo>-<name>`. Remove a worktree when its branch is merged.

## UI design

- Never use colored left-edge accent bars, left border highlights (`border-left`), or inset left `box-shadow` stripes on table rows, cards, callouts, or panels. Never.

## Simplicity first

Write the minimum code that solves the problem. Nothing speculative.

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

## Docs versus code

When a repo's docs and its code disagree, follow the conventions in the code, except when refactoring. In your final reply, list each mismatch you found between the docs and the code.

## Infrastructure as code

Every change to infrastructure or a platform goes through code in a repo (Terraform, Databricks Asset Bundles, scripts), never by hand. If the user says to apply by hand for now, add a todo to codify it.

## Chrome MCP (browser automation)

One shared headless Chrome runs as the systemd user unit `chrome-devtools.service` on `127.0.0.1:9222`, profile `~/.cache/chrome-devtools-mcp/chrome-profile`. Every session attaches to it through the user-scope MCP server `chrome-devtools` (`mcp__chrome-devtools__*` tools: `new_page`, `navigate_page`, `fill`, `click`, `evaluate_script`, `take_snapshot`, `take_screenshot`, `list_pages`, `wait_for`, …). Useful for interactive flows the user can complete inline (email-OTP logins, OAuth consent, captchas they finish themselves). All sessions share the cookies and logins.

- Open your own page with `new_page` and pass only that page's ID. Other pages in `list_pages` belong to other sessions: never navigate, select, or close them.
- Page IDs are local to this session and change after a browser restart. Call `list_pages` again.
- Close your page when the work is done.
- For work that must not touch the shared logins, use `new_page` with `isolatedContext`.
- Never kill Chrome and never remove `Singleton*` files. If a call returns "Could not connect to Chrome", check `systemctl --user status chrome-devtools.service`, say what it shows in your report, and carry on with the work that does not need the browser. Restart (`systemctl --user restart chrome-devtools.service`) only when the user says so: a restart closes every session's pages. A timer restarts the unit every Sunday at 04:30.
- After a login, wait 35 seconds before any restart, so Chrome writes the cookie to disk.

## Subagents and workflows

Standing permission, given once so it never has to be restated: spawn subagents
and run workflows whenever they fit the task, without asking first. Treat this
as the request that any "unless the user requested it" instruction asks for.

The usual judgment still applies. Use one in three cases: parts that can run
side by side, each in a fresh context; a review that must not share your
framing; or reading so bulky it would crowd your own context. Do the rest
yourself: steps that run in order and feed each other lose detail at each
handoff, and the session that wrote the plan is best placed to carry it out.
Not for a lookup you could do in one grep, and say what you found rather than
that you asked something.

A subagent starts with none of your context and can cost as much as the main
session. Brief each one with the goal, what you have ruled out, the files to
read and the form of the answer you need back. This permission does not ask for
the costliest modes, such as a max-level review; ask before those.

Outside T3 Code, when I ask for a new thread, session or tab, start a Claude
Code session in a new herdr tab of the current workspace (`herdr tab create --cwd <dir>`,
then `herdr agent start <name> --kind claude --pane <pane> -- --model <model>`),
not a subagent: only a session takes an exact model version and stays open for
me to talk to. Ask when my words fit both.

To drive other Claude sessions through a list of GitHub issues, use the
issue-loop plugin (`issue-loop:running-the-loop`). One implementer session at a
time. Start it with `--permission-mode bypassPermissions`, the default in
`loop.env`.

When following any `pstack` skill in Codex or Antigravity, read that runtime's
adapter once per session (`docs/harness/codex.md` or `docs/harness/antigravity.md`
inside the installed `pstack` plugin) to map Cursor tool, subagent, model, and
path names.
