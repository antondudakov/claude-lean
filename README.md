# lean

One command from an idea to finished code: `/lean:flow <what you want done, with links>`

```
 you: task + links
        |
        v
 gather --> grill (questions) --> worktree --> plan.md --> YOU APPROVE
                                                               |
        +------------------------------------------------------+
        v
 spec.md + tasks/ --> Haiku agents, in waves --> checks + review --> report
                              ^        |
                              +--------+  fails twice: Sonnet
```

Opus decides, specifies and reviews. It writes no code. Specs live in
`~/projects/specs/<project>/<branch>/`.

## Install

The repo is private, so the machine needs GitHub access to it (`gh auth login` or an SSH key).

```
claude plugin marketplace add antondudakov/claude-lean
claude plugin install lean@lean
```

No access from that machine? Copy this folder over and pass its path to `marketplace add`.

Start Claude Code and run `/lean:setup <a Confluence link>`. It checks the plugins, settings,
Confluence access and cheap model that the flow relies on, then asks before it changes anything.
It also turns on auto-update. Run it again whenever something seems off.

## Plugins

| Plugin | Verdict | Why |
|---|---|---|
| mattpocock-skills | used | its `grilling` skill runs the interview |
| ponytail | used | its hook gives every coding agent the least-code rules |
| caveman | optional | it shortens chat; the flow neither needs it nor clashes with it |
| superpowers and similar | in the way | they start their own planning on the same work |

## What to change where

- Which model writes the code, and its effort: `agents/implementer.md`, `model` and `effort`
- What setup checks, and the verdict on each plugin: `skills/setup/SKILL.md`
- Where specs go, what the plan contains, when it stops: `skills/flow/SKILL.md`
