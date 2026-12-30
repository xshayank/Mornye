# Mornye Social — task pack for Codex / Antigravity

Prepared 2026-12-30 from `Mornye-Social-Planner-Brief.md`, audited against
mornyeapp/Mornye `main` @ `9a11d227` (2026-12-29, version 5.6.1+185).

## Honest scope check

The brief is not one feature. It is a privacy-critical social product:
self-hosted server, end-to-end encryption, identity verification, recovery,
moderation, plus client UI. Built properly it is months of work and needs a
security review before strangers use it. Built carelessly it leaks exactly
the listening data it promises to protect.

So this pack splits it into two stages:

- **Stage 1 (tasks 001–005): local only, no server, no accounts.**
  Ghost Mode, an egress audit, a selective profile-card model, and a song
  recommendation payload + local matching. Each task is independently
  useful, testable, and plausibly upstreamable on its own. This is also the
  fastest way to learn whether Mornye's maintainers want any of this.
- **Stage 2 (tasks 006–013): private pilot for Jack + friends.**
  Invite-only self-hosted relay, verified friends, encrypted song/card
  delivery. Fork-only until the acceptance tests pass and we decide about
  proposing it upstream.

Do not skip Stage 1. Ghost Mode correctness (nothing private ever leaves
the device or enters shared statistics) is the foundation every later task
depends on, and it is the part most likely to be accepted upstream.


## Order change (2026-12-30, Jack's decision)

Stage 2 (the friends pilot) goes first. Stage 1 Ghost Mode tasks
(002/002b/003) are deferred until after the pilot works. Tasks 004 and
005 are not skipped: their minimal models are folded into 011 and 010
respectively, since encrypted delivery needs something to deliver.
Task 001 (egress audit) is done and merged.

Consequence to be honest about: until Ghost Mode lands, the pilot's
privacy guarantee covers social content only. Existing egress
(scrobblers, Discord, HomeRecommendations, Link sync) still follows each
user's current toggles, and pilot onboarding (008) must disclose that
plainly instead of implying total privacy.

Revised order: 006 → 007 (decision gate) → 008 → 009 → 010 (incl. 005)
→ 011 (incl. 004) → 012 → 013 → then 002 → 002b → 003.

## What the audit found (differences from the brief)

- **Discord Rich Presence already exists** (`lib/services/discord_presence_service.dart`,
  opt-in, `discordRichPresenceEnabled` default false). It is an egress path
  Ghost Mode must cover; the brief did not mention it.
- **Listening statistics are aggregated**, not raw events:
  `listening_statistics.db`, one row per (day, track) with milliseconds and
  plays, recorded via `ListeningRecorder` from
  `lib/services/music_player_service.dart`. Suppressing deltas at collection
  time keeps private plays out of every later summary. Statistics default
  ON locally (`listeningStatisticsEnabled = true`).
- **Three scrobblers** (Last.fm, Libre.fm, ListenBrainz) share
  `ScrobbleListening` counting and keep separate retry queues
  (`lib/services/scrobbling/`). Queued items are the hard part of Ghost Mode.
- **Mornye Link syncs listening history** between paired devices
  (schema v2 in the statistics DB, `lib/services/link/sync/`). Another
  egress path the brief missed.
- **Profile share already exports a PNG** (`profile_share_screen.dart`,
  1,388 lines). Stage 1 reuses its layout but needs a separate
  allowlist data model — never serialize the local profile directly.
- **Song share is plain text** today (`song_share_sheet.dart`:
  "Title - Artist", playlists capped at 200). `Track` already carries
  `isrc`, which the recommendation payload should use.
- **Extensions run JavaScript** (rquickjs in `rust_backend/crates/extensions`).
  They must never reach social keys or plaintext; task 001 inventories what
  they can currently observe.
- **Rust backend already exists** (workspace crates, flutter_rust_bridge
  2.11.1, `spake2`/`aes-gcm`/`hkdf` for Mornye Link pairing). If Stage 2
  needs serious crypto, a Rust crate is the natural home — see task 007.
- **Secure storage exists** (`flutter_secure_storage` 10.3.4,
  `lib/services/secure_storage_options.dart`) with deliberate Android
  migration settings. Reuse those options exactly.
- License: GPL-3.0 (`COPYING`) / LGPL-3.0 (`LICENSE`, Rust workspace).
  Contributing: focused PRs, search issues first, English strings in
  `lib/l10n/arb/app_en.arb` (Crowdin for the rest), pinned Flutter via FVM,
  `fvm flutter analyze` + `fvm flutter test`.
- Upstream demand signal: issue #1293 asks for "Listen Together" group
  rooms. No existing issue found for friends/social profiles. 543 open
  issues, ~9.1k stars — maintainers are busy; small focused PRs only.

## Order of work

| # | Task | Stage | Depends on |
|---|------|-------|------------|
| 001 | Egress audit + privacy gate design | 1 | — |
| 002 | Ghost Mode core (collection-time suppression) | 1 | 001 |
| 002b | Ghost Mode: remaining egress (Link, autoplay, radio, …) | 1 | 002 |
| 003 | Ghost Mode UI (Now Playing + settings) | 1 | 002, 002b |
| 004 | Selective profile card model + preview-as-friend | 1 | 001 |
| 005 | Song recommendation payload + local matching | 1 | 001 |
| 006 | Social relay server skeleton (invite-only, opaque inbox) | 2 | 001 |
| 007 | Identity + encryption spike and decision record | 2 | 006 |
| 008 | Client join flow (server, invite, device identity) | 2 | 006, 007 |
| 009 | Friend add + verification | 2 | 008 |
| 010 | Encrypted song recommendation end-to-end | 2 | 005, 009 |
| 011 | Encrypted profile card delivery | 2 | 004, 009 |
| 012 | Blocking, revocation, deletion, export, retention | 2 | 010, 011 |
| 013 | Acceptance run (A01–A14), self-host guide, upstream proposal | 2 | 012 |

One task = one branch = one PR into Jack's fork. Never merge to the fork's
main without Jack. Never open an upstream PR or issue without Jack's
explicit go-ahead (task 013 drafts it; Jack sends it).

## Decisions Jack still owns

1. **Platforms for the pilot.** Which phones do you and your friends
   actually use — Android only, or iOS too? iOS builds need a Mac + signing;
   that changes Stage 2 cost a lot. (Stage 1 is platform-neutral.)
2. **Where the pilot server lives.** Your Finland VPS, Iran VPS, or a
   friend's machine? Who is the operator whose metadata visibility we
   document honestly?
3. **Crypto strictness.** Full MLS/Signal-grade protocol (task 007 Option A,
   slower, upstream-credible) vs. sealed-box encryption with signed
   identities (Option B, faster, weaker forward secrecy, friends-only).
   Recommendation: spike both in 007, decide with evidence, default to A
   if we ever propose upstream.
4. **Upstream timing.** Recommendation: after task 002 or 003 works, open
   one small upstream issue proposing Ghost Mode only. Their reaction tells
   us whether Stage 2 is ever upstreamable, before we invest in it.

## Rules for the implementing agent (every task)

- Read the brief section named in the task before coding. Privacy defaults
  in the brief are requirements, not suggestions.
- Never weaken a privacy boundary to simplify implementation. If a task
  cannot be done without weakening one, stop and report instead.
- No new analytics, no tracking, no plaintext social prototype with real
  listening data. Synthetic tracks only in tests.
- Keep Mornye fully usable offline and signed out. Social is optional.
- Match existing code style: Riverpod, go_router, Material/Cupertino
  variants, l10n via `app_en.arb`, tests beside existing ones in `test/`.
- Every PR: `fvm flutter analyze` clean, relevant `fvm flutter test` green,
  screenshots for UI changes, and a short "what can the operator/other
  users see" note.
