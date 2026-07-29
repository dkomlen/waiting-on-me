# waiting-on-me

A [Claude Code](https://claude.com/claude-code) skill that answers one question: **is anything waiting on me right now?**

Run `/waiting-on-me` before you step away from your laptop. It scans your world in parallel, read-only, and prints a one-screen verdict of the things that actually need you - not a report, a glance.

![How it works](assets/waiting-on-me.png)

## What it scans

Seven sources, all fired concurrently:

1. `[my-pr]` - your open PRs: unresolved review threads and questions where the ball is in your court
2. `[review]` - PRs blocked on *your* review (you're the bottleneck - ranked first)
3. `[linear]` - Linear issues with questions or @-mentions awaiting you
4. `[slack]` - Slack mentions, threads, and DMs with an unanswered question aimed at you
5. `[tasks]` - Claude background tasks and cron agents waiting for input
6. `[agent]` - idle Claude Code sessions on your machine whose next action is yours
7. `[memory]` - open loops you saved to Claude's persistent memory

## Example output

```
⚠️ 4 things waiting on you:
- [review] github.com/org/repo/pull/3017 - Alex waiting on your review
- [slack] unanswered question from this morning
- [agent] fix idle: needs your eyes on the new UI (claude --resume 74204849)
- [memory] project-x - your next step
```

Or, on a good day:

```
✅ You're good - go grab a coffee.
```

## The trick behind the `[agent]` scan

Claude Code sessions aren't black boxes. Every session appends its transcript to a plain JSONL file under `~/.claude/projects/<project-slug>/`, and when a session goes idle it writes an `away_summary` event: what it did, plus the next action. One session can read the others' files and tell you which idle agents are stuck waiting on *you* - a QA pass, an approval, a judgment call.

**Caution:** transcripts contain everything the agent saw, secrets included. The skill reads them locally and quotes only the summary line. Treat the files themselves as sensitive.

## Install

```bash
mkdir -p ~/.claude/skills/waiting-on-me
curl -o ~/.claude/skills/waiting-on-me/SKILL.md \
  https://raw.githubusercontent.com/dkomlen/waiting-on-me/main/SKILL.md
```

Then open the file and edit the **Identity** section (your GitHub login, default repo, Linear email, Slack handle). Next time you start Claude Code, `/waiting-on-me` is available.

## Requirements

- Claude Code with the `gh` CLI authenticated (for the two PR scans)
- Linear and Slack scans light up if those MCP connectors are available in your session; otherwise they're skipped and noted
- Every integration is read-only by design: it never replies, resolves, approves, assigns, or edits anything in GitHub, Linear, or Slack

## Dismissing things

Without state, a triage tool re-surfaces every item you already decided about. Tell
Claude an item is handled or irrelevant and it appends one line to
`~/.claude/skills/waiting-on-me/dismissed.md`, keyed by a stable id, so the item
stops appearing:

```
https://github.com/org/repo/pull/2728 | 6k lines, no context, skipping | 2026-07-29
ENG-981                               | not doing the loop label      | 2026-07-29
```

Add `until:<date>` when you're deferring rather than declining.

Where the source system has an unsubscribe, use that instead - it's deterministic,
needs no file, and every tool benefits: remove yourself as a reviewer, unassign the
ticket, resume or delete the session. `dismissed.md` is for the rest.

The same idea applies backwards: the `[memory]` scan reads point-in-time notes, so
when a live scan disproves one (memory says a PR is open, GitHub says it merged) the
skill corrects that note rather than re-deriving the same answer on every run.

## Origin

Built after realizing my parallel Claude sessions kept finishing work and then silently waiting on me. The idea and diagram are from [this LinkedIn post](https://www.linkedin.com/posts/dkomlen_i-recently-came-up-with-a-waiting-on-me-share-7487617356182122497-lkgu/).

## License

MIT
