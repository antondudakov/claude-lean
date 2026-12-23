---
name: setup
description: "Get this machine ready for /lean:flow: install and update what it uses, switch off what gets in its way."
argument-hint: "[a Confluence link to test]"
disable-model-invocation: true
---

Get this machine ready for `/lean:flow`. The user can run this again at any time, so report what is already right and offer to change only the rest.

Write everything in English, even when the user writes in another language.

Confluence link to test: $ARGUMENTS

## 1. Check

Change nothing in this step. Run every check, so the user gets one complete list.

### Plugins

`claude plugin list --json` shows what is installed, and `claude plugin marketplace list` shows the sources.

| Plugin | Source | Verdict | Why |
|---|---|---|---|
| `lean` | `antondudakov/claude-lean` | used | this plugin |
| `mattpocock-skills@claude-plugins-official` | `anthropics/claude-plugins-official` | used | its `grilling` skill runs the interview |
| `ponytail@ponytail` | `DietrichGebert/ponytail` | used | its hook gives every implementer the least-code rules |
| `caveman@caveman` | `JuliusBrussee/caveman` | optional | it shortens chat; the flow neither needs it nor clashes with it |

- **Used**: should be installed, enabled, up to date and updating by itself. A `grilling` or `ponytail` skill installed some other way, such as a folder in `~/.claude/skills`, also counts as installed. Say that such a copy won't update by itself.
- **Optional**: say what it does and let the user keep it or switch it off.
- **In the way**: any other plugin or skill that starts its own planning, spec or implementation process without being asked, because it competes with the flow for the same work. `superpowers` is one: its brainstorming skill claims all new work. Judge the rest by the skill descriptions in this session and by what their SessionStart hooks add. A skill that only the user can start is not in the way.

Auto-update is on by default for Anthropic's own marketplaces and off for the others. It is on where `extraKnownMarketplaces.<name>.autoUpdate` is `true` in `~/.claude/settings.json`.

### Settings

- `permissions.additionalDirectories` in `~/.claude/settings.json` includes `~/projects/specs`.
- The model is `opus` and its effort is `high`. Effort is saved per model under `modelSettings`.
- These environment variables are unset. Run `printenv <name>` for each, one per call; no output means unset. Printing the whole environment would show secrets.
  - `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` makes agents ignore the cheap model
  - `CLAUDE_CODE_EFFORT_LEVEL` overrides the effort setting
  - `DISABLE_AUTOUPDATER`, `DISABLE_UPDATES` and `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` stop plugin updates

### Cheap model

Spawn one `lean:implementer` with the prompt `Setup check: there is no task. Reply "ok" and stop.` Then read `message.model` in its transcript, `~/.claude/projects/*/${CLAUDE_SESSION_ID}/subagents/agent-<id>.jsonl`. It should be a Haiku model. What the agent says about itself is not evidence.

### Confluence

Open the link above with whichever connected tool can read it. Without a link, look for a connected Confluence or Atlassian tool, and ask for a link in the next step. It works only when real page text comes back.

## 2. Propose

Show one table: what you checked, what you found, and the change you suggest. Put what is already right in a single line below it.

Suggest switching plugins off with `claude plugin disable`, which keeps them installed, because the user may need them for other work. Then ask which changes to make, and end your turn. If there is nothing to change, say so and finish.

## 3. Apply

Make the changes the user approved, and only those.

- Install: `claude plugin marketplace add <source>`, then `claude plugin install <plugin>@<marketplace>`.
- Update: `claude plugin marketplace update <marketplace>`, then `claude plugin update <plugin>@<marketplace>`.
- Settings: edit `~/.claude/settings.json` and keep everything else in it. For auto-update, add `"autoUpdate": true` beside `source` in the marketplace's entry.
- `lean` is a private repo, so its background updates need a GitHub login that never prompts. If updating its marketplace fails, have the user run `gh auth login` and `gh auth setup-git`.
- Confluence: ask whether it is Atlassian Cloud or self-hosted, look up the current connector for that kind, and give the user the command. They do the sign-in.
- If the company's policy blocks a marketplace, report it and move on. The flow works without `grilling` and `ponytail`: it has its own short interview rules, and implementers just lose the least-code rules.

Done when every approved change has been checked again and shown to work, or is reported with the reason it doesn't. Finish by telling the user to restart Claude Code, then start with `/lean:flow <task + links>`.
