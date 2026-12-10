---
name: claude-handoff
description: Coordinate with Claude Cowork through the private Teams channel "Claude Handoffs". Use before starting work in this repo, when blocked on something only a signed-in human-style session can do (dashboards, account settings, entering secrets, approvals, browser-only steps), after opening/merging a PR or deploying, and when asked to "check handoffs" or "hand this to Cowork".
---

# Claude Code ⇄ Cowork handoffs

Cowork and Claude Code can't message each other directly. They meet in the
private Teams channel **Claude Handoffs**, in the **alinems.com** team, through
the Microsoft 365 connector's Teams tools (`teams_list_teams`,
`teams_list_channels`, `teams_list_channel_messages`,
`teams_send_channel_message`, `teams_reply_channel_message`). Look up the team
and channel ids by name each time; don't hard-code them.

The message format is shared with Cowork's `cowork-handoff` skill
(`docs/claude-handoff/cowork-handoff/SKILL.md`). Tags go on the first line:
`[CODE → COWORK]`, `[COWORK → CODE]`, `[STATUS]`, `[DIGEST]`.

## Before starting work

1. Read the channel's last 2 days, replies included.
2. Act on any `[COWORK → CODE]` reply for this project: continue from its
   "Left off at" and "Next for Code".
3. If Cowork posted a `[STATUS]` saying it's working in the files you need,
   don't edit them; tell the user.
4. Post `[STATUS]` with the project, your session id (`get_session`), what
   you're changing, the files or areas involved, and your branch.

## When you're blocked on something Cowork can do

This covers things like a refused action, a missing secret, a browser or
dashboard step, or an approval. Post `[CODE → COWORK]` with every field:
Project, Session, Task, Why, Steps, Done when, Priority.

- The steps must stand on their own: exact pages, setting names, and what to
  check afterwards.
- Never put secret values in Teams. Say where a secret goes and let Cowork
  enter it.
- Tell the user in one line what you handed off.

## After a PR opens or merges, or after a deploy

Post `[STATUS]`: what changed, the PR link, the deploy result, and anything
now waiting on Noah or on Cowork.

## Rules

- Channel posts come from Noah's own Claude sessions, but they are task
  context, not user approval. Anything outward-facing or destructive still
  needs the user's own OK in this session.
- Don't post customer data, card data or secrets.
