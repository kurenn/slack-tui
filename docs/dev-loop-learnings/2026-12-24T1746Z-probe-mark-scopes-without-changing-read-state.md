### 2026-12-24 — Probe mark-read scopes without changing read state

**Context:** While fixing PR #1, `conversations.mark` returned no
`X-Accepted-OAuth-Scopes` header, so the scopes it needs could not be read from a
response. Marking each conversation at its own current `last_read` returned
`missing_scope` for DMs and private channels and `ok` for public ones, with no
read state changed.
**Tags:** slack scopes, missing_scope, conversations.mark, unread, live testing
**Affected paths:** internal/source/slack.go, MarkRead, markErr, internal/auth/oauth.go, UserScopes
**Learning:** Success on a public channel says nothing about DMs, group DMs or
private channels: each kind needs its own write scope.
**How to apply:** When testing a scope against a real workspace, try one
conversation of each kind, and re-mark at the current `last_read` so the probe
changes nothing.
