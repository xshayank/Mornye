# 013 — Acceptance run, self-host guide, upstream proposal draft

Stage 2 · Depends on: 012 · Brief: §9 (A01–A14), §10
Branch: `social/013-acceptance`

## Outcome

Proof, documentation, and a decision package — not new features.

## Work

1. **Acceptance run:** execute A01–A14 with two trusted clients, an
   unrelated third account, the pilot server, and synthetic tracks.
   Inspect queues, envelopes, server storage, logs, notifications, and
   backups. Record pass/fail + evidence per ID in
   `docs/social/acceptance-2026.md`. Failures become fix tasks; do not
   paper over them.
2. **Self-host guide:** clean install, first admin, TLS, updates,
   rollback, quotas, backup restore, deletion schedules, security
   contact, incident response, measured resource use. A stranger with
   only the guide must succeed.
3. **Threat-model + data-inventory doc** (brief §10.3): every field,
   plaintext readers, storage, retention, deletion, incident exposure —
   including relay metadata, push providers, extensions, backups.
4. **Upstream proposal draft** (Jack reviews and sends; agent does not
   post): one focused issue/PR proposal, likely Ghost Mode first
   (tasks 002–003) as the small, self-contained win, with the social
   design linked as an RFC. Reference issue #1293 (Listen Together)
   demand without claiming it endorses this design. Follow
   CONTRIBUTING: focused PRs, searched issues, no credentials/media.
5. **Go/no-go memo for Jack:** what is proven, what is not, what an
   independent security review would need to cover, maintenance cost of
   staying a fork vs upstreaming, and the smallest next step.

## Acceptance

Jack can decide — with evidence — whether to (a) keep it friends-only,
(b) propose Ghost Mode upstream, or (c) propose the full social design.
