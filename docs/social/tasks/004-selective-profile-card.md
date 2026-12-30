# 004 — Selective profile card model + preview-as-friend (local only)

Stage 1 · Depends on: 001 · Brief: §2 "Build a listening profile", A04
Branch: `social/004-profile-card-model`

## Outcome

A data model for a shareable listening-profile card that contains *only*
fields the user explicitly selected, computed on-device, with a
preview that renders exactly the payload that would be sent. No network,
no recipients yet — simulated audience only.

## Constraints

- **Allowlist, never denylist.** New model (e.g. `SharedProfileCard`)
  built field-by-field from local data. Never serialize the local
  profile (`lib/services/user_profile_store.dart`) or statistics rows
  directly. Hidden fields, underlying history, artwork file paths/URIs,
  and image metadata must be absent from the payload — test this.
- Reuse layout/style from `lib/screens/settings/profile_share_screen.dart`
  and profile sections; do not fork the visual design.
- Statistics come from existing aggregation
  (`listening_statistics.dart`, `listening_rewind.dart`) with configurable
  windows (7d / 30d / year / all time). Counting rules, time zone, ties,
  unknown metadata, and empty state must match existing Mornye behavior —
  document any deviation.
- Ghost Mode interaction: private-interval plays never enter card totals
  (guaranteed by 002; add a regression test here).
- Card is a snapshot. No "live card" in this task.

## Work

1. `SharedProfileCard` model + builder with per-field selection
   (display name, avatar, bio, banner/theme, pinned favorites, up to six
   chosen stats: top artist/track/album/genre, listening time, plays,
   streak, discoveries, traits/achievements where they already exist).
2. Versioned JSON serialization (`version: 1`) with strict decoding:
   unknown fields ignored on read, never echoed back.
3. Editor UI: field toggles + window picker + **Preview as friend**
   rendering from the serialized payload (round-trip through JSON, so
   preview == payload by construction).
4. Tests: A04 — share three fields, hide an artist; assert the hidden
   text, artwork references, and metadata are absent from the JSON bytes.
   Empty-history state, long names, RTL, high contrast.

## Non-goals

No sending, no friends list, no server. PNG export behavior unchanged.

## Acceptance

A04 passes as an automated test on the serialized payload.
Analyze + tests green, screenshots in PR.
