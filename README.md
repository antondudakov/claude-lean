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

Then let Claude write specs without asking each time, in `~/.claude/settings.json`:

```json
{ "permissions": { "additionalDirectories": ["~/projects/specs"] } }
```

Start with `claude --model opus --effort high`. To get later changes:
`claude plugin marketplace update lean && claude plugin update lean@lean`.

Works best with a `grilling` skill installed (mattpocock-skills has one); without
it, the flow interviews you by its own short rules.

## What to change where

- Which model writes the code, and its effort: `agents/implementer.md`, `model` and `effort`
- Where specs go, what the plan contains, when it stops: `skills/flow/SKILL.md`
