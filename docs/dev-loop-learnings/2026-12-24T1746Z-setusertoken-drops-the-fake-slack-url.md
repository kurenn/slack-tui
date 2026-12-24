### 2026-12-24 — SetUserToken drops the fake Slack URL

**Context:** A `SetUserToken` test written for PR #6 made a live call to
slack.com. The method builds a new client without `slack.OptionAPIURL`, so the
test server's address was lost. The test was deleted, and the method still
behaves this way at dd5b824.
**Tags:** hermetic tests, httptest, OptionAPIURL, token refresh, network
**Affected paths:** internal/source/slack.go, SetUserToken, internal/source/fake_slack_test.go
**Learning:** `testenv.Pin` does not block the network. A client rebuilt inside
production code silently leaves the fake server and calls real Slack.
**How to apply:** Don't call `SetUserToken` in a test and then make an API call
until the method keeps the client's options. Before testing any method that
replaces `s.api`, check where the new client points.
