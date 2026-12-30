# 001 — Egress audit + privacy gate design

Stage 1 · Depends on: nothing · Brief: §3, §4, §7, §8 Phase 0
Branch: `social/001-egress-audit` · One PR into the fork. Docs + tests only.

## Outcome

A complete, code-verified map of every path by which play information can
leave the device or enter a shared/derived record, plus the design of one
privacy gate that later tasks implement. No behavior change in this task.

## Why first

Ghost Mode (002) is only trustworthy if it covers *all* egress. The brief
missed at least two paths (Discord presence, Mornye Link history sync).
Guessing here invalidates everything after it.

## Work

1. Trace and document each path in `docs/social/egress-map.md`:
   - Listening statistics recorder (`lib/services/listening_statistics.dart`,
     wired in `lib/services/music_player_service.dart` `_init`/`recordListening`)
   - Scrobblers: Last.fm, Libre.fm, ListenBrainz (`lib/services/scrobbling/`,
     `lib/services/lastfm/`, `lib/services/listenbrainz/`), including retry
     queues (`scrobble_store.dart`) and now-playing announcements
   - Discord Rich Presence (`lib/services/discord_presence_service.dart`,
     artwork resolver) — what exactly is sent, when, opt-in state
   - Mornye Link history sync (`lib/services/link/sync/`, statistics DB v2)
   - Autoplay personalization / taste learning (`autoplay_*` services) —
     local-only or synced?
   - Backup/restore (`backup_service.dart`, `auto_backup.dart`) — what
     listening data is inside, encrypted or not
   - Profile PNG share, song/playlist text share, lyrics share
   - Player widget, lock-screen, notifications — local exposure
   - Extensions (rquickjs, `rust_backend/crates/extensions`): what playback
     data can an extension observe or exfiltrate today?
   - Crash reports / diagnostics / logs (`app_crash_service.dart`, logger)
2. For each path record: trigger, exact fields, destination, default
   on/off, queue/retry behavior, and how a "private interval" would have
   to be suppressed (collection-time vs send-time).
3. Design the gate in the same doc: one `PrivacyGate`-style decision point
   (name it to match codebase conventions) consulted at collection time,
   with states for normal / Ghost Mode / unknown-policy (fail closed).
   Specify the current-track rules from brief §3 (enable mid-song, disable
   mid-song) as a state table.
4. Inventory existing tests covering these paths; list gaps as follow-ups.

## Non-goals

No production code changes. No new settings. Do not "fix" anything you
find — report it in the doc and PR description.

## Acceptance

- Every path above is either documented with file/line references or
  explicitly marked "checked, does not carry play data" with evidence.
- The state table covers: enable mid-song, disable mid-song, restart while
  on, offline queue replay, scrobble already queued before enabling.
- PR description lists any path the brief did not mention.

## Verify

`fvm flutter analyze` (unchanged), doc renders, links resolve.
