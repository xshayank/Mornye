# 012 — Blocking, revocation, deletion, export, retention

Stage 2 · Depends on: 010, 011 · Brief: §3, §4, A10–A14
Branch: `social/012-safety-controls`

## Outcome

The unglamorous controls that make the pilot safe to keep using:
blocking, device revocation, account deletion, data export, and
retention that is enforced, not just declared.

## Work

1. **Blocking/unfriending:** stops future deliveries, cancels queued
   sends both ways where possible, suppresses updates; UI explains
   recall limits for delivered content (A10).
2. **Device revocation + sessions:** visible session list, remote
   revocation; revoked device receives no newly encrypted updates once
   revocation takes effect; show what earlier data it may retain.
   Operator account reset alone cannot decrypt history (A11).
3. **Export:** user-controlled encrypted export of social data
   (contacts, keys per 007 recovery design); restore tested on a fresh
   device including lost-server scenario (A12).
4. **Deletion:** account + envelopes + device records removed from the
   reference server; backup expiry and remote-copy limits explained in
   UI and operator docs (A12).
5. **Retention enforcement:** server sweeps for queued envelopes,
   encrypted media, security events, backups at the declared limits;
   tests prove expired data is gone, not just hidden.
6. **Abuse controls:** quotas, rate limits, report flow where the
   reporter previews and explicitly discloses only chosen evidence;
   admin can suspend without gaining message access.
7. **Leak sweep:** notifications, errors, diagnostics export, logs,
   crash reports contain no private content or secrets (A13);
   upgrade/rollback/restore drill keeps revocation, consent, and
   dedup intact (A14).

## Acceptance

A10–A14 pass as automated tests where automatable, manual evidence
otherwise. Operator runbook updated.
