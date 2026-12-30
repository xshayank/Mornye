# 005 — Song recommendation payload + local matching (local only)

Stage 1 · Depends on: 001 · Brief: §2 "Share a song", A05 (local half)
Branch: `social/005-recommendation-payload`

## Outcome

A versioned, minimal payload describing one recording (later: album /
playlist snapshot), and a receiver-side matcher that resolves it against
the recipient's own library without any network request.

## Constraints

- **Allowlist fields only:** title, artist, optional album, duration,
  ISRC when available (`Track.isrc` already exists), optional sender note.
  Strip file paths, local artwork URIs, server addresses, credentials,
  tracking parameters, listening timestamps. Test the stripping.
- Matching order: ISRC → normalized artist/title/version/duration.
  Ambiguous (live vs studio vs remaster) returns candidates for the user
  to choose; never guess silently. No match → `Unavailable` state with a
  "Find a source" affordance that does nothing network-y until tapped
  (actual source search is out of scope).
- Receiving must never trigger playback, downloads, artwork fetches, or
  external queries. Placeholder artwork only in this task.
- Keep existing text share (`lib/widgets/song_share_sheet.dart`) untouched;
  this is a separate structured payload.

## Work

1. `SongRecommendation` model + versioned JSON, strict decode, size caps
   (note length, playlist snapshot cap consistent with existing 200).
2. Pure-Dart matcher over an abstract library index (so it is testable
   without the full library DB), with normalization reusing existing
   utils (`lib/utils/string_utils.dart`, `artist_utils.dart`) where fit.
3. Sender preview sheet (what will be sent, field by field) and receiver
   card UI (matched / ambiguous / unavailable states), wired to a local
   debug/simulated inbox only — no transport.
4. Tests: ISRC hit, fuzzy hit, ambiguous versions, no match, payload
   contains no path/URI/timestamp, oversized/malformed payload rejected.

## Non-goals

No transport, encryption, friends, or playback integration beyond
"play this matched track" using existing APIs if trivial.

## Acceptance

Matcher + payload tests green; A05 local half demonstrated.
Analyze clean, screenshots in PR.
