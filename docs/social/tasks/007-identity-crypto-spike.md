# 007 — Identity + encryption spike and decision record

Stage 2 · Depends on: 006 · Brief: §4 (read it twice)
Branch: `social/007-crypto-spike` · Prototype code is throwaway unless
the decision record says otherwise. **Gate: no production social code
until Jack approves the decision record.**

## Outcome

Evidence-based choice of the end-to-end encryption approach, with a
working round-trip prototype for the recommended option.

## Options to evaluate

- **A. Established async E2EE protocol** — e.g. MLS (OpenMLS, Rust) via a
  new `rust_backend` crate + flutter_rust_bridge, or a maintained
  Signal-protocol implementation if one credibly supports our platforms.
  Check: maintenance, license compatibility (GPL/LGPL), Android/iOS/
  desktop coverage, forward secrecy, post-compromise recovery, device
  addition/revocation, replay handling, state storage.
- **B. Sealed-box + signed identities** — X25519 sealed boxes (libsodium)
  per recipient device, Ed25519 identity keys, safety-number
  verification. Much simpler; no forward secrecy for stored envelopes,
  weaker group story. Friends-only pilot at best; must be labeled as such.
- **C. Anything else** you can defend with the same evidence bar.
  Designing new cryptographic primitives is forbidden.

## Work

1. Comparison table against brief §4 requirements, including what each
   option does *not* protect (metadata, compromised endpoint, hostile
   host substituting identities).
2. Prototype the recommended option: generate identity + device keys,
   store private keys via existing secure-storage options
   (`lib/services/secure_storage_options.dart` — reuse exactly), encrypt
   a task-005 payload to a second device, deliver through the 006 relay
   as an opaque envelope, decrypt, verify sender, detect a substituted
   identity key (A07 prototype).
3. Verification UX sketch: QR + safety-number comparison, pending /
   verified / identity-changed / blocked states.
4. Recovery design: encrypted export with user-held recovery secret,
   lost-device and lost-server cases, what an operator password reset
   can and cannot recover (must be: cannot decrypt history, A11).
5. Decision record `docs/social/crypto-decision.md` with recommendation,
   risks, and what needs external security review before any public or
   upstream release.

## Acceptance

Jack can read the decision record and choose A or B knowing the
trade-offs. Prototype demonstrates A06/A07 properties on synthetic data.
