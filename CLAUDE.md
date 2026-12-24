# slack-tui

A keyboard-first, vim-modal Slack client for the terminal: one Go binary built
on Bubble Tea. With no token it runs against an in-memory mock workspace; with a
user token it talks to real Slack. `CONTRIBUTING.md` holds the scope rule (super
lightweight, vim-oriented, no new dependencies without a very good reason). Read
it before proposing a feature.

## Stack & entry points

- Go, version pinned in `go.mod` (CI reads it from there). Bubble Tea, Bubbles,
  Lip Gloss, `slack-go/slack`.
- `main.go`: `run(args)` dispatches `setup`, `login`, `doctor`, `--version`,
  `--workspace`, `--dump` and `--dump-ob`. `main()` is the only caller of
  `tea.NewProgram`, so every branch of `run` is testable.
- `internal/root`: picks onboarding or the app from saved prefs, and rebuilds the
  app on a workspace switch.

| Package | Owns |
|---|---|
| `internal/app` | the main model: modal keys, polling, unread, overlays |
| `internal/source` | the `Source` interface, with the mock and the real Slack client |
| `internal/auth` | browser sign-in (PKCE over loopback) and token refresh |
| `internal/config` | everything under `~/.config/slack-tui`: prefs, tokens, state, oauth |
| `internal/onboarding` | first-run flow and preferences wizard |
| `internal/ui`, `internal/theme` | pane rendering, palettes, the Omarchy desktop theme |
| `internal/doctor`, `internal/notify` | diagnostics; desktop notifications |
| `internal/testenv` | test isolation, imported only from `_test` files |

## Commands

| Task | Command |
|---|---|
| run (mock workspace) | `go run .` |
| render one frame | `go run . --dump 100x30 "ctrl+k"` (keys are comma-separated) |
| render onboarding | `go run . --dump-ob 90x28 wizard:theme` |
| check before a PR | `go vet ./... && go test ./... -race` |
| coverage, as CI measures it | `go test ./... -race -coverprofile=coverage.out -covermode=atomic && go tool cover -func=coverage.out` |

`--dump` builds the real app: with tokens configured it loads your actual
workspace and may refresh the token. For the mock, point `XDG_CONFIG_HOME` at an
empty directory and unset the `SLACK_*` variables.

CI (`.github/workflows/ci.yml`) runs vet, the race tests, a coverage floor
(`FLOOR`) and a check that the tests created no config directory. It does not run
`gofmt`, and some files on main are not gofmt-clean: don't reformat them inside
an unrelated diff.

## Conventions

- Network calls run inside a `tea.Cmd`, never on the UI thread.
- A new backend operation goes on the `Source` interface and in both `mock.go`
  and `slack.go`.
- Tests are hermetic. A package whose tests read config or theme data, or shell
  out, needs a `TestMain` that calls `testenv.Pin`. It redirects `HOME` and the
  XDG dirs, clears `SLACK_*`, empties `PATH`, and forces truecolor (without a TTY,
  Lip Gloss strips colour and any colour assertion passes no matter what).
- Assert facts about a frame (`ansi.Strip`, then what is present or absent), not
  full-frame snapshots.
- Rendering has no side effects: no clipboard, browser or network from a view.
- Comments explain why. Behaviour changes come with a test.
- `internal/source/emoji_gen.go` is generated; don't edit it by hand.
- User-visible changes get a `CHANGELOG.md` entry.

## Critical / security paths

- **Tokens**: `internal/auth/oauth.go`, `internal/config/tokens.go`, and
  `refreshIfDue` / `refreshTokenCmd` in `internal/app`. Refresh tokens are
  single-use, so save the new pair before using it. `tokens.json`, `oauth.json`
  and `state.json` are written `0600`. Never print a token; `doctor` masks them.
- **Sign-in**: always PKCE, never a client secret, never bot scopes. The loopback
  ports and `UserScopes` must match both `slack-app-manifest.json` and `.yaml`.
  Tests enforce the ports; nothing enforces the scopes or the manifest copy in
  `README.md`.
- **Polling**: the intervals at the top of `internal/app/live.go` are a Slack
  rate-limit budget. `TestPollBudgetFitsSlackTier3` does the arithmetic. A new
  periodic call has to be added to it.
- **Subprocesses**: `internal/notify` passes message text to other programs. The
  `osascript` path must keep quoting it.

## Release

The version comes from the git tag; there is no constant to bump. Retitle the
`CHANGELOG.md` section to the version on main, then push a `v*` tag.
`release.yml` publishes the binaries. A red `homebrew` job next to a green
`goreleaser` job means the release shipped but the tap was not updated, usually
because `HOMEBREW_TAP_TOKEN` expired. To see what the tap serves:

```sh
gh api repos/kurenn/homebrew-tap/contents/Formula/slack-tui.rb -q .content | base64 -d | grep version
```

`docs/index.html` is the public site, served by GitHub Pages from `docs/` on main.

## Context pointers

- Decisions: `docs/decisions.md`
- Dev-loop learnings: `docs/dev-loop-learnings/` (format and retrieval in its
  `README.md`)
- `docs/coverage-plan.md` and `docs/coverage-plan-critique.md` are the record of
  the August 2026 coverage work. Their numbers, line references and `PATH` setup
  are historical.
- `docs/agent-setup.md` is for agents installing slack-tui for a user, not for
  working on this code.
