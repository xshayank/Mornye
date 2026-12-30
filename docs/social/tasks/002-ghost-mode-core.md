# 002 — Ghost Mode core (collection-time suppression)

Stage 1 · Depends on: 001 · Brief: §3, acceptance A08/A09
Branch: `social/002-ghost-mode-core`

## Outcome

A persistent Ghost Mode switch that, while on, guarantees: no new
statistics deltas, no scrobble/now-playing submissions, no Discord
presence updates, no Link history growth — and nothing from the private
interval appears later in shared summaries, streaks, or queues.

## Design constraints (from the audit + brief)

- **Suppress at collection, not at send.** Statistics are aggregated
  (day, track) rows; once a delta lands it cannot be un-mixed. The
  recorder, `ScrobbleListening`, Discord service, and Link sync must all
  consult the gate from task 001 before recording/queueing.
- **Persistent and early.** State survives restart and is loaded before
  playback restoration or background jobs attach listeners
  (`lib/services/music_player_runtime.dart` initialization order matters).
- **Current-track rules:** enabling mid-song makes the remainder private
  and stops presence immediately; disabling mid-song keeps that track
  private — sharing resumes from the next eligible play only.
- **Queues:** items queued *before* enabling are paused, not silently
  sent on reconnect; the user can later discard them (UI in 003, core
  API here). Items that would have been created during Ghost Mode must
  never be created.
- **Fail closed:** if gate state cannot be loaded, sharing stays off.
- Existing preferences are preserved; joining/enabling anything never
  backfills history or widens audiences. Statistics default stays as-is
  for users who never touch Ghost Mode.
- Document what local data is still retained (e.g. playback resume
  position) in `docs/social/ghost-mode.md`.

## Scope after task 001 (read egress-map.md first)

Task 001 found ~18 egress paths. This task wires only the core four:
the gate itself, statistics recorder, the three scrobblers (+ held
queue), and Discord presence/artwork resolver. Mornye Link, autoplay
learning, HomeRecommendations, radio telemetry, lyrics auto-translate,
podcast chapters, and auto-backup are task 002b. Do not expand scope.

Also decide and record in docs/social/ghost-mode.md: (1) playback-resume
persistence in Ghost Mode (suppress vs documented retention), and
(2) how a user recovers from corrupt-prefs fail-closed state (mode
unknown must not be permanent once settings are re-saved successfully).

## Work

1. Add `ghostModeEnabled` to settings (`lib/models/settings.dart` +
   provider setter following `setListeningStatisticsEnabled`), default off,
   migration-safe for existing installs.
2. Implement the gate from 001 and wire every egress path it lists.
   Any path that cannot be gated in this task must be named in the PR
   with a follow-up issue — not silently left.
3. Tests (extend `test/listening_statistics_test.dart`,
   `test/scrobble_listening_test.dart`, `test/discord_presence_service_test.dart`
   or add `test/ghost_mode_test.dart`):
   - A08: enable mid-song → offline plays → simulated restart → reconnect:
     zero deltas, zero submissions, zero presence, summaries unchanged.
   - A09: disable mid-song → current track absent, next track present.
   - Pre-queued scrobbles are held, then discarded or released per API.
   - Gate load failure = no sharing.
   Use synthetic track names; assert absence in DB rows and queues.

## Non-goals

No UI beyond what tests need (003). No social server, accounts, or
network features. No changes to scrobbler protocols.

## Acceptance

A08/A09 pass as automated tests. `fvm flutter analyze` clean,
`fvm flutter test` green. PR includes the retained-local-data note.
