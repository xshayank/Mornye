# Mornye Social

**Product and security brief for the planning agent** · 30 December 2026  
**Target** · [mornyeapp/Mornye](https://github.com/mornyeapp/Mornye) · **Status** · Proposed design, pending engineering and security review

> Give listeners a way to join a server they choose, add friends, share music and show a customizable listening profile. A listener should be able to use a friend's social server without giving its owner a readable record of their music tastes.

## 1. Assignment for the planning agent

Produce an implementation plan for an optional social feature inside Mornye and an independently deployable open-source server. **User security and privacy take priority over convenience, growth, analytics and feature count.** Preserve Mornye as a fully usable offline music player.

Read the current repository and check the integration map in section 7. Return the planning deliverables in section 10 before writing production code. Treat the proposed stack, exact defaults, release order and scope cuts as recommendations. Document any change that affects who can read data, including administrators. Never silently weaken the privacy goal to simplify implementation.

**First end-to-end milestone.** Two people on separate devices join one independently hosted server, verify each other, exchange a song recommendation and view a selectively shared profile. A third member and the server operator cannot read those contents. One person switches on Ghost Mode, plays a track offline, restarts and reconnects. No trace of that play appears in outgoing social activity, external listening reports or future shared statistics.

### What the product owner wants

- Anyone can run a server. A listener can join their own server, someone else's community or neither. No central Mornye account is required.
- People can make friends, discover music through each other, share songs and playlists, and express themselves through profiles.
- Users choose exactly which listening habits to show, to whom and for how long.
- A malicious or compromised host is part of the threat model. The design must protect private content even when ordinary server permissions fail.

### What can wait

Start with invite-only communities on a single server per account. Keep cross-server friendships, group playback, discovery and full library synchronization in the roadmap. The first release needs no public directory, ad network, central identity provider, social media login or hosted music catalog.

## 2. What listeners experience

### Join, stay offline or host

1. **Continue offline** stays prominent. Dismissing Social must leave playback, the local profile, existing libraries and offline features available. Signing out or losing the server must have the same property.
2. **Join a server** accepts an HTTPS address, one-time invite link or QR code. Show the actual domain, operator information, registration policy, declared retention limits and what the operator can observe. Keep account approval separate from granting access to music activity.
3. **Create an account** with a server-local handle such as `@luna@music.example`, a passkey where supported and a separate device identity for encryption. Require no legal name, phone number, email or contacts upload. Explain recovery before enrollment finishes.
4. **Host a server** opens a short guide for private or community deployment. An administrator can issue, expire and revoke invitations, cap registrations and moderate abuse. Hosting must work without approval from a central Mornye service.

### Add a friend

Use an expiring friend link or QR code by default. Allow exact-handle lookup only for users who opt into it. Provide no browsable membership list. A request conveys only a chosen alias and a neutral invitation. Explain that the server may know the routing handle. Keep personal notes and profile content out of the request. Acceptance creates a mutual connection. It grants no automatic access to past plays, statistics or current activity.

A trusted in-person QR scan or an independent comparison of verification codes establishes who owns the contact keys. Make **pending**, **verified**, **identity changed** and **blocked** visible. For the first release, require verification before sharing private content. A server registration invite is separate from a contact verification code.

### Share a song

Luna taps **Share → Mornye friends → Sam**. She previews the title, artist, optional album and note. Sam receives a private recommendation, sees which recording matched and chooses whether to play, save, react or reply.

- Send an encrypted description of the recording. Include a stable recording ID such as an ISRC when available. Strip file paths, local artwork URIs, private server addresses, credentials, tracking parameters and listening timestamps.
- Match on the receiving device against the recipient's own library. Prefer a recording ID, then compare artist, title, version and duration. Confirm ambiguous live, remastered and studio versions. Show **Unavailable** and **Find a source** if there is no match.
- Ask before querying external services or loading remote artwork. Use a placeholder or an encrypted thumbnail. Receiving a recommendation must never trigger playback, tracking requests or a download.
- Support albums and playlist snapshots using the same rules. Keep raw audio out of the social relay. A separately managed, authorized media library may supply playback when the recipient already has access.

### Build a listening profile

Give each listener a customizable board inside Mornye. A compact card can combine a banner or artwork, avatar, display name, bio, theme, pinned favorites and a configurable grid, initially sized for six user-selected statistics. Support small screens, long names, accessible labels, high contrast and right-to-left layouts.

For example, Luna's local profile can contain every statistic. The card she shares with Sam might contain only these fields.

| Top artist | Listening time | Current streak |
| --- | --- | --- |
| Example Artist | 18 h 22 min | 6 days |

Use configurable windows such as 7 days, 30 days, a year and all time. Other choices include song count, top tracks, albums, genres, artists discovered, listening traits, achievements and preferred audio quality. Compute values on the device. Define counting rules, time zone, ties, unknown metadata and the empty state consistently with Mornye.

**Preview as a specific friend** must use exactly the data that will be sent. A one-time card is a snapshot. A continuously updated card requires separate consent, a clear update schedule and a stop control. Hidden fields, underlying history and embedded image metadata must be absent from the outgoing card.

## 3. Sharing rules and Ghost Mode

| Data or action | Initial setting | User control |
| --- | --- | --- |
| Listening history and full library | Device only | Local controls for recording, export and deletion |
| Avatar, bio, banner, favorites and stats | Only me | Choose fields and recipients per card |
| Friend list and last seen | Hidden | Keep private in the first release |
| Current song and online activity | Off | Specific verified friends for a session, with expiry |
| Song, playlist or message | No automatic delivery | Explicit recipients and confirmation |
| Notifications | Generic wording | Enable previews per device |
| Recommendations and discovery | Local only | Compare selected summaries with consenting friends later |
| External listening reports | Off for new users | Separate opt-in per service |
| Analytics, diagnostics and backups | No automatic upload | Redacted diagnostic export or user-controlled encrypted backup |

Preserve existing player preferences during upgrades. Joining Social must never activate a listening-history service, widen existing audiences or backfill old history. Explain any pre-existing external integrations during setup.

**Enforce sharing on the device.** Apply blocks, device revocation, Ghost Mode, audience membership, field consent and expiry before creating an outgoing item. Check again immediately before sending or retrying. Unknown policy, stale trust or a failure to load privacy settings means sharing stays off. On reconnect, require current, authenticated membership and revocation information before sending queued items. If the device cannot establish that its information is current, hold the queue.

### Ghost Mode is a persistent switch

1. Make it reachable from Now Playing and privacy settings. Show a persistent indicator and the affected device. Load its state before playback restoration or background jobs start. A setting on one device cannot guarantee instant changes on a separate offline device.
2. On activation, stop social activity, live cards, listening reports and outbound presence. Attempt to clear active status immediately and use short expirations for Mornye presence if the device disconnects. External services may retain their last update.
3. Suppress new automatic reports at the point of collection. Cancel pending sends where possible and pause earlier queues. Exclude private plays from shareable aggregates, achievements, recommendations and future sync. Prefer skipping statistics recording for those plays entirely. Explicitly document any local playback-resume data retained.
4. Do not silently include the current private track when the user turns sharing back on. Resume from the next eligible play. Recheck earlier queued items against current permissions and let the listener discard them.
5. Keep ordinary private communication usable. During Ghost Mode, require explicit confirmation before manually disclosing a track or card. Explain that an external streaming provider still sees requests necessary for playback.

**Removing a friend** stops future deliveries, cancels queued updates and changes access to future group content. Previously delivered copies, screenshots and information already sent to third parties cannot be recalled reliably.

## 4. Security model

Assume a curious administrator, a stolen database or backup, a compromised relay, a malicious member, a lost device and an untrusted extension. Protect the content of private profiles, cards, recommendations, notes, messages, playlists and live activity. Use independently distributed, signed Mornye clients. A malicious host serving its own web application could change that application to collect secrets. Keep private decryption and recovery out of host-controlled pages.

| Party | What it may learn | Required boundary |
| --- | --- | --- |
| Listener's device | Local library, plaintext and authorized contacts | Protect keys using platform facilities. Minimize caches, logs, backups and lock-screen exposure. |
| Social server and its operator | Account identifiers, public credentials, IP addresses, message sizes, timing, delivery identifiers and potentially relationships | Deliver encrypted data. No content keys, raw plays, private profile fields or readable message bodies. |
| Verified friend | Fields and messages deliberately sent to that friend | No history lookup or access to other audiences. Recipients can save what they see. |
| Media server or music provider | Requested recordings and network information | Keep playback credentials and requests separate from Social. A combined host may correlate the two services. |
| External listening services and push providers | Any data sent to that destination and associated connection information | Explicit controls, generic push payloads and no automatic publication of private data. |

**Limits to communicate.** Encryption does not guarantee anonymity, availability, protection from a compromised endpoint or deletion of previously delivered data. A hostile host can observe traffic, withhold messages, ignore retention settings or attempt to substitute identities. It must not be able to silently add itself as a trusted device. No claim that the friendship graph is invisible is justified without separate evidence.

### Identity, devices and recovery

- Separate **server sign-in** from **permission to decrypt**. Evaluate passkeys for arbitrary self-hosted domains on every supported platform. Document domain association, native browser handoff, fallback and migration constraints. A successful account reset alone must never recover old private content.
- Select an established, independently reviewed end-to-end encryption implementation that supports asynchronous delivery. Evaluate one-to-one sessions and group support separately. Verify library maintenance, platform coverage, licensing, safe storage, device changes, replay handling, forward secrecy and recovery after compromise. Use the library's documented protocol. Do not design new cryptographic primitives.
- Keep private device keys under user control. Use OS-backed secure storage where available. Define behavior when the platform keystore is locked or unavailable. Never fall back silently to plaintext.
- Bind contact verification to the actual cryptographic identity. Pause private sharing on an unexpected identity change until independently reverified. A malicious directory must not be able to replace a verified contact or attach a new device without detection.
- Start with one active device per account if that simplifies safe delivery. Plan verified device linking, a visible session list and remote revocation. A revoked device must lose access to future updates once revocation takes effect. Show which earlier data it may retain.
- Offer an optional encrypted export or backup protected by a user-held recovery secret. Test restore on a fresh device, including a lost-server scenario. If all trusted devices and recovery material are lost, explain the limits of recovery and require contacts to reverify a new identity.

### Operational safeguards

Require authenticated encrypted transport even with end-to-end encryption. Isolate accounts and server origins. Enforce server-side authorization, rate limits, bounded uploads, invitation expiry, anti-spam controls and user blocking. Keep third-party extensions away from device secrets, social messages and unapproved network requests. Validate received content and never execute remote profile markup.

Disable tracking by default. Keep private content and secrets out of logs, traces, push notifications, analytics, crash reports and reverse proxy records. Back up private content only in encrypted form. Specify exact retention limits for queued items, encrypted media, security events and backups before launch. Provide user-facing deletion and export controls. Explain backup expiry and the limits of deletion on independently operated servers.

Moderation should work through invitation controls, blocking, quotas and reports. Let a reporter preview and explicitly disclose only the evidence they choose. An administrator can suspend abusive accounts without receiving universal access to messages.

## 5. Proposed architecture

Keep three responsibilities separate. The first release can use one server process and a database.

| Component | Responsibilities |
| --- | --- |
| Mornye client | Local statistics, contact verification, privacy checks, encrypted content, music matching and rendering |
| Social server | Enrollment, authentication, public device records, encrypted delivery, expiry, quotas and administration |
| Optional media source | Playback through an existing authorized local or remote library |

### How a private card travels

1. The sender selects fields, time period and recipients. The app builds the smallest permitted snapshot locally.
2. The app verifies the audience and devices, renders a preview and encrypts the approved content for those devices.
3. The server stores only what delivery needs, including opaque identifiers, encrypted content and expiry. Live activity uses a separate short-lived delivery path with no offline replay. It wakes the recipient with a generic notification if enabled.
4. The recipient checks authenticity, expiry and duplicates before displaying the card. The server removes delivered items according to the agreed retention policy.
5. On reconnect, the client refreshes trust and permission state before draining its queue. Expired presence is discarded. Repeated delivery must not duplicate recommendations.

**Candidate stack.** Reuse the Flutter/Dart client and existing Rust integration where appropriate. Evaluate Rust with Axum, PostgreSQL, HTTPS for normal operations, WebSockets for ephemeral updates and Docker Compose for self-hosting. Add object storage only if encrypted attachments warrant it. Passkeys, an optional identity provider and the private messaging protocol solve different problems. Record the choice for each.

**Expected server contract.** Plan versioned operations for capability discovery, invitations, enrollment, sessions, device registration and revocation, exact-address routing, encrypted inbox delivery, acknowledgments, expiry, reporting and deletion. Specify what is visible outside each encrypted payload, who authorizes it, how long it lives, retry behavior and compatibility between client versions. Keep profiles and friendship state on clients where feasible. Avoid a server-side database of listening activity.

**Operator experience.** Document installation, first-admin creation, TLS, updates, rollback, quotas, backup restoration, deletion schedules, security contact and incident response. Test a clean install on a modest Linux host. Publish resource measurements from tests. Keep builds auditable and work toward reproducible, signed releases.

## 6. Longer-term product roadmap

| Capability | Desired behavior | Privacy work before shipping |
| --- | --- | --- |
| Live friend activity | See what selected friends are listening to in real time | Short-lived encrypted updates, explicit session consent, no historical presence archive |
| Direct messages and reactions | Discuss recommendations and reply privately | Verified sessions, blocking, safe notifications and opt-in reports |
| Collaborative playlists | Invite editors or viewers and work offline | Encrypted edits, conflict handling, removal and membership changes |
| Listen together | Synchronize play, pause and seek against each participant's own source | Consent to join, no audio relay, handling of missing tracks and timing drift |
| Discover music and people | Compare selected music tastes and suggest common favorites | On-device comparison of consented summaries, no central taste graph or public rankings by default |
| Achievements and recaps | Display optional badges, milestones, listening traits and seasonal cards | Compute locally and share individual selections only with chosen friends |
| Account sync and portability | Move selected preferences, playlists, favorites and private data between trusted devices or servers | Encrypted backups, identity continuity, migration, deletion and recovery testing |
| Federation | Add a verified friend on another independently run server | Two-host threat model, cross-server blocking, metadata review, consent, abuse handling and protocol review |

Study Funkwhale and ActivityPub for cross-server discovery and interoperability. Their use alone would not meet this project's private delivery requirements. Keep federation disabled until the security design has been reviewed. Do not expose private activity as a public or followers-only feed to achieve compatibility.

## 7. Mornye integration map

These are starting points from the [Mornye repository](https://github.com/mornyeapp/Mornye). Recheck them against the exact release and target platforms. Links below follow the main branch. Record the commit used for the plan. Check the relationship to [Mornye Desktop](https://github.com/mornyeapp/Mornye-Desktop) before estimating code sharing or claiming feature parity.

| Existing implementation | How to use it |
| --- | --- |
| [Playback runtime](https://github.com/mornyeapp/Mornye/blob/main/lib/services/music_player_runtime.dart) | Trace service startup, background playback and handler changes. Load the privacy policy before attaching listeners. |
| [Local statistics](https://github.com/mornyeapp/Mornye/blob/main/lib/services/listening_statistics.dart) and [Rewind](https://github.com/mornyeapp/Mornye/blob/main/lib/services/listening_rewind.dart) | Reuse counting and aggregation. Test that private sessions cannot alter a later shared total or streak. |
| [Profile page](https://github.com/mornyeapp/Mornye/blob/main/lib/screens/settings/profile_settings_page.dart) and [card editor](https://github.com/mornyeapp/Mornye/blob/main/lib/screens/settings/profile_share_screen.dart) | Reuse layout, traits and style choices. Create a separate model containing only approved fields. Treat any existing local layout preferences as private. |
| [Track model](https://github.com/mornyeapp/Mornye/blob/main/lib/models/track.dart) and [sharing UI](https://github.com/mornyeapp/Mornye/blob/main/lib/widgets/song_share_sheet.dart) | Add an in-app recipient picker and an allowlist of music metadata. Keep the existing system share action distinct. |
| [Listening report queue](https://github.com/mornyeapp/Mornye/blob/main/lib/services/scrobbling/scrobbler.dart) and [ListenBrainz API](https://github.com/mornyeapp/Mornye/blob/main/lib/services/listenbrainz/listenbrainz_api.dart) | Cover Last.fm, Libre.fm and ListenBrainz with collection and retry tests. Their reports can contain readable music metadata, so keep them separate from private social delivery. |
| [Project README](https://github.com/mornyeapp/Mornye#readme) and [release notes](https://github.com/mornyeapp/Mornye/releases) | Verify platform coverage, existing user flows, storage options and release changes. Keep network music sources independent of social identity. |

**Important distinction.** Mornye already supports a custom ListenBrainz-compatible endpoint. That endpoint accepts listening reports including titles and artists. Pointing it at a self-hosted server would expose those reports to the operator. Build private sharing on a separate encrypted channel. A local profile, a server account and a selectively shared card are three distinct objects.

## 8. Suggested delivery sequence

| Phase | Deliverable | Evidence needed to proceed |
| --- | --- | --- |
| 0 · Architecture | Repository audit, data-flow map, threat model, platform matrix and protocol choice | Document every path by which play information can leave a device. Establish security review scope and unresolved risks. |
| 1 · Local controls | Privacy settings, card editor with recipient preview, Ghost Mode and simulated recipients | No new network dependency. Automated tests for privacy defaults, restart, queue replay and hidden fields pass. |
| 2 · Private pilot | Self-hosting package, invitation, sign-in, contact verification, encrypted inbox and one-to-one song and card delivery | Demonstrate the first milestone with synthetic data. Document what the test operator can see. |
| 3 · First release | Blocking, identity changes, recovery, export, deletion, quotas, operational guide and migration tests | Independent review of identity, encryption, delivery and client privacy. Resolve release-blocking findings and repeat affected tests. |
| 4 · Social expansion | Selectively opt into live activity, reactions, messages, collaborative playlists, sync and listening rooms | Each feature has separate consent, expiry rules, retained-data inventory and regression coverage. |
| 5 · Federation | Optional verified relationships across two servers, including independently operated communities | Demonstrate interoperability, controlled disclosure, remote blocking, revocation and graceful handling of an unavailable or hostile peer. |

Keep Phase 2 limited to controlled tests until release safeguards are ready. If secure device linking or a platform integration is unresolved, propose a smaller supported pilot with clearly documented limitations. Never use a plaintext social prototype with real listening data.

## 9. Acceptance tests for the first release

Use two trusted clients, an unrelated third account, a self-hosted test server and synthetic tracks with distinctive names. Inspect client event queues, delivery envelopes, server storage, logs, notifications and backups. Test both successful and interrupted sessions. These checks complement independent security review.

| ID | Scenario | Required outcome |
| --- | --- | --- |
| A01 | Fresh install, upgrade, sign-out or unavailable server | Local playback works. No social registration, history import or new background sharing occurs without a deliberate choice. |
| A02 | Someone reuses an expired invitation or looks for a hidden handle | The invite fails. The directory does not reveal the private profile or membership list. |
| A03 | Luna accepts Sam's request | Sam sees only the approved introduction. No automatic access to statistics, friend list or live activity. |
| A04 | Luna shares three fields and hides an artist | The preview and recipient view agree. Hidden text, artwork references and metadata are absent even after decrypting the selected card. |
| A05 | A song arrives while Sam is offline | One copy is delivered after reconnect. Matching stays local until Sam approves a provider request. An ambiguous match prompts a choice. |
| A06 | Operator or unrelated user inspects stored data | No private titles, messages, artwork, profile fields or decryption keys are available to them. Record the remaining visible metadata. |
| A07 | Test server presents a changed contact identity or unapproved device | Sharing pauses. The client clearly requests independent verification and never silently trusts the change. |
| A08 | Ghost Mode is enabled halfway through a song, followed by offline playback, restart and reconnect | No new activity from the private interval is submitted live, queued, replayed or counted in later shared summaries. Previous exposure is explained. |
| A09 | Listener disables Ghost Mode during a private song | The current track stays private. Only the next eligible play can resume previously authorized reports. |
| A10 | Sender blocks a friend or withdraws consent while delivery is pending | Cancel locally pending sends. Suppress future updates. Explain the limits of recall for content already sent. |
| A11 | Device is lost or account access is reset by an operator | The reset alone cannot decrypt history. Revoked devices receive no newly encrypted updates after revocation takes effect. |
| A12 | Restore, export and delete a test account | User-controlled restore works as specified. Deletion removes active records on the reference server. Backup expiry and remote copies are explained. |
| A13 | Notification, error, diagnostic export or failed upload | No private content or secrets appear in generic previews or infrastructure logs. Retry respects current consent. |
| A14 | Administrator upgrades, rolls back and restores a server | Supported clients reconnect safely. Old queued items do not bypass revocation, expired consent or deduplication. |

## 10. Deliverables requested from the planning agent

Return a single actionable plan with these sections.

1. **Repository assessment.** Identify the target revision, reusable modules, proposed new components, license constraints and supported platforms. Flag observations that differ from this brief.
2. **User journeys.** Sketch offline onboarding, server selection, enrollment, recovery, trust verification, profile preview, song sharing, Ghost Mode, blocking, export and deletion. Include failure and empty states.
3. **Threat model and data inventory.** For every field identify its purpose, plaintext readers, storage location, retention, deletion behavior and incident exposure. Include relay metadata, third-party services, local extensions and backups.
4. **Architecture decisions.** Compare viable maintained libraries and hosting options. Recommend one approach, document its risks and identify what requires a prototype or external review.
5. **Contracts and ownership.** Specify the client and server boundaries, schema, user permissions, device lifecycle, queued delivery, notification contents, versioning and migration strategy.
6. **Prioritized backlog.** Give each task an ID, outcome, dependencies, affected modules, privacy impact, effort range with assumptions, acceptance test IDs and rollback plan. Identify the critical path and the smallest independently testable change.
7. **Verification and deployment.** Map tests A01–A14 to automated and manual checks. Include a clean self-hosting walkthrough, upgrade and restore drill, security review, release blockers and ongoing maintenance.
8. **Decisions for the owner.** Ask only questions that materially change privacy, compatibility, cost or scope. For each, provide a recommended default and the consequences of choosing it.

### Questions to resolve early

- Which client platforms can support strong device storage and account enrollment on arbitrary self-hosted domains for the first pilot?
- How much routing metadata can the operator retain, and can it infer friendships? Set concrete limits and make them visible at signup.
- What is the recovery experience if the listener loses the last device or the server disappears? Which data remains exportable?
- Should a first release support multiple devices or wait until verified linking and revocation are reviewed?
- Can the client keep a private listening interval out of all reports and derived statistics across every supported playback path? Identify any exceptions before promising that behavior.

**Planning priority.** Start by proving that a listener can privately recommend one song to a verified friend on someone else's server. Every additional feature must preserve that trust boundary.

## 11. Technical references

- [Signal profiles](https://support.signal.org/hc/en-us/articles/360007059952-Edit-my-Profile) and [contact verification](https://support.signal.org/hc/en-us/articles/360007060632-What-is-a-safety-number-and-why-do-I-see-that-it-changed) illustrate encrypted profiles and independently verified identities.
- The [FIDO passkeys overview](https://fidoalliance.org/passkeys/) describes account authentication. Evaluate it separately from content recovery and device trust.
- [Messaging Layer Security architecture, RFC 9750](https://www.rfc-editor.org/rfc/rfc9750.html) and [protocol, RFC 9420](https://www.rfc-editor.org/rfc/rfc9420.html) are references for evaluating group messaging and metadata limitations. No protocol selection has been made.
- [OWASP Mobile Application Security Verification Standard](https://mas.owasp.org/MASVS/) and the [OWASP logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) provide a starting point for test coverage.
- [ListenBrainz core API](https://listenbrainz.readthedocs.io/en/latest/users/api/core.html) documents existing external reporting semantics.
- [Funkwhale federation](https://docs.funkwhale.audio/stable/developer/federation/index.html) demonstrates cross-server music communities and remote profiles.
