# Decisions

Dated, evidenced decision log. One entry per decision that someone needs to know
before changing the same area. Not a changelog: routine implementation detail
doesn't belong here.

Each entry cites its evidence so a later reader can check it still holds. An
entry needs an explicit rationale in its source, or two independent signals.
Search this file by keyword and path, and cite only the entries that match.
Entries are in date order. When a later decision overturns one, mark the old
entry superseded and keep its reasoning.

## Entry format

```
## YYYY-MM-DD — <short decision title>

- **Decision:** <what was decided, one or two sentences>
- **Why:** <the constraint, incident or tradeoff>
- **Scope:** <files, paths or subsystems>
- **Evidence:** <commit, PR, issue>
- **Status:** active | superseded by <link/date>
```

## 2026-06-10 — Ship a Homebrew formula, not a cask

- **Decision:** Publish to `kurenn/homebrew-tap` as a formula.
- **Why:** Casks run Gatekeeper on install, which blocks these unsigned, not
  notarized binaries. Formulae install without quarantine.
- **Scope:** `.goreleaser.yaml` (`brews`)
- **Evidence:** commit 24ec25b; comment above `brews` in `.goreleaser.yaml`
- **Status:** active

## 2026-06-10 — Config lives in ~/.config/slack-tui on every platform

- **Decision:** Write to `$XDG_CONFIG_HOME/slack-tui`, or `~/.config/slack-tui`.
  Reads fall back to the old `os.UserConfigDir` location; writes never go there.
- **Why:** On macOS `os.UserConfigDir` is `Library/Application Support`, where
  nobody looks for a terminal tool's config. The fallback keeps old installs
  working.
- **Scope:** `internal/config/config.go`
- **Evidence:** commit 2d58c3d
- **Status:** active

## 2026-06-11 — Stay lightweight and vim-oriented

- **Decision:** No new dependencies without a very good reason; generated data
  files beat libraries. Features needing background services, config systems,
  graphics protocols or hosted infrastructure are almost certainly out of scope.
- **Why:** The tool is positioned like `vim` or `lazygit`, not as a
  feature-complete Slack replacement.
- **Scope:** whole repo
- **Evidence:** `CONTRIBUTING.md` (commit 172c448). Applied in PR #4, which parses
  Omarchy's `colors.toml` directly instead of adding a TOML library.
- **Status:** active

## 2026-08-12 — Request one write scope per conversation kind, and surface failures

- **Decision:** Request `channels:write`, `groups:write`, `im:write` and
  `mpim:write`. Report the first failed mark-read in the error banner.
- **Why:** `conversations.mark` needs a different scope per conversation kind.
  Only `channels:write` was requested, so DMs and private channels never synced,
  and the error was discarded while the local badge cleared anyway.
- **Scope:** `internal/auth/oauth.go` (`UserScopes`), both manifests,
  `markReadCmd` in `internal/app/live.go`, `markErr` in `internal/source/slack.go`
- **Evidence:** PR #1. Adding a scope means existing users must sign in again.
- **Status:** active

## 2026-08-16 — A dead Homebrew token must not fail the release

- **Decision:** Check `HOMEBREW_TAP_TOKEN` before goreleaser runs. If it is dead,
  release with `--skip=homebrew` and fail a separate `homebrew` job.
- **Why:** The formula push is goreleaser's last step, so an expired token turned
  finished releases red. v0.5.2 and v0.5.3 both shipped that way, nobody chased
  it, and the tap stayed on v0.5.1.
- **Scope:** `.github/workflows/release.yml`
- **Evidence:** PR #3. The check proves the token can read the tap, not write to it.
- **Status:** active

## 2026-08-20 — No shared Slack app; each user creates their own

- **Decision:** slack-tui is not distributed through Slack. `slack-tui setup` and
  onboarding walk the user through creating an app from the embedded manifest.
  Public binaries carry no client ID; `SLACK_APP_CLIENT_ID` stays for private
  builds.
- **Why:** An undistributed Slack app installs only in the workspace that owns it,
  so a baked-in ID would fail for everyone else.
- **Scope:** `setup.go`, `internal/onboarding`, `.goreleaser.yaml`
  (`DefaultClientID`)
- **Evidence:** PR #4; comment on `builds` in `.goreleaser.yaml`
- **Status:** active

## 2026-08-20 — Sign-in is always PKCE, with no secret and no bot scopes

- **Decision:** One flow: always send a `code_challenge`, never send
  `client_secret`, never request bot scopes. The `xapp-` and `xoxb-` tokens for
  Socket Mode are pasted by hand.
- **Why:** Slack treats a loopback redirect as a non-web URI. It answered "Must
  use PKCE to redirect to a non-web URI" and "Bot scopes are not allowed when
  redirecting to a non-web URI." An earlier design with a secret could not have
  completed a sign-in.
- **Scope:** `internal/auth/oauth.go`
- **Evidence:** PR #4, tested against a live app; `TestExchangeFormNeverSendsSecret`
- **Status:** active

## 2026-08-20 — The manifest leaves out pkce_enabled

- **Decision:** Neither manifest sets `pkce_enabled: true`.
- **Why:** The setting cannot be turned off without Slack support, and it looked
  unnecessary: the consent page renders with it off.
- **Scope:** `slack-app-manifest.yaml`, `slack-app-manifest.json`
- **Evidence:** PR #4; comment in `slack-app-manifest.yaml`
- **Status:** superseded by 2026-12-24

## 2026-08-20 — Save a refreshed token before using it

- **Decision:** After a refresh, write the new token pair to disk before any call
  uses it. A failed refresh keeps the old token and lets the normal expired-token
  error show.
- **Why:** Slack forces rotation (about 12 hours) on loopback sign-ins, and a
  refresh token is single-use. Losing the new pair costs the user a new sign-in.
- **Scope:** `refreshIfDue` in `internal/app/app.go`, `refreshTokenCmd` in
  `internal/app/live.go`, `SaveRefreshed` in `internal/config/tokens.go`
- **Evidence:** PR #4; `TestSaveRefreshedKeepsSocketTokens`
- **Status:** active

## 2026-08-20 — A new preference that defaults to on is a string, not a bool

- **Decision:** `Prefs.Notify` is `"mentions"` or `"off"`. `merge` ignores empty
  strings, so a missing key keeps the default.
- **Why:** A bool missing from an existing `prefs.json` reads as false, which would
  have turned notifications off for everyone already set up.
- **Scope:** `internal/config/config.go` (`Prefs`, `merge`)
- **Evidence:** PR #4; comment on `Prefs.Notify`
- **Status:** active

## 2026-08-20 — Test isolation is the default, and the coverage floor is a ratchet

- **Decision:** Packages that read config or theme data, or shell out, run under
  `testenv.Pin`. CI enforces a coverage floor set at a level already reached, and
  checks that the tests created no config directory.
- **Why:** Tests had touched the developer's real machine four times (config,
  desktop theme, tokens, clipboard), each found by accident. A floor above reality
  is one people learn to ignore.
- **Scope:** `internal/testenv`, `.github/workflows/ci.yml`
- **Evidence:** PR #5; PR #6 found a fifth case, in `internal/auth`
- **Status:** active

## 2026-08-20 — Alerts come from the unread poll, not only Socket Mode

- **Decision:** The unread poll raises notifications. DMs alert on any increase.
  Channels alert only when new messages mention the user, with at most three
  channel scans per round. The first round after launch is silent.
- **Why:** A browser sign-in cannot supply the Socket Mode tokens, so the default
  install could never alert. The bounds avoid rate limits and a burst of alerts at
  startup.
- **Scope:** `internal/app/live.go` (`mentionScanCap`, `mentionScanCmd`)
- **Evidence:** PR #9
- **Status:** active

## 2026-08-20 — Unread polling is a rate-limit budget

- **Decision:** DMs and channels are polled as a bounded set each round: the most
  recent ones, plus a rotating window over the rest. DMs get the faster interval.
- **Why:** `conversations.history` allows roughly 50 calls a minute. Polling every
  DM (fixed in v0.5.2) and later every channel went over it, so rounds aborted on
  429s and counts went stale. A stale badge on a channel nobody is viewing is the
  cheapest thing to give up.
- **Scope:** `internal/app/live.go` (poll intervals, `boundedRotation`)
- **Evidence:** commit 8707d57 (DMs); PR #10 (channels);
  `TestPollBudgetFitsSlackTier3`
- **Status:** active

## 2026-12-24 — The manifest turns PKCE on

- **Decision:** Enable `oauth_config.pkce_enabled` in the manifests.
- **Why:** Slack's PKCE guide says redirects to localhost "are treated as desktop
  redirects if the app has opted into PKCE. If the app has never enabled PKCE,
  they will be treated like a server redirect." A server redirect needs a client
  secret, which slack-tui never sends. The consent page rendering with PKCE off
  was mistaken for proof the setting did not matter; the token exchange is the
  step that fails.
- **Scope:** `slack-app-manifest.json`, `slack-app-manifest.yaml`, `README.md`
- **Evidence:** issue #12; https://docs.slack.dev/authentication/using-pkce/
- **Status:** active
