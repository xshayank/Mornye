# 011 — Encrypted profile card delivery

Stage 2 · Depends on: 009, 010 (004 folded in, see below) · Brief: §2 profile, §3 table, A04/A06
Branch: `social/011-card-delivery`

## Outcome

A selectively shared profile card (task 004 model) delivered encrypted
to chosen verified friends, snapshot-only, with preview-as-friend using
exactly the bytes that will be sent.

## Includes task 004 (do it first, in this branch or a stacked PR)

Build the minimal `SharedProfileCard` allowlist model + preview-as-friend
from `004-selective-profile-card.md` before delivery: per-field
selection, on-device stats, versioned JSON, hidden fields absent from
payload bytes (A04). Note: without Ghost Mode (deferred), card totals
reflect recorded statistics as-is; the editor must not claim otherwise.

## Constraints

- Per-card field + recipient selection; defaults are "only me" for
  avatar/bio/banner/favorites/stats. No automatic updates; a future
  live card needs separate consent, schedule, and stop control (out of
  scope here).
- Hidden fields/history/metadata absent from the decrypted payload
  (A04 re-run end-to-end). Avatar/banner images: strip EXIF/metadata,
  size-cap, encrypt as part of the envelope — never hotlink local URIs.
- Removal of a friend stops future cards; already-delivered copies
  cannot be recalled and the UI must say so plainly.
- Ghost Mode: no card may include private-interval data (002/004
  guarantee; regression test), manual send during Ghost Mode needs
  explicit confirmation.

## Work

Recipient picker on the 004 editor, encrypted delivery via 010's
envelope path, receiver profile view (accessible, RTL, small screens),
card expiry/withdrawal of undelivered cards. Tests A04/A06 end-to-end.

## Acceptance

Milestone complete: verified friends exchange a song and a selective
card; operator + third member cannot read either. Evidence in PR.
