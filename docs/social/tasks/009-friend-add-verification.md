# 009 — Friend add + verification

Stage 2 · Depends on: 008 · Brief: §2 "Add a friend", A03/A07
Branch: `social/009-friends`

## Outcome

Two enrolled users become verified friends via expiring link/QR (or
opt-in exact-handle lookup), with identity verification required before
any private content can be shared.

## Constraints

- No browsable membership list. A request carries only a chosen alias
  and a neutral invitation — no notes, profile, stats, or activity.
- Acceptance grants nothing automatic: no past plays, statistics, friend
  list, last-seen, or live activity (A03).
- States are explicit: pending / verified / identity changed / blocked.
  Unexpected identity or device change pauses sharing until independent
  re-verification (A07); the server must not be able to silently
  substitute a contact or attach a device.
- Friend list stays on-device where feasible; document what the relay
  can infer about relationships anyway.
- Blocking stops future delivery and cancels queued sends (full
  semantics in 012; basic block here).

## Work

Friend link/QR generation + scanning (reuse existing QR code in repo),
request/accept/decline flows, safety-number comparison UI (007 design),
contact store (encrypted at rest via secure storage for keys; document
what is stored where), tests for A03/A07 including a malicious-server
substitution attempt against the pilot relay.

## Acceptance

Brief's milestone part 1: two people verify each other; a third member
and the operator learn no profile/activity content.
