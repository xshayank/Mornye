# 006 — Social relay server skeleton (invite-only, opaque inbox)

Stage 2 · Depends on: 001 · Brief: §5, §8 Phase 2
Branch: `social/006-relay-server` · New top-level `social-server/` directory
(separate deployable; not linked into the app build).

## Outcome

A small self-hostable server that enrolls invited users and delivers
opaque encrypted envelopes between accounts. It stores no readable music
data, profiles, or message bodies — by construction, not by policy.

## Decisions to record in `social-server/docs/decisions.md`

- Language/stack: Rust + Axum is the brief's candidate and matches the
  repo's Rust backend; justify or rebut with maintenance cost.
- Storage: SQLite is enough for a friends pilot and far simpler to
  self-host/backup than PostgreSQL; document the migration path and the
  scale at which it stops being enough.
- Auth: server sign-in is separate from decryption permission (brief §4).
  Passkeys on arbitrary self-hosted domains must be evaluated per
  platform before committing; a pilot may start with invite + device-key
  challenge auth if passkeys block, documented as a limitation.

## Work

1. Versioned API: capability discovery, invite issue/expire/revoke,
   enrollment, session, device registration/revocation records,
   exact-handle routing, encrypted inbox deposit/fetch/ack, expiry,
   account deletion. For each operation document: what is visible
   outside the envelope, who authorizes it, retention, retry semantics.
2. Hard limits from day one: invite-only registration with caps, rate
   limits, envelope size caps, per-account quotas, expiry sweeps,
   no browsable member list, exact-handle lookup only for opt-in users.
3. Logging discipline: no envelope contents, no secrets, minimal
   metadata; state exactly what logs retain and for how long.
4. Docker Compose self-host: TLS guidance, first-admin creation,
   backup/restore of the (encrypted-at-rest-by-design) database,
   upgrade/rollback notes. Test a clean install on a modest Linux host
   and record resource use.
5. Server tests: expired invite reuse fails (A02), unrelated account
   cannot fetch another's envelopes (A06 server half), quotas/expiry
   enforced, deletion removes active records (A12 server half).

## Non-goals

No client integration (008), no federation, no public directory, no
plaintext anything, no analytics. Do not deploy publicly; Jack's pilot
host only, after his go-ahead.

## Acceptance

Clean-install walkthrough reproduced from the docs alone.
Operator-visibility table written honestly (IPs, timing, sizes,
relationships the server can infer).
