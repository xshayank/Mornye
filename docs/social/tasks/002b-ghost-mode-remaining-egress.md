# 002b — Ghost Mode: remaining egress paths

Stage 1 · Depends on: 002 · Brief: §3, acceptance A08/A09
Branch: `social/002b-ghost-mode-egress`
Source of truth: `docs/social/egress-map.md` §3.4–§3.8, §4.4 (task 001).

## Why split from 002

Task 001 found far more egress than the brief assumed. Wiring every path
in one PR would be unreviewable. 002 landed the gate + statistics +
scrobblers + Discord; this task wires the rest through the same
`PlaybackPrivacyGate`. No new gate API unless a path proves it necessary —
report instead of redesigning silently.

## Paths to gate (collection-time, fail closed)

- **Mornye Link:** history sync push, Subsonic `scrobble` RPC (must obey
  gate + `listeningStatisticsEnabled`), real-time `player.state`/queue,
  `getPlayQueue`, `player/details`, `handoff/current`, `devices`,
  `together/time`, lyrics-translation relay, sound sync.
- **Learning/recommendations:** `AutoplayPersonalization` cascade,
  `SuggestionOutcomes`, `AutoplayHistory`, `SongAnalysis` play trigger,
  `HomeRecommendations` seeding (pause entirely in Ghost Mode; do not
  seed from private plays after disabling either).
- **Play-triggered network:** Radio Browser click telemetry, AI lyrics
  auto-translate, podcast external chapters auto-fetch.
- **Persistence:** `AutoBackupRunner` deferred in Ghost Mode;
  playback-resume/session writes per the decision recorded in 002
  (suppressed or documented-retained — be consistent).
- Cross-extension "Share link" and other manual shares: confirmation
  prompt is task 003; here ensure the gate exposes
  `requiresManualShareConfirmation` correctly.

## Tests

Per path: Ghost on → play → assert zero writes/requests/sync payloads;
disable mid-song → current instance still private (A09); restart while
on → still gated before listeners (A08). Extend existing Link/autoplay/
radio test suites named in egress-map §5.1.

## Non-goals

Hardening backlog from egress-map §4.4 (Android extras stripping, widget
0-widget writes, PNG cleanup, log redaction) — separate PRs, some
upstreamable alone. No UI (003).

## Acceptance

Every §4.4 "wire in task 002" item is either gated with a test or named
in the PR with a follow-up. `fvm flutter analyze` + `fvm flutter test`
green in CI at minimum; state clearly if not run locally.
