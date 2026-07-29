---
name: waiting-on-me
description: >
  Personal attention-triage. Answers "is anything waiting on me?" by scanning,
  read-only: (1) the user's own open PRs for questions/change requests needing
  a response - human AND bot, inline review threads AND top-level comments;
  (2) PRs blocked on the user's review; (3) Linear tickets with questions or
  @-mentions awaiting the user; (4) Slack mentions/threads/DMs needing a reply;
  (5) Claude background tasks/agents waiting for input; (6) idle Claude Code
  sessions on this machine whose next action needs the user (session
  transcripts + away_summary notes); (7) follow-ups / open loops saved to
  memory (unmerged PRs, blocked or next-step items). Outputs a verdict-first,
  prioritized list of only the things that actually need the user. Use on
  /waiting-on-me or "anything waiting on me?", "am I good?", "am I blocking
  anyone?", "what needs my attention?". Every integration is read-only: it
  reports, it never replies or resolves. The only thing it writes is its own
  local state - dismissals the user asked it to stop tracking, and corrections
  to stale memory notes its live scans disproved.
---

# waiting-on-me - personal attention triage

Answer one question: **is anything waiting on me right now?** Scan the sources
below, keep only items that genuinely need the user, and lead with a verdict.

**Every integration is READ-ONLY.** Never post, reply, resolve, approve, assign,
label, merge, or edit anything in GitHub, Linear, or Slack. This skill tells the
user what needs them; they act. The only thing it writes is its own local state -
see "What this skill may write" below.

## Identity (how "me" resolves per source) - EDIT THIS SECTION

Fill these in once after installing. If a field is still a placeholder at run
time, auto-discover what you can (`gh api user --jq .login`,
`git config user.email`) and skip scans you cannot resolve.

- GitHub: login `<your-github-login>`. `gh` should be authenticated as this
  user, so `@me` works.
- Default repo: `<org>/<repo>`. (Pass another repo, or "all", as an arg.)
- Linear: `<you@company.com>`. Teams: `<your-teams>`.
- Slack: `<Your Name>`, user id `<UXXXXXXXXX>`, workspace `<workspace-name>`.
  Main channel `#<main-channel>`.
- Default window: last ~21 days (override via arg, e.g. "7d" or "all").

## Run the seven scans concurrently

SPEED IS THE WHOLE POINT. Fire ALL seven scans at once in a single batch -
never one after another. Use parallel subagents (one per source) or parallel
tool calls, but they MUST run concurrently. Keep every scan SHALLOW: hit
list/search endpoints and counts to detect that something is unanswered - do
NOT open and read whole threads, tickets, or channels. Each scan returns only
{link, who, 3-6 word what} per item. Finish in well under a minute; a fast
"you're good" beats a thorough one. If a source's tools aren't connected in
this session (e.g. no Slack or Linear MCP), skip that scan and note it in the
single trailing line.

### 1. My open PRs - questions / changes to address `[my-pr]`
- List them: `gh search prs --author=@me --state=open --repo <org>/<repo> --json number,title,url` (drop `--repo` for "all").
- For each PR, gather:
  - Unresolved inline threads (GraphQL): `reviewThreads` where `isResolved == false`.
    Flag as NEEDS-ME only when the **last comment in the thread is NOT from the
    user** (someone asked/objected and the ball is in my court). If my comment
    is last, I already responded - skip.
  - Reviews with state `CHANGES_REQUESTED` not superseded by a later approval from
    the same reviewer.
  - Top-level issue comments (`gh api repos/{repo}/issues/{n}/comments`) that are a
    question/request directed at me and not answered after.
- Label each item human vs bot (bots: `gemini-code-assist[bot]`, `Copilot`,
  `github-actions[bot]`, and similar). Include both, but rank humans above bots.

### 2. PRs blocked on MY review (I'm blocking others - highest priority) `[review]`
- `gh search prs --review-requested=@me --state=open --repo <org>/<repo> --json number,title,url,author`
  (drop `--repo` for all). Each is someone waiting on me.

### 3. Linear - questions / mentions awaiting me `[linear]`
- Linear MCP (skip this scan if not connected). Find issues assigned to me and
  issues updated in the window where I'm involved or @-mentioned. Read their
  recent comments.
- Flag NEEDS-ME when: a comment authored by someone else (after my last activity)
  @-mentions me or asks a question, or an issue is assigned to me and sits in a
  state that implies my input (e.g. Triage, or a "needs info" label).

### 4. Slack - mentions / threads / DMs needing a reply `[slack]`
- Slack MCP (skip this scan if not connected). Search recent messages that
  mention me (my name/handle) across channels; skim the main channel; check DMs
  if reachable.
- Flag NEEDS-ME when a message directed at me ends in a question/request and I
  have not replied in that thread since. Ignore FYIs and bot/CI noise.
- Cross-correlate across surfaces before flagging: answers often land somewhere
  other than where the question was asked (a DM question settled by a channel
  post, a thread answered in a different thread). For each candidate question,
  run ONE extra search on its topic keywords across all channels and DMs
  (e.g. `<topic-keyword> after:<question-date>`); if the user has addressed
  the topic anywhere since the question, drop the item.
- Known blind spot: the MCP has no true "unread" state, so this is best-effort on
  mentions + trailing questions. Say so if the Slack scan is shallow.

### 5. Claude background tasks / cron agents waiting for input `[tasks]`
- Check this session's background tasks (TaskList) for any agent paused/awaiting
  input, and scheduled cloud agents (CronList) for failures needing attention.
- Other local sessions are NOT a blind spot - scan 6 covers them.

### 6. Idle Claude Code sessions - next action needs me `[agent]`
- Every local session appends its transcript to
  `~/.claude/projects/<project-slug>/<session-id>.jsonl` (slug = the project's
  absolute path with `/` replaced by `-`). Scan the current project's directory
  by default; every project directory on "all".
- Candidates: `*.jsonl` files modified in the last ~24h. Exclude this session's
  own transcript (its id is in the scratchpad path) and workflow-run
  subdirectories (`wf_*`, `agent-*.jsonl`).
- File mtime fresh (< ~10 min) = that session is actively working - skip it.
- For each idle candidate, Read only the LAST few lines (Read tool with an
  offset near the end). Read files one at a time with the Read tool - bulk
  shell pipelines over transcripts can be blocked by the permission classifier.
- Look for a trailing `away_summary` event (`"type":"system","subtype":"away_summary"`):
  it states what the session did plus the next action. Flag NEEDS-ME only when
  that next action belongs to the user (approve, answer, verify UX, decide).
  A next action owned by a teammate or CI is not needs-me.
- A stale file whose last event is a mid-task tool call = the session likely
  died mid-work; flag it as "maybe".
- Item text: the away_summary's next action. Include the resume hint with the
  FULL session id (`claude --resume <full-uuid>`) - the interactive resume
  picker does not match short id fragments, so a truncated id is useless.
- Caution: transcripts contain everything the agent saw, secrets included.
  Read them locally, quote only the away_summary line, never publish contents.

### 7. Memory - open loops / follow-ups I saved for the user `[memory]`
- If Claude Code auto-memory is enabled for this project, read the memory index
  `~/.claude/projects/<project-slug>/memory/MEMORY.md`, especially any
  "Active / Pending Work" section, plus any file it points to that carries an
  open loop. Skip this scan if the directory doesn't exist.
- Flag only items that need the USER to act or decide: PRs noted "not merged" /
  "ready for user to merge", work "blocked on <user>" / "pending user", explicit
  "Next:" / "TODO" / "pending" steps not yet done, and design/product calls left
  to the user.
- Exclude the rest of memory: completed work, references, gotchas, techniques -
  that is knowledge, not a pending action.
- Memory is point-in-time and can be stale. Where it is cheap, cross-check a
  flagged item against the live scans above (a PR memory calls "not merged" may
  have since merged - drop it if so). Mark anything you could not verify as
  "(from memory, unverified)".

## What this skill may write

Integrations stay read-only. This skill's own local state does not: two writes
stop it from re-surfacing what the user already handled.

**1. Dismissals.** When the user says an item is handled, irrelevant, or "stop
tracking that", append it to `~/.claude/skills/waiting-on-me/dismissed.md` so it
never surfaces again. One line per item, keyed by a stable id:

    <stable-id> | <one-line why> | <YYYY-MM-DD> [| until:<YYYY-MM-DD>]

Stable ids: PR url, Linear identifier, Slack permalink, session uuid, or a short
slug for a memory line. Add `until:` only when the user defers rather than
declines ("not this week"); a plain dismissal is permanent.

**2. Corrections to stale memory.** Scan 7 reads point-in-time notes; scans 1-6
read live state. When they disagree live wins, so fix the memory line and the next
run stops redoing the same cross-check. Correct only what a scan in THIS run
actually disproved (memory says "PR #123 open", GitHub says merged). Never rewrite
memory on inference: if you could not verify it, leave the line alone and mark the
item "(from memory, unverified)".

Prefer dismissing at the source whenever an affordance exists - it is
deterministic, needs no file, and every tool benefits rather than just this skill:
remove yourself as a reviewer, unassign the ticket, resume or delete the session.
Say which dismissals have one. Use `dismissed.md` only for what has no
unsubscribe: Slack threads, memory lines, agent transcripts.

## Deciding "needs me" (be strict - false positives make this useless)

Read `dismissed.md` first (skip if absent) and drop every item listed there,
unless it carries an `until:` date that has now passed.

Include an item only if the user must DO something. Exclude: resolved threads,
threads where the user already replied last, approvals with no open questions,
merged/closed PRs, FYI mentions, bot nitpicks the user already dismissed, CI
noise. When unsure whether a comment is a real question vs a statement, keep it
but mark it "maybe".

## Output - a glance, not a report

If every scan is clean, output ONE line and stop:

`✅ You're good - go grab a coffee.`

Otherwise: one summary line, then a flat list, most-blocking first, one line each.
Every line uses its scan's canonical tag - exactly one of `[review]` `[my-pr]`
`[linear]` `[slack]` `[tasks]` `[agent]` `[memory]` - so output format is
identical no matter which scans fired:

```
⚠️ 4 things waiting on you:
- [review] <link> - Alex waiting on your review
- [slack] <link> - unanswered question from this morning
- [agent] fix idle: needs your eyes on the new UI (claude --resume 74204849-5fc3-4c44-bbd3-47a427a42d5d)
- [memory] project-x - your next step
```

Rules: one line per item; max ~6 words of "what" (the `[agent]` resume hint in
parentheses is exempt); no prose, no per-item detail, no suggested-action
sentences. Order most-blocking first - PRs awaiting your review and unanswered
teammate questions at the top; bots and your own memory backlog at the bottom.
Omit anything uncertain rather than padding the list. If a scan was shallow,
blind, or skipped for missing tools, add at most ONE tiny trailing line (e.g.
"slack: mentions only"). The whole thing fits on one screen and reads in ~10
seconds.
