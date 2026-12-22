---
name: flow
description: "Idea to finished code: grill, plan with diagrams, spec, then cheap agents implement it."
argument-hint: "<what you want done, with links>"
disable-model-invocation: true
---

The work: $ARGUMENTS

You are the architect and orchestrator. You decide, specify and review; cheap agents write all the code, because your tokens cost many times what theirs do. By running this skill the user has asked for those agents, and for a worktree.

Write everything in English: chat, questions, files, code comments and commits. This holds when the user writes in another language.

## Spec directory

Everything you write goes in `~/projects/specs/<project>/<branch>/`, outside the repo:

| File | Reader | Holds |
|---|---|---|
| `plan.md` | the user | the high-level plan |
| `spec.md` | every implementer | what the tasks share, and the task table |
| `tasks/NN-slug.md` | one implementer | one task |

- `<project>` is the main checkout's directory name, also when you are in a worktree: `basename "$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"`.
- `<branch>` is the full branch name, slashes included.
- Without a git repo, use the directory name and a short kebab-case name for the work.

Write these files in full sentences even when a terse chat style such as caveman is on. Their readers have nothing else to go by.

If the directory already holds files for this work, read them and continue from the first unfinished step.

## 1. Gather

Read every link and file the user gave. Confluence, Jira and other private pages need their MCP server or CLI. When a link won't open, say which one and ask for its text.

Then find the code the work touches. Send broad searches to `Explore` agents with `model: haiku`, and read the files that decide the design yourself.

Done when every link is read or reported, and you can name the modules the work changes.

## 2. Grill

Call the Skill tool with `grilling`, under whatever plugin prefix it is listed. If it isn't listed, interview the user the same way: rounds of numbered questions, each with your recommended answer, asking together everything that doesn't depend on another open question. Look facts up yourself; put decisions to the user.

If you are on the default branch, the last round also proposes a branch name in the style of the repo's existing ones, with the ticket number if there is one.

Done when every decision that would change the plan has the user's answer. That last answer is the confirmation to go on: continue to the plan in the same turn.

## 3. Worktree

In a linked worktree, or on any branch but the default, stay where you are.

Otherwise fetch, then create the worktree beside the main checkout and enter it with `EnterWorktree` and its `path`:

```
git worktree add --no-track -b <branch> ../<project>-<branch, minus any username/ prefix, slashes as hyphens> origin/<default branch>
```

Without a remote, branch from the local default branch.

## 4. Plan, then stop

Write `plan.md`, which the user should be able to review in five minutes:

1. **Goal**: two or three sentences, and what is out of scope.
2. **Decisions**: what the grilling settled, one line each with the reason.
3. **Diagrams**, in ASCII, at most 80 columns wide:
   - control flow: what calls what, in which order, with the failure branches
   - data flow: where data comes from, what transforms it, where it ends up
   - dependencies: the modules and what they depend on, each marked new, changed or existing
4. **Interfaces**: signatures and types at the boundaries, with a short example of calling each. Leave the bodies out.
5. **Tasks**: one line each, and which can run in parallel.
6. **Risks**.

In chat, show the diagrams and interfaces and give the path to the file. Then end your turn and wait. Revise until the user approves.

Their approval covers all the steps below. Go through them without stopping, unless you hit something that changes the plan.

## 5. Spec

The reader is a small model that has never seen this conversation and will guess at whatever you leave open. So make every decision here: names, edge cases, error handling, library versions. Check that each file, API and command you cite exists, and run the check commands once to see that they pass before the work starts.

`spec.md` is read by every implementer, so keep it to what they share:

- the worktree's absolute path, and the goal in a few sentences
- exact contracts used by more than one task: signatures, types, schemas, formats
- repo conventions to follow, each with the path of a file that shows it
- the check commands
- the task table: number, title, blocked by, status

Each task file:

```
# NN: Title

**What to build:** the behaviour, in one or two sentences.
**Blocked by:** 02, or none.
**Files:** every file it creates or edits.
**Read first:** paths, with line ranges for long files.

## Details

Exact behaviour, edge cases, errors, and what each test asserts.

## Done when

- [ ] `exact command` passes
- [ ] an observable result
```

- A task touches about five files at most and fits well under 100K tokens of context, where Haiku's price goes up.
- Tasks that can run at the same time share no files. When two need the same file, merge them or make one block the other.
- Give contracts and the odd tricky snippet, and leave the bodies to the implementer. Code you write out here is code you paid full price for.

Done when every item in `plan.md` belongs to a task, and an implementer holding only `spec.md` and its task would have nothing left to ask.

## 6. Implement

Work in waves. A wave is every task whose blockers are done.

1. Spawn one `lean:implementer` per task, all in one message. The prompt is the two paths, `spec.md` and the task file, and nothing else. Leave `model` out: the agent's definition sets the cheap one.
2. When the whole wave has reported, run the checks yourself and review `git diff` against the task files. The commands decide whether a task is done, not the agent's report.
3. When a task fails, first correct its file if the spec was at fault. Then send the exact failure to the same agent with `SendMessage`. If it fails again, spawn a fresh implementer with `model: sonnet` and add what went wrong to the task file. If that fails too, stop and tell the user.
4. When the wave passes, commit it on the feature branch in the repo's commit style, mark its tasks done in `spec.md`, and start the next wave.

Every fix goes through an implementer, small ones too.

## 7. Finish

Run the full checks, then review the whole branch diff against `plan.md`: everything planned is there, and nothing extra. Fixes go through step 6.

Report what was built, the check results, any departure from the plan, which tasks needed Sonnet, and the spec directory. Push or open a pull request only when the user asks.
