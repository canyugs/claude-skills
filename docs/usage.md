# Usage

How to actually use `handoff-push` and `handoff-pull` in day-to-day work.

## Prerequisites

- You are inside a git working tree.
- The repo has an `origin` remote you can push to.
- That's it. The skills do not read env vars, auth tokens, or anything outside the repo.

## `handoff-push` — parking your work

### When to use

- Switching to another machine mid-task.
- Stopping for the day with half-done work you don't want to lose context on tomorrow.
- Handing a topic to a teammate with enough context to continue without a 1:1.

### How to invoke

Any of these will trigger the skill:

- "handoff this session"
- "park this to another machine"
- "hand over this topic"
- Explicit: `/claude-skills:handoff-push`

### What it does

1. Picks a topic name (default: strips common prefixes like `can/`, `fix/`, `pla-NNNN-` from your current branch — overridable).
2. If your working tree is dirty, commits a `wip: handoff snapshot` on your **current** branch first, so nothing is lost.
3. Creates or fast-forwards `handoff/<topic>` from current HEAD.
4. Writes `.handoff/notes.md` summarising the session (see schema below).
5. Commits and pushes `handoff/<topic>` to origin.
6. Returns you to your original feature branch.
7. Prints pickup instructions for the other end.

### `.handoff/notes.md` schema

```markdown
# Handoff: <topic>

**Parent branch:** <original feature branch name>
**Last handoff:** <ISO timestamp>

## Current status

2–4 sentences. What's done, what's pending, what's broken.
Reference file paths + line numbers where helpful.

## Next steps

1. Concrete action — include the command if there is one.
2. ...

## Related

- PR: <URL or "none yet">
- Linear: <ticket ID and URL>
- Other handoff branches: <siblings, if any>

## Key decisions this session

- Things a cold reader wouldn't get from git log — tradeoffs, rejected alternatives, why-not-X.
```

## `handoff-pull` — picking up where you left off

### When to use

- New session on a different machine.
- Fresh conversation on the same machine after context loss.
- Taking over a topic another teammate parked for you.

### How to invoke

- "pick up the handoff"
- "continue from the other machine"
- "resume handoff/pla-1188"
- Explicit: `/claude-skills:handoff-pull`

### What it does

1. `git fetch --all --prune`.
2. If you didn't name a branch, lists `handoff/*` branches sorted by recency and asks which.
3. Checks out the branch (creates a local tracking branch if needed).
4. Reads `.handoff/notes.md` and briefs you in two short paragraphs: current state + proposed next action.
5. Waits for your confirmation before taking any action beyond reading.

## Lifecycle

```
┌───────────────┐   push    ┌──────────────────────┐   pull    ┌───────────────┐
│ Feature branch│ ────────► │ handoff/<topic>      │ ◄──────── │ Any machine / │
│ (your work)   │           │ (snapshot + notes.md)│           │ fresh session │
└───────────────┘           └──────────────────────┘           └───────────────┘
                                      │
                                      │ when topic is done
                                      ▼
                            git push origin --delete handoff/<topic>
                            git branch -D handoff/<topic>
```

Handoff branches are **scratch**. Do not merge them to main. Delete them when the feature branch they track has landed.

## What the skills do NOT do

- Do not touch env vars, auth tokens, kubeconfig, or memory directories. Those live outside git — manage them with dotfiles, 1Password CLI, or machine-local re-auth.
- Do not open a pull request for the handoff branch.
- Do not rebase, squash, or merge.
- Do not force-push handoff branches unless you explicitly ask.

## Tips for good `notes.md`

- Brief the reader like a colleague walking in cold. Include absolute or repo-relative paths **with line numbers** (e.g. `internal/foo/bar.go:566`).
- Quote the exact next command to run: `go test ./internal/services/domain/...`, not "run the tests".
- Do not restate what `git log` already shows. Focus on non-obvious context: why a decision was made, what was ruled out, what the next session should **not** do.
- Link every PR, ticket, and related handoff branch by URL.

## Multiple concurrent topics

Nothing stops you from having several handoff branches in flight: `handoff/pla-1188`, `handoff/refactor-billing`, `handoff/spike-webhook-retry`. They are independent branches; `handoff-pull` lists them by recency so you pick which to resume.
