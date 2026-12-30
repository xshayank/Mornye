# 008 — Client join flow (server, invite, device identity)

Stage 2 · Depends on: 006, 007 approved · Brief: §2 "Join, stay offline
or host", A01/A02
Branch: `social/008-join-flow`

## Outcome

A listener can stay offline (prominent, default), join an invite-only
server by HTTPS address / invite link / QR, or read how to host — without
a central Mornye account and without weakening offline use.

## Constraints

- Dismissing Social, signing out, or losing the server leaves playback,
  local profile, library, and statistics fully working (A01).
- **Pilot honesty (Ghost Mode deferred):** onboarding must state that
  Social encryption protects shared content, while existing features
  (scrobbling, Discord presence, home recommendations, Link sync) still
  follow the user's current settings — with a link to those settings.
  Never imply joining Social makes listening private overall.
- Joining never activates scrobbling/Discord, widens audiences, or
  backfills history. Pre-existing external integrations are disclosed
  during setup.
- Show before enrollment: actual domain, operator info, registration
  policy, declared retention, what the operator can observe (from 006's
  visibility table). Account approval ≠ access to music activity.
- No legal name, phone, email, or contacts upload. Handle is
  server-local (`@luna@music.example`). Recovery explained *before*
  enrollment finishes.
- Device identity keys generated on-device, private keys only in secure
  storage (007 design). One active device per account for the pilot
  unless 007 decided otherwise.
- Fail closed: unknown server capabilities or stale trust = no sharing.

## Work

Onboarding UI (offline-first), invite redemption, enrollment against
006 API, session handling, sign-out that actually severs social state,
error/empty states (unreachable server, expired invite, version
mismatch). Tests: A01 fresh install/upgrade/sign-out/server-down;
A02 expired invite + hidden handle lookup.

## Acceptance

Two test devices enroll on Jack's pilot server; a third without invite
cannot. Screenshots + analyze/test green.
