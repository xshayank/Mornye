# 003 — Ghost Mode UI

Stage 1 · Depends on: 002 · Brief: §3, acceptance A08/A09 (manual)
Branch: `social/003-ghost-mode-ui`

## Outcome

Ghost Mode is reachable in one tap from Now Playing and from privacy
settings, its state is always visible while on, and the user understands
exactly what it does and does not do.

## Work

1. Toggle in Now Playing (match existing icon/action conventions in
   `lib/screens/now_playing_screen.dart`) and in settings near the
   existing statistics/scrobbling controls
   (`lib/widgets/scrobble_settings.dart`, playback settings).
2. Persistent indicator while active (not a dismissible toast), naming
   the affected device. Material and Cupertino variants, RTL-safe,
   accessible labels, works on small screens.
3. First-enable explainer sheet, plain language:
   - stops statistics, scrobbling, Discord presence, Link history sync
   - current song handling (brief §3 rules)
   - what it cannot do: recall already-sent data, hide playback from a
     streaming provider, change other devices instantly
4. Held-queue UI: if scrobbles were queued before enabling, offer
   "discard" / "send later" explicitly. Never auto-send on disable.
5. Strings in `lib/l10n/arb/app_en.arb` only (Crowdin handles the rest);
   regenerate l10n per CONTRIBUTING. Settings search catalog entry
   (`lib/utils/settings_search_catalog.dart`) if that is the convention.
6. Widget tests + screenshots (light/dark, Material/Cupertino, RTL).

## Non-goals

No new privacy features beyond exposing 002. No social onboarding.

## Acceptance

Manual A08/A09 walkthrough on a real device recorded in the PR.
`fvm flutter analyze` + `fvm flutter test` green. UI matches Mornye's
existing design language — no new visual style invented for this feature.
