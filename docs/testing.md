# Testing

How to verify the plugin is installed correctly and the skills behave as expected.

## Layer 1 — install verification (passive)

After `/plugin install claude-skills@canyugs` + `/reload-plugins`, check:

- `/reload-plugins` output includes `claude-skills` in the plugin count.
- The skill list shows **namespaced** entries:
  - `claude-skills:handoff-push`
  - `claude-skills:handoff-pull`
- Bare `handoff-push` / `handoff-pull` entries are **not** present (they would indicate a lingering manual install shadowing the plugin).

If the bare entries are present, remove them:

```
ls -la ~/.claude/skills/ | grep handoff
rm ~/.claude/skills/handoff-push ~/.claude/skills/handoff-pull
```

Then `/reload-plugins`.

## Layer 2 — end-to-end (active)

Two recipes, lightest first.

### Recipe A — smoke test in a throwaway repo

No side effects on real work.

```bash
mkdir /tmp/handoff-smoke && cd /tmp/handoff-smoke
git init -b main
gh repo create --private --source=. --push
echo "dummy" > a.txt && git add a.txt && git commit -m "init"
git push -u origin main

claude
```

In the session:

```
> handoff this session, topic smoke-test
```

Verify against the checklist below. When done:

```bash
gh repo delete canyugs/handoff-smoke --yes
rm -rf /tmp/handoff-smoke
```

### Recipe B — real session

Run `handoff-push` on a real topic you are actively working on. The handoff branch you get is genuinely useful, not just a test artefact — it's the real snapshot you'd use if you switched machines right now.

Caveats:

- The handoff branch appears on the shared origin. Fine for scratch, but visible to collaborators.
- Remember to clean up after: `git push origin --delete handoff/<topic> && git branch -D handoff/<topic>`.

## Validation checklist

Run down this list after triggering the skill, regardless of recipe A or B:

| # | Check | How to verify |
|---|-------|---------------|
| 1 | Skill was invoked with the right name | Claude's announcement line reads "Using claude-skills:handoff-push to ..." |
| 2 | Uncommitted work is preserved | If you had dirty files pre-handoff, the original feature branch has a new commit titled `wip: handoff snapshot` |
| 3 | Handoff branch exists | `git branch -a \| grep handoff/` shows `handoff/<topic>` locally and `remotes/origin/handoff/<topic>` |
| 4 | `.handoff/notes.md` has the right structure | File exists on the handoff branch with sections: **Topic**, **Parent branch**, **Last handoff**, **Current status**, **Next steps**, **Related**, **Key decisions this session** |
| 5 | Notes are concrete | Next steps include at least one runnable command or a file path with line number; Related links every relevant PR/ticket |
| 6 | Push succeeded | `git ls-remote origin handoff/<topic>` returns a SHA |
| 7 | You are back on your feature branch | `git branch --show-current` is **not** `handoff/<topic>` |
| 8 | `handoff-pull` can read it back | In a different directory: `git clone <repo> && cd <repo> && git checkout handoff/<topic>`, then start Claude and say "pick up the handoff" — the brief should summarise the state correctly |

## Common failure modes

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| "Not a git repo" or "no origin remote" | Running in a non-git dir or remote missing | `cd` into a git repo; `git remote add origin <url>` |
| Skill not triggered | Plugin cache stale | `/reload-plugins`, or `/plugin update claude-skills@canyugs` |
| Two versions listed (bare + namespaced) | Leftover manual install | See Layer 1 above |
| Push fails with "permission denied" | No write access to origin | Use a fork, or reconfigure the remote |
| `.handoff/notes.md` is vague | The session lacked concrete context, or the skill was invoked too early | Ask Claude to rewrite the notes with specific file paths / commands / Linear tickets before re-running |

## Regenerating the plugin after edits

When iterating on the SKILL.md files in this repo:

```bash
# Edit skills/handoff-{push,pull}/SKILL.md
git add skills/
git commit -m "<what changed>"
git push origin main
git tag -a v0.1.1 -m "v0.1.1"
git push origin v0.1.1
```

Users re-sync with:

```
/plugin marketplace update canyugs
/plugin update claude-skills@canyugs
/reload-plugins
```

Then re-run Layer 1 + Layer 2 checks.
