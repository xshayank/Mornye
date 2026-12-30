# 010 — Encrypted song recommendation end-to-end

Stage 2 · Depends on: 009 (005 folded in, see below) · Brief: §2 "Share a song", §5, A05/A06
Branch: `social/010-song-delivery`

## Outcome

The brief's first milestone, part 2: Luna sends Sam a private song
recommendation; Sam's device matches it locally and chooses to play,
save, react, or reply. Operator and third members cannot read it.

## Includes task 005 (do it first, in this branch or a stacked PR)

Build the minimal `SongRecommendation` payload + local matcher from
`005-song-recommendation-payload.md` before the transport work: allowlist
fields only (title, artist, album, duration, ISRC, note), stripping
tested, ISRC-then-fuzzy matching, ambiguous versions prompt, no network
on receipt. Keep it as its own commit/PR if reviewable that way.

## Constraints

- Payload is exactly the task-005 allowlist model, encrypted per 007,
  delivered as an opaque 006 envelope. Preview-before-send shows the
  exact fields. Explicit recipient + confirmation every time; Ghost
  Mode requires extra confirmation for manual track disclosure.
- Offline recipient: one copy after reconnect, deduplicated, expiry
  honored, retry re-checks current consent/block/trust state before
  sending (hold queue if state cannot be confirmed current).
- Receiver: authenticity + expiry + duplicate checks before display;
  local matching only; no external query/artwork/playback/download
  without explicit tap. Generic notification wording, previews opt-in
  per device.
- Album and playlist snapshots reuse the same path and caps.

## Work

Share-sheet entry "Mornye friends" (distinct from system share),
recipient picker (verified friends only), outbox/inbox stores with
consent re-checks, receiver card actions, reactions/reply as encrypted
envelopes. Tests: A05 full (offline delivery, ambiguous match prompt),
A06 (inspect relay DB/logs/backups: no titles, notes, artwork, keys),
A10 partial (block while pending cancels local sends).

## Acceptance

Milestone demo on two real devices + operator-inspection evidence in PR.
