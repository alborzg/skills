---
name: handoff
description: >-
  Use when wrapping up or pausing a work session, or when the user says
  "handoff", "save progress", "where did we leave off", "checkpoint", or
  "update the worklog". Records verified status to a per-session file under
  docs/worklog/ and next steps to docs/WORKLOG.md so a later session (or
  person) resumes without re-deriving context.
---

# Handoff

Capture where we are so the next session picks up cold without re-deriving
context. The worklog is the durable, human-readable thread that survives a
session close, independent of any agent transcript.

**Announce at start:** "I'm using the handoff skill to update the worklog."

## Where it lives

`docs/worklog/` in the current project, one file per session, committed:
`docs/worklog/YYYY-MM-DD-<issue-or-topic>.md` (for example
`docs/worklog/2026-09-11-497.md`). `docs/WORKLOG.md` stays as the short front
page: the `## Next up` list and one line pointing at the directory. Two
sessions never write the same dated file, so the conflict class that union
merging used to paper over is gone rather than auto-resolved into garbage.

**Older layout.** A repo with no `docs/worklog/` directory still uses the
single `docs/WORKLOG.md` with dated sections under `## Next up`. Do not migrate
it inside a delivery session; the migration is its own issue. Until then the
old rules apply: prepend at the top-of-file anchor, `merge=union` in
`.gitattributes`, and after any union merge read `## Next up` end to end,
because a clean union merge is not a correct one (it concatenates both sides
and cannot tell that two lines describe the same PR).

If the repo is public, keep the worklog secret-free, same rule as any committed
file.

**Never commit the worklog inside a feature branch.** It pollutes the
reviewable diff with bookkeeping, and in the older layout it makes every PR
after the first conflict at the anchor. Land it on the trunk on its own:

- Trunk accepts direct pushes (`gh api repos/{owner}/{repo}/branches/{trunk}
  --jq .protected` is `false`)? Commit straight to the trunk and push. No PR.
- Trunk is protected? Use a dedicated short-lived `worklog/<date>` branch and PR,
  never the feature branch.

## Process

1. **Gather verified status, evidence not vibes.** Pull real state, do not
   guess from memory:
   - current branch and recent commits (`git log --oneline -5`, `git status`)
   - open PRs with numbers and titles (`gh pr list --state open`)
   - test/build status you actually ran this session
2. **Read `## Next up` first** and reconcile. It is a to-do list, not a status
   board: it holds only what GitHub cannot know (decisions, gotchas,
   blocked-on-X, "check production before decoding that field"). Never write
   "delivered as PR #N, awaiting merge" lines there; `gh pr list` is the source
   of truth for PR state, and those lines are the only ones that can
   contradict each other after a merge. Remove stale items and duplicates.
3. **Switch to the trunk, synced.** `git checkout <trunk> && git pull --ff-only`
   before editing, so the entry lands on current trunk, not stale feature state.
   (Skip only if the trunk is protected and you must route through a
   `worklog/<date>` branch instead.)
4. **Write the session file** `docs/worklog/YYYY-MM-DD-<issue>.md` (older
   layout: a new dated section at the top of the log). Gate counts, test runs
   and PR numbers go here as evidence. Then edit `## Next up` in
   `docs/WORKLOG.md` to the concrete next actions.
5. **Commit and push the worklog on its own** (see "Where it lives"). If the push
   is rejected by a concurrent session's push, `git pull --rebase` and push
   again; a new dated file rebases cleanly. In the older layout the
   `merge=union` attribute resolves the file, and you then read `## Next up`
   end to end before pushing.
6. Keep it terse. PR numbers, branch names, and file refs over prose. One
   screen, not an essay.

## Worklog structure

`docs/WORKLOG.md`, the front page:

```markdown
# <Project> worklog

Session entries live in `docs/worklog/`, one file per session, newest by name.

## Next up
- [ ] <next concrete action, with issue#/branch/file refs>
- [ ] <open decision awaiting the user>
- [ ] <gotcha the next session must know before touching X>
```

`docs/worklog/YYYY-MM-DD-<issue>.md`, one per session:

```markdown
# YYYY-MM-DD, #<issue> <short title>

- <what changed this session, with PR#s and verified status>
- <gates run, with counts>
- <decisions made, and why>
```

## Rules

- **Verified only.** "Tests pass" means you ran them this session. Cite PR
  numbers and branch names, never "the auth work".
- **Next up is the payload.** The single most useful line is the next action,
  concrete enough to start from a cold session.
- **Don't dump the transcript.** The worklog is a resumable summary, not a log
  of every step.
- **Append, don't rewrite.** Keep prior dated entries; only "Next up" churns.

## Borrowed from

This is the lightweight daily cousin of superpowers `writing-plans` /
`executing-plans` (use those for multi-step feature work). It reuses their
committed-`docs/` location and `- [ ]` checkbox format, executing-plans'
"read and review before resuming" step, and verification-before-completion's
"evidence before assertions".
