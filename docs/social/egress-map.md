# Mornye Egress Audit & Privacy Gate Design

Audited against fork commit `a8f586ff6` (upstream `mornyeapp/Mornye` `9a11d2278`, version `5.6.1+185`) on 2026-12-30.  
Task: [001-egress-audit.md](tasks/001-egress-audit.md) · Brief: [brief.md](brief.md) §3, §4, §7, §8 (Phase 0).  
Scope: documentation only. No production code, settings, or `.gitignore` changes are made here.

---

## 1. Executive Summary & Findings Missed by the Brief

Mornye currently has **no unified privacy gate or Ghost Mode switch**. Suppression is scattered across `MainShell`, `MusicPlayerRuntime.configure()`, `MusicPlayerHandler._configurePersonalization()`, and each `Scrobbler`'s own store.

The table below lists every critical gap and every egress or play-data path found in the codebase that [brief.md](brief.md) did not mention.

| # | Path or gap | Type | Default | Missed by brief? |
|---|---|---|---|---|
| 1 | **Discord Rich Presence** (Desktop IPC, Android Social SDK, iOS OAuth SDK) | External internet egress | Off | Yes |
| 2 | **`DiscordArtworkResolver`** (queries enabled metadata extensions with playing track title + artist *before* the 15s Discord throttle) | External internet egress | Follows Discord RP | Yes |
| 3 | **Mornye Link history sync** (`GET/POST /mornye/v1/history` + `/mornye/v1/history/artwork`) & statistics DB v2 triggers | LAN / paired peer egress | On once paired | Yes |
| 4 | **Subsonic `scrobble` RPC bypass** (`POST/GET /rest/scrobble` writes straight to `listening`, skipping `ListeningRecorder` and `listeningStatisticsEnabled`) | LAN -> local DB bypass | On once paired | Yes |
| 5 | **Mornye Link real-time playback** (`LinkPhoneSession` WS `player.state` + 200-track queue, `getPlayQueue`, `player/details`, `handoff/current`, `devices`, idle `together/time`, `LinkLyricsTranslations`, `LinkSoundSync` lyric offsets) | LAN / paired peer egress | On once paired (except `SoundSync`) | Yes |
| 6 | **Headless startup gap** (`ListeningRecorder._enabled` defaults `true` and is only synced in `MainShell`, never in `main.dart` or `MusicPlayerRuntime.configure()`) | Startup race / local trace | Always records headless | Yes |
| 7 | **`HomeRecommendations`** (sends up to 15 top-played tracks from the last 4 weeks as 3 daily extension seeds) | External internet egress | **On** | Yes |
| 8 | **Radio Browser click telemetry** (`GET /json/url/<station_uuid>` on every directory station start, no opt-out) | External internet egress | **Always on** | Yes |
| 9 | **AI lyrics auto-translate** (sends track title, artist, and lyric lines automatically on play when enabled) | External internet egress | Off | Yes |
| 10 | **Podcast external chapters** (`GET episode.chaptersUrl` when playing episodes declaring external Podcasting 2.0 chapters) | External internet egress | On when feed has URL | Yes |
| 11 | **`AutoplayHistory`** (`autoplay_rotation_v1.json`, chronological SHA-256 play fingerprints, no setting, omitted from `resetAutoplayLearning()`, exported in backups) | Local persistent trace | **Always on** | Yes |
| 12 | **`AutoplayTaste` / `AutoplayRanker` / `SuggestionOutcomes` / `SongAnalysis`** (plaintext `artist\|title` + `at` in `autoplay_taste.db`, also read by `profileRhythmProvider`) | Local persistent trace | On (`SongAnalysis` off) | Yes |
| 13 | **Unencrypted `.sflb` backups + `AutoBackupRunner`** (plaintext ZIP incl. `learning.ndjson`, `radio.recents`, spoken progress, `song_lyrics_offsets_v1`; manual export keeps copy in `Documents/backups/`) | Local/cloud file exposure | Manual / Auto off | Partially |
| 14 | **Cross-extension "Share link"** (queries all enabled metadata extensions with title/artist/type) | External internet egress | User-triggered | Yes |
| 15 | **Local Player API** (`127.0.0.1:47821`, Bearer-protected HTTP server for Stream Deck/accessories) | Local HTTP API | Off | Yes |
| 16 | **Android `MediaMetadataCompat` `extras` leak** (raw `source`, `originSource`, `resolvedSource`, `artCacheFile` paths forwarded to OS media controllers) | Local OS exposure | Always on on Android | Yes |
| 17 | **Home screen widget persistence with 0 widgets** (Android SharedPreferences / iOS App Group `player.json` still written when no widget is installed) | Local OS exposure | Always on on mobile | Yes |
| 18 | **`ERROR`/`FATAL` log bypass & playback logging** (writes track titles and full file paths even when `enableLogging == false`; unredacted on-disk crash artifacts) | Local diagnostic trace | `ERROR` always on | Partially |

---

## 2. Playback Startup & Signal Flow

Collection-time suppression only works if privacy policy is loaded **before** playback restoration or listener binding begins. Current initialization runs in this order:

1. **Preferences load**: `loadStartupPreferences()` ([startup_preferences.dart](../../lib/services/startup_preferences.dart#L28-L50)) gets `SharedPreferences` (on Linux/Windows, invalid `shared_preferences.json` is moved aside to `shared_preferences.damaged-<ms>.json` and empty defaults are reloaded, [startup_preferences.dart](../../lib/services/startup_preferences.dart#L34-L80)).
2. **Android headless gate**: If launched without an Activity (Android Auto / media browser), `_startBackgroundPlayback()` fires ([main.dart](../../lib/main.dart#L146-L163), [main.dart](../../lib/main.dart#L560-L599)) and `_startBrowserPlayback()` ([main.dart](../../lib/main.dart#L613-L616)) runs.
3. **Bootstrap settings & pre-`runApp` configure**: `loadBootstrapSettings(prefs)` returns `const AppSettings()` on missing or corrupt JSON ([settings_provider.dart](../../lib/providers/settings_provider.dart#L118-L136)). Then `musicPlayerRuntime.configure(bootstrapSettings)` runs ([main.dart](../../lib/main.dart#L262-L286), [music_player_runtime.dart](../../lib/services/music_player_runtime.dart#L646-L726)), configuring audio output, `LockPlayerService`, `SongAnalysis`, and `SuggestionOutcomes` — **but not `ListeningRecorder` or `DiscordPresenceService`**.
4. **Post-`runApp` hooks**: `musicPlayerRuntime.startSongAnalysis()` subscribes to `mediaItemEvents()` ([main.dart](../../lib/main.dart#L373), [music_player_runtime.dart](../../lib/services/music_player_runtime.dart#L730-L736)). Assistant, App Actions, and mobile `PlayerWidgetService` hooks trigger `restorePersistedPlaybackSession(); initMusicPlayer();` on demand ([main.dart](../../lib/main.dart#L375-L427)).
5. **Eager initialization**: First post-frame callback initializes desktop Link host/presence, `NotificationService`, `watchStationMoves(ref)` / `noteBrowserStarts(ref)` ([media_kinds_wiring.dart](../../lib/providers/media_kinds_wiring.dart#L84-L114)), Android `watchLockPlayer(ref)`, and iOS `SystemSearchSync` ([main.dart](../../lib/main.dart#L754-L797)).
6. **`MornyeApp.build`**: Attaches `_linkPairedSyncProvider` (collections + history sync, sound sync, profile sync, app settings sync) and Link feature/host providers ([app.dart](../../lib/app.dart#L396-L449)).
7. **`MainShell` mount** — the **only** place `ListeningRecorder` and `DiscordPresenceService` receive settings today:
   - `MainShell.didChangeDependencies`: sets `DiscordPresenceService.instance.setEnabled(...)` and `listeningRecorder.setEnabled(...)` ([main_shell.dart](../../lib/screens/main_shell.dart#L318-L360)).
   - `MainShell.build`: listens to `settingsProvider` for both flags ([main_shell.dart](../../lib/screens/main_shell.dart#L1388-L1415)).
   - `MainShell.initState` post-frame: triggers `unawaited(_restorePlayback())` ([main_shell.dart](../../lib/screens/main_shell.dart#L455), [main_shell.dart](../../lib/screens/main_shell.dart#L555-L564)) and later `autoBackupRunnerProvider.check()` ([main_shell.dart](../../lib/screens/main_shell.dart#L574)).
8. **Lazy handler init (`MusicPlayerRuntime._initialize()`)**: Runs on first playback or valid session restore ([music_player_runtime.dart](../../lib/services/music_player_runtime.dart#L866-L921)). Constructs `MusicPlayerHandler` whose `_init()` subscribes `mediaItem` and `playbackState` to `recordListening()` ([music_player_service.dart](../../lib/services/music_player_service.dart#L706-L777)), feeding both `_runtime.personalization.updatePlayback(...)` and `_dependencies.recorder.update(...)`. Immediately afterward, runtime binds `PlayerWidgetService`, `LockPlayerService.feed`, `DiscordPresenceService`, and the three scrobblers (`lastfm`, `librefm`, `listenBrainz`) ([music_player_runtime.dart](../../lib/services/music_player_runtime.dart#L891-L912)).

### Headless / Background Startup Gap
- `ListeningRecorder._enabled` defaults to **`true`** ([listening_statistics.dart](../../lib/services/listening_statistics.dart#L168)).
- Because `listeningRecorder.setEnabled(...)` is only called from `MainShell` ([main_shell.dart](../../lib/screens/main_shell.dart#L357), [main_shell.dart](../../lib/screens/main_shell.dart#L1412)), any Android Auto, Assistant, or home-widget playback before `MainShell` mounts records statistics even when `listeningStatisticsEnabled == false`.

### Playback Signal & Instance Identity
- Track starts/transitions go through `_loadIndex()` ([music_player_service.dart](../../lib/services/music_player_service.dart#L3518)), `_MusicGapless.handoff()` ([music_player_gapless.dart](../../lib/services/music_player_gapless.dart#L367-L458)), and `_MusicAutoMix._start()` ([music_player_automix.dart](../../lib/services/music_player_automix.dart#L495-L545)).
- Every play (including repeat-one) increments `MusicPlayerHandler._playbackInstance` ([music_player_service.dart](../../lib/services/music_player_service.dart#L294), [music_player_service.dart](../../lib/services/music_player_service.dart#L3569), [music_player_gapless.dart](../../lib/services/music_player_gapless.dart#L421), [music_player_automix.dart](../../lib/services/music_player_automix.dart#L512)), emitted in `MediaItem.extras['playbackInstance']` ([playable_media.dart](../../lib/services/playable_media.dart#L201), [playable_media.dart](../../lib/services/playable_media.dart#L247)).
- Metadata edits, pause, resume, and seek keep the same `playbackInstance`, making it the right token for tainting the current track under Ghost Mode.

---

## 3. Egress & Play-Data Path Inventory

### 3.1 Listening Statistics Recorder & Derived Aggregates

- **Locations**: [listening_statistics.dart](../../lib/services/listening_statistics.dart#L151-L476), [music_player_service.dart](../../lib/services/music_player_service.dart#L706-L829), [link_history_sync_schema.dart](../../lib/services/link/sync/link_history_sync_schema.dart#L12-L111), [listening_statistics_provider.dart](../../lib/providers/listening_statistics_provider.dart), [listening_rewind.dart](../../lib/services/listening_rewind.dart), [listening_chart.dart](../../lib/services/listening_chart.dart), [listening_spans.dart](../../lib/services/listening_spans.dart), [played_songs_provider.dart](../../lib/providers/played_songs_provider.dart), [profile_overview_provider.dart](../../lib/providers/profile_overview_provider.dart#L849-L885).
- **Trigger**: `mediaItem` and distinct `(playing && ready, completed || idle)` changes in `MusicPlayerHandler._init()` calling `recordListening()`. Songs only (`mediaKindOf(playing).isSong`); radio/podcast/book pass `null`. Uses monotonic `Stopwatch` elapsed time (not seek position), splitting across local midnight and counting `plays++` once after 30 s audible in a session.
- **Exact fields / schema** (`listening_statistics.db`, schema v2):
  - `listening(day, track_key, title, artist, album, artwork, milliseconds, plays)` PK `(day, track_key)`. `track_key` is `extras['source']` or `item.id`; `artwork` is a durable cover ref.
  - `listening_sync_state(id=1, device_id, seq, applying)` (random 16-byte hex `device_id`).
  - `listening_sync(origin, day, track_key, local_key, title, artist, album, artwork, milliseconds, plays, seq)` PK `(origin, day, track_key)`, populated by `AFTER INSERT` / `AFTER UPDATE` triggers (`listening_sync_insert`, `listening_sync_update`) whenever `applying = 0` and `milliseconds` or `plays` grow.
- **Destination / storage**: Local SQLite under `appDatabaseDirectory()/listening_statistics.db` (mobile `Documents/`, desktop `ApplicationSupport/`). Feeds Rewind, chart/spans, played songs, profile overview, `HomeRecommendations` seeds, Mornye Link history sync, and `learning.ndjson` backups. Note: `profileRhythmProvider` ([profile_overview_provider.dart](../../lib/providers/profile_overview_provider.dart#L876-L885)) also reads `autoplay_taste.db`'s `plays` table directly.
- **Default**: `AppSettings.listeningStatisticsEnabled = true` ([settings.dart](../../lib/models/settings.dart#L981)); `ListeningRecorder._enabled = true` ([listening_statistics.dart](../../lib/services/listening_statistics.dart#L168)).
- **Queue / retry / retention**: In-memory `_pending[(day, track.key)]` flushed every 10 s while `!idle` (`_scheduleListeningFlushes()`, [music_player_service.dart](../../lib/services/music_player_service.dart#L816-L829)) and on demand by UI/Link/backup/dispose. Failed DB writes merge `batch` back into `_pending` for retry. No automatic retention limit. `clear()` deletes `listening` only — **not `listening_sync`** ([listening_statistics.dart](../../lib/services/listening_statistics.dart#L386)).
- **Suppression (collection-time)**: Must suppress inside `ListeningRecorder` (aggregated `(day, track)` rows cannot be un-mixed later).
- **Bugs/gaps to fix in task 002**:
  1. `setEnabled(false)` calls `checkpoint()` *before* flipping `_enabled = false` and does **not** reset `_sessionMilliseconds` or `_counted` ([listening_statistics.dart](../../lib/services/listening_statistics.dart#L193-L197)), so pre-Ghost elapsed time carries over across a private interval.
  2. `ListeningRecorder` does not track `playbackInstance` (needed for A09 disable-mid-song tainting).
  3. Headless startup gap (section 2).
  4. Link Subsonic `scrobble` RPC bypasses `ListeningRecorder` completely (section 3.4).

### 3.2 Scrobblers: Last.fm, Libre.fm, ListenBrainz (Official & Custom)

- **Locations**: [scrobbler.dart](../../lib/services/scrobbling/scrobbler.dart#L46-L470), [scrobble_listening.dart](../../lib/services/scrobbling/scrobble_listening.dart#L37-L213), [scrobble_store.dart](../../lib/services/scrobbling/scrobble_store.dart#L38-L219), [lastfm_api.dart](../../lib/services/lastfm/lastfm_api.dart#L8-L201), [lastfm_service.dart](../../lib/services/lastfm/lastfm_service.dart#L14-L55), [lastfm_store.dart](../../lib/services/lastfm/lastfm_store.dart#L18-L26), [listenbrainz_api.dart](../../lib/services/listenbrainz/listenbrainz_api.dart#L9-L229), [listenbrainz_service.dart](../../lib/services/listenbrainz/listenbrainz_service.dart#L8-L89), wired in [music_player_runtime.dart](../../lib/services/music_player_runtime.dart#L905-L911).
- **Trigger**: `handler.mediaItem` and distinct `(playing, speed, processingState)`. Songs only (`mediaKindOf(item).isSong`). Rejects empty or localized unknown title/artist.
  - `nowPlaying`: fires immediately on active `_playing` transition when `!_announced`; pause resets `_announced = false`, so resuming re-announces. Fire-and-forget (no retry, **no remote clear API** exists on any of the three services).
  - `scrobble`: accrues monotonic `Stopwatch` time scaled by `speed`; requires `duration > 30s` and qualifies at `min(duration / 2, 4 min)`. Uses `extras['playbackInstance']` so repeat-one counts as a new listen while seeks/metadata edits do not.
- **Exact fields**:
  - Last.fm / Libre.fm (form-encoded POST, MD5 `api_sig`): `track`, `artist`, optional `album`, optional `duration` (seconds), `timestamp` (UTC Unix seconds on scrobble), `sk`, `api_key`. No ISRC/MBID/paths.
  - ListenBrainz / custom (JSON POST, `Authorization: Token <token>`): `listen_type` (`playing_now` / `single` / `import`), `listened_at` (scrobble only), `artist_name`, `track_name`, optional `release_name`, `additional_info` (`duration_ms`, validated uppercase `isrc`, positive `tracknumber`, `media_player: "Mornye"`, `submission_client: "Mornye"`, `submission_client_version`). No MBIDs/paths.
- **Destinations & credentials**:
  - Last.fm: `https://ws.audioscrobbler.com/2.0/` (requires build-time `LASTFM_API_KEY`/`LASTFM_API_SECRET`).
  - Libre.fm: `https://libre.fm/2.0/` (bundled client key `mornyemusicplayerlibrefmclient01`).
  - ListenBrainz: `https://api.listenbrainz.org/1/submit-listens` or user custom URL (HTTPS required except loopback/RFC1918/link-local/ULA/`.local`).
  - Sessions in `FlutterSecureStorage` using [secure_storage_options.dart](../../lib/services/secure_storage_options.dart#L5-L18); switches in `SharedPreferences` (`{lastfm,librefm,listenbrainz}_scrobbles_v1`).
- **Default**: Disconnected, `enabled = false`, `nowPlaying = true` ([scrobble_store.dart](../../lib/services/scrobbling/scrobble_store.dart#L156-L157)). Signing in automatically sets `enabled = true`.
- **Queue / retry / retention**: Write-ahead atomic JSON queue at `<AppSupport>/scrobble_queues/<stateKey>.json` (14-day TTL, 2000-entry FIFO cap, 50-item batches, single-item isolation on HTTP 400/413/non-retryable Last.fm refusals). Periodic 30 s retry timer while `_active` and pending entries match current `username`. No `connectivity_plus` listener — reconnect waits for next 30 s tick, scrobble, restart, or manual tap. `disconnect()` clears the queue; `reauthenticate` retains it.
- **Suppression (collection-time + persisted queue hold)**:
  - Do **not** call `_listening.tick()` when entering Ghost Mode (unlike `setEnabled(false)` at [scrobbler.dart](../../lib/services/scrobbling/scrobbler.dart#L316-L324)). Reset `_listening` and suppress the tainted `playbackInstance` so no new `nowPlaying` or `scrobble` fires.
  - Mark pre-existing queued entries with a persisted `held: true` flag so reconnect, restart, or disabling Ghost Mode never silently sends them; expose explicit `discardHeldQueue()` and `releaseHeldQueue()` APIs (UI in task 003).
  - Document that an already-sent `nowPlaying` status cannot be cleared remotely and expires on the external service.

### 3.3 Discord Rich Presence & `DiscordArtworkResolver` (All 5 Platforms)

- **Locations**: [discord_presence_service.dart](../../lib/services/discord_presence_service.dart#L25-L446), [discord_artwork_resolver.dart](../../lib/services/discord_artwork_resolver.dart#L12-L196), [discord.rs](../../rust_backend/crates/desktop/src/discord.rs#L19-L324), [third_party/mornye_discord/README.md](../../third_party/mornye_discord/README.md), bound in [music_player_runtime.dart](../../lib/services/music_player_runtime.dart#L902), enabled from [main_shell.dart](../../lib/screens/main_shell.dart#L353-L355) and [main_shell.dart](../../lib/screens/main_shell.dart#L1408).
- **Trigger**: Listens to `handler.mediaItem` and `handler.playbackState`. Distinct updates are coalesced to **1 per 15 s** (`<= 2s` timestamp drift tolerance). Pause, stop, not-ready, or disable immediately sends `clear` / `shutdown`.
  - **`MediaKind` gap**: Unlike scrobblers, `discordPresencePayload()` does **not** exclude `radio`, `episode`, or `book` (only `isLive` omits `start`/`end` timestamps).
- **Exact fields**:
  - Discord activity (App ID `1549854098801692862`, type `Listening`): `title` (<=128 runes), `artist` / `state` (<=128 runes), `artwork` (validated public HTTPS URL only, allowlisted sizing params, <=300 chars), `start` / `end` timestamps (seconds on mobile SDK, ms on desktop IPC). Omits album, buttons, IDs, file paths, `content://`.
  - **Second external egress (`DiscordArtworkResolver`)**: Fires **immediately** on track key change — *before* the 15 s Discord throttle — whenever `artUri` is not already a public HTTPS URL (almost all local/SAF/NAS tracks). Checks `HistoryDatabase` first, then sequentially calls `PlatformBridge.searchTracksWithMetadataProvider(provider, '${item.title} ${item.artist}', limit: 8)` across every enabled metadata provider extension (6 s per provider, 20 s deadline, in-memory LRU 64 entries: 60 min hit / 5 min miss). **Side effect**: `platform_bridge.dart` logs the search query when `enableLogging == true` (section 3.11).
- **Destinations**:
  - Desktop: local Unix socket / Windows named pipe `discord-ipc-0..9` -> Discord client -> Discord servers.
  - Android: Social SDK Binder IPC to `com.discord` -> Discord servers.
  - iOS: Social SDK OAuth PKCE (`discord_presence_refresh_token` in `FlutterSecureStorage`, access token in memory) -> Discord servers.
  - Artwork resolver: every enabled metadata extension's catalog API (plus Discord clients/servers fetching the resolved `large_image` URL).
- **Default**: `AppSettings.discordRichPresenceEnabled = false` ([settings.dart](../../lib/models/settings.dart#L867)).
- **Queue / retry**: No durable queue. 30 s retry timer when `unavailable`.
- **Suppression (collection-time)**: Gate at the top of `DiscordPresenceService._schedule()` **before** `_loadArtwork` — cancels `_pending`, increments `_artworkRequest` (dropping in-flight extension lookups), and immediately sends `clear` if `_visible` (preserving any iOS OAuth refresh token).

### 3.4 Mornye Link (History Sync, Real-Time Playback, Relays & Auxiliary Syncs)

Host sharing is **off by default** (`link_desktop_enabled = false`, `link_phone_host_enabled = false`, [link_desktop_host.dart](../../lib/services/link/desktop/link_desktop_host.dart#L61-L74)). Once paired, all host endpoints default to `Grant::Everything` ([permissions.rs](../../rust_backend/crates/link/src/permissions.rs#L88)) and phone permissions default to `linkComputerDefaults` (all true except `relay` on phone hosts, [link_computer_permissions.dart](../../lib/services/link/features/link_computer_permissions.dart#L15-L36)). Transport is HTTPS/WSS over LAN (pinned self-signed cert) or user-confirmed public HTTPS URL ([link_client_http.dart](../../lib/services/link/client/link_client_http.dart#L56-L95)).

| Sub-path | Locations | Trigger | Exact fields / scope | Default (once paired) | Queue / retry | Suppression |
|---|---|---|---|---|---|---|
| **History sync** (`GET/POST /mornye/v1/history`) | [link_sync_runner.dart](../../lib/services/link/sync/link_sync_runner.dart#L23-L450), [link_history_sync_store.dart](../../lib/services/link/sync/link_history_sync_store.dart#L34-L211), [link_sync_handlers.dart](../../lib/services/link/sync/link_sync_handlers.dart#L210-L244), [link_sync_protocol.dart](../../lib/services/link/sync/link_sync_protocol.dart#L183-L257) | WS connect, 10 min timer, piggyback on collection edits (1 min cooldown), manual `syncNow()`, permission re-grant; calls `listeningRecorder.flush()` before push | `origin`, `day`, `trackKey`, `title`, `artist`, `album`, `ms`, `plays`, optional remote `http(s)` `artwork`. Pages of 500 (POST cap 2000). Both desktop AND phone hosts expose this. | **On** (`LinkPermission.collections`) | SQLite `listening_sync` by `seq`; cursors in `SharedPreferences` | Collection-time in `ListeningRecorder` (primary) + pause `_syncHistory` while Ghost Mode ON |
| **History artwork repair** (`GET/POST /mornye/v1/history/artwork`) | [link_history_artwork.dart](../../lib/services/link/sync/link_history_artwork.dart#L79-L428), [link_sync_handlers.dart](../../lib/services/link/sync/link_sync_handlers.dart#L246-L252) | Runs after every history pull/push | Snapshots **all** `listening` rows (`ms > 0 \|\| plays > 0`): `{key, title, artist, album}`, SHA-256 artwork hashes, remote URL or <=256px base64 PNG (128 MiB store) | **On** (`LinkPermission.collections`) | Paged by cursor (100 tracks) | Clean if private plays never enter `listening`; pause with `_syncHistory` |
| **Subsonic `scrobble` RPC bypass** (`GET/POST /rest/scrobble`) | [forward.rs](../../rust_backend/crates/link/src/subsonic/forward.rs#L144-L170), [link_sync_handlers.dart](../../lib/services/link/sync/link_sync_handlers.dart#L543-L570) | Connected Subsonic/phone client calls `scrobble` with `submission != false` | Writes `durationMs` + `1` play directly to `listening` via `writeListeningDeltas`, **bypassing `ListeningRecorder` & `listeningStatisticsEnabled`** (triggers `listening_sync_*`!) | **On** (`Permission::Collections`) | Immediate | Gate inside `LinkSyncHandlers.scrobble` on Ghost Mode (and `listeningStatisticsEnabled`) |
| **Phone -> Host `player.state`** (`LinkPhoneSession`) | [link_phone_session.dart](../../lib/services/link/features/link_phone_session.dart#L25-L313), [link_phone_features.dart](../../lib/services/link/features/link_phone_features.dart#L519-L592), [link_protocol.dart](../../lib/services/link/link_protocol.dart#L946-L1035) | WS connect, 250 ms debounce on player change, 15 s heartbeat while playing | Current `TrackRef` (`title`, `artist`, `album`, `durationMs`, `isrc`, `matchKey`, `songId`, `serverId`, `fileId`, `kind`), `playing`, `positionMs`, **window of up to 200 queued `TrackRef`s**, modes, volume; desktop stores & relays busy state to other phones | **On** (`LinkPermission.player`; host accepts incoming with `Need::Nothing`) | No persistent queue; reconnect re-push | Send one idle `LinkPlayerState` on Ghost Mode entry, then suppress pushes & reject remote `play_on_desktop`/handoff pulls |
| **Host -> Clients real-time endpoints** (`player.state`, `state`, `player/details`, `handoff/current`, `devices`, `getPlayQueue`, `together/time`) | [link_desktop_host.dart](../../lib/services/link/desktop/link_desktop_host.dart#L1596-L1683), [link_desktop_host.dart](../../lib/services/link/desktop/link_desktop_host.dart#L2455-L2494), [link_desktop_ops.dart](../../lib/services/link/desktop/link_desktop_ops.dart#L206-L248), [link_desktop_ops.dart](../../lib/services/link/desktop/link_desktop_ops.dart#L628-L672), [link_playback_details.dart](../../lib/services/link/link_playback_details.dart#L61-L161), [link_together_host.dart](../../lib/services/link/together/link_together_host.dart#L68-L81), [forward.rs](../../rust_backend/crates/link/src/subsonic/forward.rs#L171-L208) | WS push (250 ms + 15 s) or client/Subsonic GET/POST | Full `LinkPlayerState` + 200-track queue; local audio specs + 384px cover (persisted to phone `CoverStore`); OpenSubsonic `getPlayQueue` (up to 1000 `songIds`); **note `GET /mornye/v1/together/time` leaks current track even when no Play Together session is active** | **On** (`Permission::Player`) | Bounded WS queue (64 msgs / 8 MiB) | Return idle `LinkPlayerState` / empty queue / `unavailable` on all 7 paths while Ghost Mode ON or track tainted |
| **Mirrored playback & iOS Now Playing extension** | [link_remote_playback.dart](../../lib/services/link/features/link_remote_playback.dart#L33-L147), [link_ios_now_playing.dart](../../lib/services/link/features/link_ios_now_playing.dart#L15-L263), [link_phone_playback.dart](../../lib/services/link/desktop/link_phone_playback.dart#L15-L321) | Follows host/phone `player.state` (`followDesktop = true` by default); phone local play sends `pause` to desktop | Track title/artist/album/duration/artwork + pairing credentials sent to iOS 27+ Now Playing extension | **On** (`followDesktop`) | 5 s retry on iOS extension error | Silenced upstream when source suppresses `player.state`; optionally suppress `pauseDesktop()` side-effect in Ghost Mode |
| **Handoff & file relay** (`handoff/play`, `PUT /mornye/v1/files/<id>`) | [link_handoff.dart](../../lib/services/link/features/link_handoff.dart#L226-L237), [link_desktop_ops.dart](../../lib/services/link/desktop/link_desktop_ops.dart#L352-L442) | Explicit handoff OR remote `play_on_desktop` command | Up to 200 `TrackRef`s + transient audio uploads (current + 3–5 ahead, 1 GiB send budget, 4 GiB host `receivedDir` FIFO cache) | Available when paired (`player` / `relay`) | Upload queue | Block remote-initiated pulls in Ghost Mode; confirm explicit user handoff |
| **Play Together** (`lib/services/link/together/*`) | [link_together_controller.dart](../../lib/services/link/together/link_together_controller.dart#L61-L405), [link_together_host.dart](../../lib/services/link/together/link_together_host.dart#L194-L243), [link_together_coordinator.dart](../../lib/services/link/together/link_together_coordinator.dart#L130-L131) | Explicit session start | 1 s poll + WS `together.state` (`track`, `index`, `playing`, `positionMs`, `durationMs`, actions) | **Off** (opt-in per session) | None (3 failures end session) | End active session and block starting while Ghost Mode ON; gate idle `together/time` |
| **Lyrics translations WS bus** (`LinkLyricsTranslations`) | [link_lyrics_translations.dart](../../lib/services/link/link_lyrics_translations.dart#L1-L88), [link_phone_features.dart](../../lib/services/link/features/link_phone_features.dart#L548-L558) | Viewing/auto-translating lyrics or WS reconnect | WS `lyrics.translation` / `lyrics.translation.request` with SHA-256 `sourceHash` + lines (desktop relays to all other phones) | **On** (`LinkPermission.catalog`) | In-memory 50-entry LRU | Suppress `_send()` and `connected()` while Ghost Mode ON or track tainted |
| **Sound sync** (`POST /mornye/v1/preferences`) | [link_sound_sync_protocol.dart](../../lib/services/link/sync/link_sound_sync_protocol.dart#L1-L496), [link_sound_sync_runner.dart](../../lib/services/link/sync/link_sound_sync_runner.dart#L55-L74) | Switch on, connect, edits (3 s debounce) | EQ presets, normalization/AutoMix params, and **plaintext `songLyricOffset` (`"title\|artist"` -> `offsetMs`, `updatedMs`)** | **Off** (`link_phone_sync_sound = false`) | `SharedPreferences` ledger (1000 items) | Suppress writing/syncing `songLyricOffset` for tainted/Ghost Mode tracks |
| **Collection sync** (`GET/POST /mornye/v1/collections`) | [link_collection_sync_store.dart](../../lib/services/link/sync/link_collection_sync_store.dart#L1-L499), [link_sync_handlers.dart](../../lib/services/link/sync/link_sync_handlers.dart#L187-L539) | Explicit loved/wishlist/playlist/favorite-artist edits (5 s debounce) | Explicit user collection items + tombstones (no passive play counts or taste) | **On** (`LinkPermission.collections`) | SQLite `link_sync_changes` | Explicit user action; warn only if desired during Ghost Mode |
| **Profile & App Settings sync** | [link_profile_sync.dart](../../lib/services/link/sync/link_profile_sync.dart#L1-L330), [link_app_settings_sync.dart](../../lib/services/link/sync/link_app_settings_sync.dart#L1-L133) | Switch on, connect, edits (3 s debounce) | Profile: `name`, `photo`, `shape` only (**no bio, no stats**). App settings: 16 scalar prefs (**no taste/play data**). Desktop hosts only. | **Off** | `SharedPreferences` ledger | No play data; keep `ghostModeEnabled` **out** of `link_app_settings_sync` (device-local per brief §3) |

### 3.5 Autoplay Personalization, Taste Learning, Rotation History & Home Recommendations

| Component | Locations | Storage / Destination | Exact fields | Default | Queue / retry | Suppression |
|---|---|---|---|---|---|---|
| **`AutoplayPersonalization`** | [autoplay_personalization.dart](../../lib/services/autoplay_personalization.dart#L500-L763), [music_player_service.dart](../../lib/services/music_player_service.dart#L874-L894) | Local `ApplicationSupport/preference_blobs/autoplay_model_v1.json` (+ `learning.ndjson` backup) | Hashed AdaGrad weights (4096×2 f64) & artist/genre arms (<=2048×12B FNV-1a). No raw titles/paths. | `autoplayPersonalization = true` ([settings.dart](../../lib/models/settings.dart#L886)) | 30 s debounce + pause/stop/dispose flush | Collection-time: discard active session on Ghost Mode entry without `finish()`, gate `begin`/`updatePlayback`/`replayed`/`endorse` |
| **`AutoplayTaste`** (+ Rust `native_autoplay_taste.rs`) | [autoplay_taste.dart](../../lib/services/autoplay_taste.dart#L396-L477), [native_autoplay_taste.rs](../../rust_backend/crates/mobile/src/native_autoplay_taste.rs#L1-L476) | Local `appDatabaseDirectory()/autoplay_taste.db` (+ `plays` in `learning.ndjson` backup) | `plays`: **`at` ms, `kind`, `reward`, plaintext normalized `song` (`artist\|title`), `artist`** (cap 5000). `vectors`: 16×f32 embeddings (<=3000 tokens). Rust job is pure/stateless. | Follows `AutoplayPersonalization` (no own flag) | 10 s debounce | Upstream collection-time: stops when `personalization.feedback` stops; **read by `profileRhythmProvider`** |
| **`AutoplayRanker`** | [autoplay_ranker.dart](../../lib/services/autoplay_ranker.dart#L380-L499) | Local `appDatabaseDirectory()/autoplay_ranker.db` (+ `learning.ndjson`) | `outcomes`: `at` ms, `reward`, `weight`, score-component JSON (no song identity), cap 2000 | Follows `AutoplayPersonalization` | 10 s debounce | Upstream collection-time (`learning` + `personalization.feedback`) |
| **`SuggestionOutcomes`** | [suggestion_outcomes.dart](../../lib/services/suggestion_outcomes.dart#L369-L625) | Local `appDatabaseDirectory()/suggestion_outcomes.db` (+ `learning.ndjson`) | `mix_outcomes` (`at`, `kind`, `played`), `impressions` (`day`, 32-bit FNV-1a `song`, `at`, `rank`, `actions`), cap 2000 each | `enabled = autoplayPersonalization && playerMode == 'internal'` | Microtask batch | Collection-time: gate `enabled` via privacy gate |
| **`AutoplayHistory`** (**GAP**) | [autoplay_history.dart](../../lib/services/autoplay_history.dart#L138-L141), [music_player_service.dart](../../lib/services/music_player_service.dart#L4065-L4066), [music_player_autoplay.dart](../../lib/services/music_player_autoplay.dart#L6-L16) | Local `ApplicationSupport/preference_blobs/autoplay_rotation_v1.json` (+ `learning.ndjson`) | Chronological JSON map `{sha256("source:..."): sha256("song:artist\|title")}`, cap 4096 | **Always on (no setting)** | Written unconditionally on every song play | **Must add collection-time gate in task 002**; also omitted from `resetAutoplayLearning()` (follow-up fix) |
| **`SongAnalysis`** | [song_analysis.dart](../../lib/services/song_analysis.dart#L54-L158), [autoplay_sound_signal.dart](../../lib/services/autoplay_sound_signal.dart) | Local `appDatabaseDirectory()/song_analysis.db` (not backed up) | `path`, `size`, `modified`, DSP BLOB, **`analyzed_at` ms** (analyzes playing song 20 s after start even on battery) | `songAnalysis = false` ([settings.dart](../../lib/models/settings.dart#L888)) | Local worker | Gate play-triggered analysis during Ghost Mode (avoids `analyzed_at` timestamp trace on played files) |
| **`HomeRecommendations`** (**EXT EGRESS**) | [home_recommendations_provider.dart](../../lib/providers/home_recommendations_provider.dart#L38-L461), [collection_suggestions.dart](../../lib/services/collection_suggestions.dart#L118-L313) | External enabled `relatedTracks` / `metadataProvider` extensions; cached daily in `SharedPreferences` | Reads up to **15 top-played tracks from last 4 weeks** (`ListeningStatisticsStore`), 15 newest, 15 loved; sends 3 seeds `{id, name, artists, album_name, isrc, duration_ms, provider_id}` or primary artist name | **`homeRecommendations = true`** ([settings.dart](../../lib/models/settings.dart#L942)) | Daily cache | Private plays stay out via `ListeningStatisticsStore` suppression; pause new seed fetches while Ghost Mode ON |

### 3.6 Other Playback-Triggered External Network Calls

- **Radio Browser click telemetry** ([radio_provider.dart](../../lib/providers/radio_provider.dart#L298-L329), [radio_directory.dart](../../lib/services/radio/radio_directory.dart#L324-L406), [media_kinds_wiring.dart](../../lib/providers/media_kinds_wiring.dart#L48-L108)):
  - **Trigger**: Every directory station start (UI tap, Next/Prev via `watchStationMoves`, or car/media browser via `noteBrowserStarts`).
  - **Fields / destination**: `GET https://<mirror>.api.radio-browser.info/json/url/<station_uuid>` (`User-Agent: Mornye/5.6.1`), plus mirror discovery `all.api.radio-browser.info/json/servers`.
  - **Default**: **Always on, no opt-out.** No queue/retry.
  - **Suppression**: Collection-time gate before the HTTP GET in `RadioNotifier` / `media_kinds_wiring.dart`.
- **AI Lyrics Auto-Translate** ([lyrics_ai_client.dart](../../lib/services/lyrics_ai_client.dart#L74-L357), [lyrics_translation_provider.dart](../../lib/providers/lyrics_translation_provider.dart#L382-L655), [player_lyrics_section.dart](../../lib/widgets/player_lyrics_section.dart#L100)):
  - **Trigger**: Automatic on synced lyrics display/play on cache miss (`<AppSupport>/lyrics_translations.json`, LRU 500) when enabled and provider key/custom URL is configured.
  - **Fields / destination**: System prompt contains **song `title` and `artist`** plus lyric lines -> OpenAI, OpenRouter (`X-Title: Mornye`), AI/ML API, Gemini, Anthropic, or custom URL.
  - **Default**: `AppSettings.lyricsAutoTranslate = false` ([settings.dart](../../lib/models/settings.dart#L1021)).
  - **Suppression**: Gate automatic `_lookUp()` in `LyricsTranslationController` while Ghost Mode ON or track tainted (user-initiated explicit translate can prompt).
- **Podcast external chapters** ([podcast_chapters.dart](../../lib/services/podcasts/podcast_chapters.dart#L71-L123)):
  - **Trigger**: Playing a podcast episode whose RSS feed declares `episode.chaptersUrl`.
  - **Fields / destination**: HTTP `GET` to publisher's external Podcasting 2.0 JSON URL (leaks IP + episode request timing).
  - **Default**: On whenever feed includes a chapters URL. No retry queue.
  - **Suppression**: Suppress automatic fetch while Ghost Mode ON (or warn that external stream/feed hosts still see requests per brief §3 rule 5).
- **Subsonic / NAS playback & `CoverStore`** ([network_storage_service.dart](../../lib/services/network_storage_service.dart#L804-L850), [network_storage_subsonic.dart](../../lib/services/network_storage_subsonic.dart#L54-L123), [cover_store.dart](../../lib/services/cover_store.dart#L100-L195)):
  - No client `/rest/scrobble` call exists anywhere in the repo. Playback still fetches `/rest/stream.view`, `getCoverArt.view`, and `getLyricsBySongId.view` (plus next-3 `network://` covers) from the user's configured server, which may count/scrobble plays server-side — cannot be suppressed without blocking playback; disclose per brief §3 rule 5.
- **Collection/UI-triggered lookups (not playback-triggered, noted for completeness)**:
  - `WeeklyReleases` ([weekly_releases_provider.dart](../../lib/providers/weekly_releases_provider.dart#L16-L135), [weekly_releases.dart](../../lib/services/weekly_releases.dart#L152-L194)): sends **favorite artists** (not listening history) daily to metadata extensions on Home.
  - `ArtistPictureProvider` ([artist_picture_provider.dart](../../lib/providers/artist_picture_provider.dart#L80-L221)): default **off** (`libraryArtistPictures = false`, [settings.dart](../../lib/models/settings.dart#L925)); sends Library artist names to up to 2 extensions + HEAD checks while scrolling.
  - Online lyrics search ([player_metadata_controller.dart](../../lib/controllers/player_metadata_controller.dart#L201-L263)): strictly user-triggered ("Search online"); races up to 3 of 9 built-in providers (`lrclib`, `lyricsplus`, `apple_music`, `mornye_lyrics`, `lrcred`, `betterlyrics`, `qqmusic`, `kugou`, `genius`) + lyrics extensions with title/artist/duration.

### 3.7 Local Playback Resume, Queues & Spoken Media Progress

Per brief §3 rule 3, explicitly separate **retained local resume data** from **suppressible play traces**:

| Store | Locations | Exact fields & trigger | Classification & Ghost Mode recommendation |
|---|---|---|---|
| `app_state.db` -> `playback_session` | [app_state_database.dart](../../lib/services/app_state_database.dart), [playback_session_writer.dart](../../lib/services/playback_session_writer.dart), [playback_session_restore.dart](../../lib/services/playback_session_restore.dart#L301-L317) | Full `media_json` queue (incl. `source`, `title`, `artist`, `album`, `artUri`), `current_index`, `position_ms`, `updated_at`; written on track load, every 10 s, pause, queue edits, background | **Retained local resume** normally, but leaks exact private tracks/timestamp to disk. Recommend **skipping disk writes while Ghost Mode ON** (document in task 002 `docs/social/ghost-mode.md` that Ghost Mode queues do not survive restart, while the Ghost Mode flag itself does). |
| `app_state.db` -> `playback_resume` | [playback_resume_store.dart](../../lib/services/playback_resume_store.dart#L41-L56) | Dismissed queue + `preview_json` archived on `stop(keepResume: true)`; shown on Home "Continue listening" (`homeContinueListening = true` gates UI only, **not write**) | **Suppressible play trace** — must pass `keepResume: false` / skip archiving in Ghost Mode. |
| `app_state.db` -> `playback_previous_queue` | [music_player_previous_queue.dart](../../lib/services/music_player_previous_queue.dart#L32-L85) | Replaced queue (>=2 non-autoplay songs) + position + timestamp | **Suppressible play trace** — do not overwrite or record Ghost Mode queues. |
| `media_progress.db` (`progress`, `collection_prefs`) | [media_progress.dart](../../lib/services/media_progress.dart#L206-L273), [audiobook_progress.dart](../../lib/services/audiobooks/audiobook_progress.dart#L61-L119) | Spoken-only (`episode`, `book`): `media_id`, `collection_id`, `position_ms`, `duration_ms`, `finished`, `updated_at`, speed; **exported in backups** | **Retained local bookmark vs play trace** — decide & document in task 002 whether Ghost Mode covers spoken media (suppress `updated_at`/writes) or documents spoken bookmarks as retained local data. |
| Radio recents & browser episode seen-state | [media_kinds_wiring.dart](../../lib/providers/media_kinds_wiring.dart#L84-L114), [radio_provider.dart](../../lib/providers/radio_provider.dart#L332-L339) | Recently played radio stations (`radio.recents`, **exported in backups**!) and podcast `markEpisodeSeen` | **Suppressible play trace** — gate under Ghost Mode. |

### 3.8 Backup & Restore

- **Locations**: [backup_service.dart](../../lib/services/backup_service.dart#L217-L411), [auto_backup.dart](../../lib/services/auto_backup.dart#L13-L340), [learning_backup.dart](../../lib/services/learning_backup.dart#L12-L114), [app_backup_provider.dart](../../lib/providers/app_backup_provider.dart#L93-L366), [archive.rs](../../rust_backend/crates/mobile/src/native_backup/archive.rs#L58-L107).
- **Format & encryption**: **Unencrypted plaintext ZIP** (`.sflb`, format v3). Even opt-in extension `secrets = true` is stored in plaintext inside `metadata.json` ([extension_provider.dart](../../lib/providers/extension_provider.dart#L657-L667)).
- **Listening / play data included**:
  - `learning.ndjson` (`learning = true`): `listening`, `listening_sync` (with `applying = 1` on restore so Link doesn't re-send), `AutoplayPersonalization` model, `AutoplayHistory` rotation, `AutoplayTaste.plays`, `AutoplayRanker.outcomes`, `SuggestionOutcomes`.
  - `metadata.json`: `radio.recents`, `podcasts.progress`, `audiobooks.progress`, `choices` (incl. plaintext `song_lyrics_offsets_v1` `"title|artist"`, hashed `song_bpm_v1`/`song_tempo_v1`/`song_gain_v1`), `collections`, `settings`, `profile`.
  - `history.ndjson`: **download history only** (`history.db`), not play history.
- **Excluded from backups**: `playback_session`/`playback_resume`/`playback_previous_queue`, `recent_access`, `scrobble_store` & credentials, Mornye Link keys/peers/cursors, `local_library.db`.
- **Triggers, destination, default, retention**:
  - Manual: writes plaintext copy to `<AppDocuments>/backups/mornye_backup_*.sflb` (not deleted after export!) then shares/saves via `exportGeneratedFile` ([file_export.dart](../../lib/services/file_export.dart#L8-L18)).
  - Auto backup: **off by default** (`autoBackupEnabled = false`, [settings.dart](../../lib/models/settings.dart#L862)); checks on startup and foreground resume ([main_shell.dart](../../lib/screens/main_shell.dart#L574), [main_shell.dart](../../lib/screens/main_shell.dart#L606)), keeps 3 files (`daily`/`weekly`), 1 h failure retry, writes to user-chosen SAF/iOS-bookmark/desktop folder (which may be cloud-synced).
- **Suppression**: Primary protection is collection-time suppression across every source above; secondary safeguard is deferring `AutoBackupRunner.check()` while Ghost Mode is active.

### 3.9 Manual Sharing Paths

All manual shares are user-initiated (off by default). Per brief §3 rule 5, keep them usable during Ghost Mode, **but require explicit confirmation before manually disclosing a track or card while Ghost Mode is on or the current track is tainted**.

- **Profile PNG share** ([profile_share_screen.dart](../../lib/screens/settings/profile_share_screen.dart#L273-L998), [profile_settings_page.dart](../../lib/screens/settings/profile_settings_page.dart#L65-L143), [user_profile_store.dart](../../lib/services/user_profile_store.dart#L187-L210), [widget_capture.dart](../../lib/utils/widget_capture.dart#L21-L145)):
  - Fields: toggleable `identity` (name/avatar), `traits`, `highlights`, `taste`, `artists`, `tracks`, `sound` (off by default) + backdrop cover + brand pill.
  - EXIF stripping: avatar re-encoded to PNG on import; Android uses raw RGBA `IHDR`/`IDAT`/`IEND`-only encoder; other OSes rasterize fresh GPU pixels.
  - **Gaps**: (1) "Listening since `<Month Year>`" (`overview.since`) renders **even when `identity` is unchecked** ([profile_share_screen.dart](../../lib/screens/settings/profile_share_screen.dart#L725-L736)); (2) `${tempDir}/mornye_profile.png` is never deleted after share/save ([widget_capture.dart](../../lib/utils/widget_capture.dart#L40-L42)).
- **Song, Album & Playlist Text Share + Cross-Extension Link Share** ([song_share_sheet.dart](../../lib/widgets/song_share_sheet.dart#L22-L281), [cross_extension_share_sheet.dart](../../lib/widgets/cross_extension_share_sheet.dart#L64-L380), [cross_extension_share_service.dart](../../lib/services/cross_extension_share_service.dart#L29-L48)):
  - "Share name": `"$title - $artist"` via `SharePlus` (no URLs, paths, or network).
  - Playlist share: numbered `"N. Title - Artist"`, capped at `playlistShareSongLimit = 200` (+ overflow count line), no URLs/paths/duration.
  - **"Share link" (external egress)**: queries **all** enabled `metadata_provider` extensions with track/album `name`, primary artist, and `type` to find URLs; shares only `result.url`. Warn in Ghost Mode before issuing outbound queries.
- **Lyrics PNG share** ([lyrics_share_screen.dart](../../lib/screens/lyrics_share_screen.dart#L43-L544)):
  - Fields: `title`, `artist`, cover art, up to 5 lyric lines, brand pill (no album/path/source). EXIF-free PNG; leaves `${tempDir}/mornye_lyrics.png`.
  - Note: [lyrics_translation_sharing.dart](../../lib/services/lyrics_translation_sharing.dart#L15-L231) is **not** a manual share sheet — it is the Mornye Link LAN sync bus (section 3.4).
- **Other `SharePlus` paths** (user-initiated): Rewind PNG (`mornye_rewind.png`, [rewind_share.dart](../../lib/screens/listening_rewind/rewind_share.dart#L404-L411)), raw audio file ([track_metadata_actions.dart](../../lib/screens/track_metadata_actions.dart#L316-L322)), cover art ([cover_viewer.dart](../../lib/widgets/cover_viewer.dart#L691-L697)), podcast/radio/concert, Hi-Res reports, EQ presets, logs.

### 3.10 Local OS Surfaces, Widgets, Lock Screen, Notifications, Local API & Cast/DLNA

| Surface | Locations | Default | Exact fields / exposure | Gap / suppression note |
|---|---|---|---|---|
| **Home screen widget** | [player_widget_service.dart](../../lib/services/player_widget_service.dart#L318-L360), [PlayerWidgetProvider.kt](../../android/app/src/main/kotlin/com/zarz/mornye/PlayerWidgetProvider.kt#L901-L953), [PlayerWidgetBridge.swift](../../ios/Runner/PlayerWidgetBridge.swift#L52-L171) | **On** (mobile) | `title`, `artist`, `album`, `artworkKey`, `quality`, `loved`, `shuffle`, `repeat`, **up to 4 `next` tracks + cover URIs**, 512px PNG | **Persists JSON to SharedPreferences / App Group `player.json` even when 0 widgets are installed.** Redact or freeze during Ghost Mode (follow-up). |
| **Lock screen player** | [lock_player_service.dart](../../lib/services/lock_player_service.dart#L54-L89), [lock_player_state.dart](../../lib/models/lock_player_state.dart#L78-L197), [LockPlayer.kt](../../android/app/src/main/kotlin/com/zarz/mornye/LockPlayer.kt#L47-L204) | **Off** | In-memory native state: current/prev/next (`title`, `artist`, cover path, length), synced word lyrics, moving cover path | Follow-up: suppress/redact while Ghost Mode ON. |
| **Lock screen lyrics** | [lock_screen_lyrics.dart](../../lib/services/lock_screen_lyrics.dart#L323-L978) | **All off** ([settings.dart](../../lib/models/settings.dart#L969-L973)) | Substitutes synced lyric line into OS media session `title`/`artist` (local tags/sidecars only, **no online search**; suppressed on CarPlay) | No network egress. |
| **Playback & app notifications (`OutsideBridge`)** | [playback_notification.dart](../../lib/services/playback_notification.dart#L54-L100), [notification_service.dart](../../lib/services/notification_service.dart#L141-L1208), [outside_bridge.dart](../../lib/services/outside/outside_bridge.dart#L9-L66) | Playback: **On**. App notices: **On** | Playback: `title`, `artist`, `album`, 256px art. Downloads: track/artist, 12-song iOS Live Activity. **Library scan exposes `currentFile` filename** ([notification_service.dart](../../lib/services/notification_service.dart#L953-L955)). | Follow-up: generic wording during Ghost Mode & redact `currentFile`. (`OutsideBridge` is OS notification/widget dispatch, not external IPC.) |
| **OS media sessions** (MPRIS / SMTC / Android / Darwin) | [media_session_mpris.dart](../../lib/services/media_session_mpris.dart#L125-L182), [media_session_smtc.dart](../../lib/services/media_session_smtc.dart#L252-L368), [AudioService.java](../../third_party/audio_service/android/src/main/java/com/ryanheise/audioservice/AudioService.java#L142-L191), [AudioServicePlugin.m](../../third_party/audio_service/darwin/audio_service/Sources/audio_service/AudioServicePlugin.m#L604-L680), [playable_media.dart](../../lib/services/playable_media.dart#L195-L248) | **On** during playback | Title/artist/album/genre/duration/artwork (Windows SMTC runs ephemeral `127.0.0.1:0` random-token cover server, revoked on track change) | **PRIVACY LEAK (Android)**: `AudioService.java:168-184` copies **all** `MediaItem.extras` (`source`, `originSource`, `resolvedSource`, `artCacheFile` filesystem paths!) into `MediaMetadataCompat`, visible to any `MediaController` / `NotificationListenerService` / Bluetooth / Android Auto consumer. Fix in separate upstreamable PR. |
| **Local Player API** | [local_player_api.dart](../../lib/services/local_player_api.dart#L30-L188), [local_player.rs](../../rust_backend/crates/desktop/src/local_player.rs#L23-L231) | **Off** (desktop) | Hardcoded `127.0.0.1:47821`, constant-time SHA-256 Bearer token, rejects `Origin`/queries/bodies. `GET /v1/player` (`title`, `artist`, `album`, `playing`, `positionMs`, SHA-256 `artwork`), `GET /v1/artwork` (144px cached PNG), `POST /v1/{transport}`. Omits `id`/`source`/URLs. | Follow-up: return idle snapshot or pause endpoints when Ghost Mode ON. |
| **Outbound Cast** | [cast_playback_deck.dart](../../lib/services/cast_playback_deck.dart#L159-L188), [media.rs](../../rust_backend/crates/cast/src/media.rs#L178-L343), [sender.rs](../../rust_backend/crates/cast/src/sender.rs#L95-L115), [fcast.rs](../../rust_backend/crates/cast/src/fcast.rs#L200-L603), [bluos.rs](../../rust_backend/crates/cast/src/bluos.rs#L413) | **Off** (user-selected receiver) | Sends `title`, `artist`, `album`, tokenized LAN audio/cover URL (`/media/<48-hex>.<ext>`), BluOS audio URL only | Hardening note: Cast media server sets `Access-Control-Allow-Origin: *` and checks token only (no peer-IP restriction). |
| **Inbound DLNA MediaServer** | [server.dart](../../lib/services/dlna/server.dart#L79-L136), [catalog.dart](../../lib/services/dlna/catalog.dart#L23-L74), [dlna_provider.dart](../../lib/providers/dlna_provider.dart#L83-L114) | **Off** | Wi-Fi CIDR-pinned, XXE-hardened, random UUID path; serves **downloaded `history.db` catalog only** (SHA-256 IDs, no paths, no play counts/artwork) | No play history exposed. |

### 3.11 Extensions (`rquickjs`, `rust_backend/crates/extensions`)

- **Execution model**: Dedicated QuickJS worker thread (`extension-js`, 64 MiB heap, 512 KiB stack, 8 MiB input cap, 30 s default timeout; interrupted VMs are retired) ([runtime.rs](../../rust_backend/crates/extensions/src/runtime.rs#L22-L165), [vm.rs](../../rust_backend/crates/extensions/src/runtime/vm.rs#L13-L313)). **Strictly request-response invoked by Dart/Rust** — extensions cannot subscribe to playback streams or poll current track/stats/queue.
- **Host capabilities exposed to JS** ([host.rs](../../rust_backend/crates/extensions/src/host.rs#L16-L247), [prelude.js](../../rust_backend/crates/extensions/src/prelude.js#L97-L745)):
  - Always: `utils.*` (base64, hash, HMAC, AES-256-GCM/CBC/CTR, CSPRNG `generateKey`, JSON, sleep), `URL`/`URLSearchParams`, `log.*`, `matching.*`, `gobackend.*` (**legacy host enabled unconditionally even without `permissions.file`**, [environment.rs](../../rust_backend/crates/extensions/src/environment.rs#L373-L388)).
  - Permission-gated: `http`/`fetch` (`manifest.permissions.network`, supports `*` wildcard + user `grantsNetwork`; HTTPS-only unless `allowHttp`, DNS-level SSRF/private-IP blocking, <=9 validated redirects with cross-host auth/cookie stripping, isolated in-memory cookie jar, 16 MiB body cap — [policy.rs](../../rust_backend/crates/network/src/policy.rs#L30-L157), [client.rs](../../rust_backend/crates/network/src/client.rs#L589-L821)), `storage`/`credentials` (`<data_dir>/<ext_id>/`, AES-256-GCM w/ per-extension HMAC-derived key from master key in `flutter_secure_storage` or Linux opt-in `.master_key_unsecured`, [storage.rs](../../rust_backend/crates/extensions/src/storage.rs#L64-L373)), `auth` (OAuth/PKCE), `session.signedFetch` (no redirects/cookies), `file`/`file.download` (`cap_std`, 16 MiB read cap, symlink-safe — [files.rs](../../rust_backend/crates/extensions/src/files.rs#L17-L545)), `ffmpeg.{getInfo,convert}` (codec allowlist; `execute` stubbed disabled).
- **Secret & DB isolation boundaries**:
  - Extensions **cannot** read `flutter_secure_storage`, `.master_key_unsecured`, or desktop `appDatabaseDirectory()` (`listening_statistics.db`), because desktop rejects any `allowed_directories` overlapping `extensions_dir`/`data_dir` ([backend.rs](../../rust_backend/crates/desktop/src/backend.rs#L79-L81), [backend.rs](../../rust_backend/crates/desktop/src/backend.rs#L198-L202)).
  - **Hardening gaps to fix before Stage 2**:
    1. `FileRegistry.allowed` includes the shared backend temp `files/` workspace (where Android writes `library_snapshot_*.tsv`) and the user's entire `downloadDirectory` ([backend.rs](../../rust_backend/crates/desktop/src/backend.rs#L248-L255), [SelectedCoreBackend.kt](../../android/app/src/rust/kotlin/com/zarz/mornye/SelectedCoreBackend.kt#L135-L158), [CoreBackend.swift](../../ios/Runner/CoreBackend.swift#L540)).
    2. `FileRegistry.temporary` directory grants are **global** across extensions, not scoped per extension ID ([files.rs](../../rust_backend/crates/extensions/src/files.rs#L58-L60), [files.rs](../../rust_backend/crates/extensions/src/files.rs#L263-L264)).
    3. `legacy_backend` (`gobackend.getAudioQuality`, `getLyricsLRC`, `checkISRCExists`, `addToISRCIndex`) is enabled even when `manifest.permissions.file == false` ([environment.rs](../../rust_backend/crates/extensions/src/environment.rs#L373-L388)).
    4. Mobile overlap checks exclude `extensions_dir`/`data_dir` but do **not** explicitly exclude mobile `appDatabaseDirectory()` (`Documents/`) ([SelectedCoreBackend.kt](../../android/app/src/rust/kotlin/com/zarz/mornye/SelectedCoreBackend.kt#L100-L108), [CoreBackend.swift](../../ios/Runner/CoreBackend.swift#L542)).
  - **Stage 2 rule**: store social keys exclusively in `flutter_secure_storage` (reusing [secure_storage_options.dart](../../lib/services/secure_storage_options.dart)) and social DBs outside `downloadDirectory` / shared `files/` temp dir.
- **What playback/listening data an extension can observe today**:
  - Automatic on play: `DiscordArtworkResolver` (`searchTracks("${item.title} ${item.artist}")`, section 3.3).
  - Automatic daily: `HomeRecommendations` (top-15 played tracks in 4 weeks, section 3.5).
  - Automatic on Home/UI: `WeeklyReleases` (favorite artists), `ArtistPictureProvider` (Library artist names when enabled).
  - User-triggered: lyrics online search, previews, Cross-Extension "Share link", downloads/post-processing, metadata autofill/re-enrich, URL/CSV imports.
- **Log redaction** ([redact.rs](../../rust_backend/crates/extensions/src/redact.rs#L5-L22), [logging.rs](../../rust_backend/crates/extensions/src/logging.rs#L9-L192)): 500-entry ring buffer, 6 secret regexes, echoes to `stderr` even in release builds; `ERROR`/`FATAL` bypass `enabled == false`. Does **not** redact track names, artists, file paths, ListenBrainz `Token <token>`, or Last.fm `sk=`/`api_sig=`.

### 3.12 Crash Reports, Diagnostics & Logs

- **Telemetry verification**: Zero analytics, telemetry, or crash-reporting SDKs exist in [pubspec.yaml](../../pubspec.yaml#L1-L244), `rust_backend/Cargo.toml`, Android Gradle, or iOS/macOS Podfiles. Zero automatic crash or log uploads (explicit user Copy/Share only).
- **Pipeline**:
  - Dart `AppCrashService` ([app_crash_service.dart](../../lib/services/app_crash_service.dart#L6-L26)): captures redacted error/stack + last 40 `LogBuffer` entries.
  - Android `AppCrashReporter.kt` ([AppCrashReporter.kt](../../android/app/src/main/kotlin/com/zarz/mornye/AppCrashReporter.kt#L19-L296)): stores `app_crash_pending.json`, `app_crash_runtime_error.json`, `app_crash_main_stall.json` in `filesDir`.
  - Desktop `DesktopDiagnostics` ([desktop_diagnostics.dart](../../lib/services/desktop_diagnostics.dart#L20-L537)) + Rust `crash_log.rs` ([crash_log.rs](../../rust_backend/crates/desktop/src/crash_log.rs#L1-L60)): `<app_support>/logs/` holds rotating `mornye.log` (3×1 MiB), `rust-panic.log` (512 KiB), `last-runtime-error.json`, `crash-report.json` (80 recent log lines), plus macOS `.ips`/`.crash` lookup.
  - iOS: no crash reporting implemented ([platform_bridge.dart](../../lib/services/platform_bridge.dart#L2892-L2944)).
- **Concrete leaks into logs & crash bundles**:
  - **`ERROR`/`FATAL` bypass `enableLogging = false`** ([logger.dart](../../lib/utils/logger.dart#L200), [logger.dart](../../lib/utils/logger.dart#L536), [logging.rs](../../rust_backend/crates/extensions/src/logging.rs#L66)): logs track titles ([music_player_service.dart](../../lib/services/music_player_service.dart#L1100)) and full file paths ([download_queue_provider_single_item.dart](../../lib/providers/download_queue_provider_single_item.dart#L1369), [download_queue_provider_single_item.dart](../../lib/providers/download_queue_provider_single_item.dart#L1408), [extension_provider.dart](../../lib/providers/extension_provider.dart#L492)).
  - **When `enableLogging == true`** (default `false`, [settings.dart](../../lib/models/settings.dart#L928)): logs played track titles, artists, paths, and Discord artwork queries ([playback_provider.dart](../../lib/providers/playback_provider.dart#L84), [playback_provider.dart](../../lib/providers/playback_provider.dart#L107), [playback_provider.dart](../../lib/providers/playback_provider.dart#L339), [music_player_service.dart](../../lib/services/music_player_service.dart#L1139), [music_player_service.dart](../../lib/services/music_player_service.dart#L4053), [music_player_service.dart](../../lib/services/music_player_service.dart#L4342), [platform_bridge.dart](../../lib/services/platform_bridge.dart#L2508), [platform_bridge.dart](../../lib/services/platform_bridge.dart#L2522)). Android Kotlin also writes library scan paths/filenames directly to logcat (`MainActivity.kt:637`).
  - **On-disk unredacted traces & export gaps**: `app_crash_pending.json`, `crash-report.json`, and `rust-panic.log` store raw traces on disk (redacted only at display time in `AppCrashReport.fromMap`). `AppLogger.e` prints raw `stackTrace` in `kDebugMode` ([logger.dart](../../lib/utils/logger.dart#L572-L574)). `exportWithDeviceInfo` includes iOS `Device Name: ${ios.name}` ([logger.dart](../../lib/utils/logger.dart#L356)). Dart redaction omits Rust Pattern 1 secrets (`device_receipt`, `device_proof`, `device_key`, `install_id`, `private_key`, `grant`, `otp`, `email`, `ticket_id`); neither Dart nor Rust redacts ListenBrainz `Token <token>`, Last.fm `sk=`, track titles, or OS usernames in paths.
- **Verified clean services** (no direct track/credential logging): [listening_statistics.dart](../../lib/services/listening_statistics.dart), `lib/services/scrobbling/` (only queue-migration warning at [scrobble_store.dart](../../lib/services/scrobbling/scrobble_store.dart#L167)), `lib/services/lastfm/`, `lib/services/listenbrainz/`, [discord_presence_service.dart](../../lib/services/discord_presence_service.dart), [discord_artwork_resolver.dart](../../lib/services/discord_artwork_resolver.dart) (leaks only indirectly via `platform_bridge.dart:2522`).

### 3.13 Explicitly Checked — Does NOT Carry Play Data

| Component | Evidence | Result |
|---|---|---|
| Remote config (`app_remote_config_service.dart`) | [app_remote_config_service.dart](../../lib/services/app_remote_config_service.dart#L502-L520) | Checked: sends only `platform`, `version`, `build`, `locale` to `api.zarz.moe`; no play or user/device ID. |
| Update checker (`update_checker.dart`) | [update_checker.dart](../../lib/services/update_checker.dart#L257-L330) | Checked: `GET api.github.com/repos/mornyeapp/.../releases` with `If-None-Match`; no play or user/device ID. |
| `history_database.dart` (`history.db`) | [history_schema.dart](../../lib/services/history_schema.dart#L14-L66) | Checked: **download** catalog only (`downloaded_at`, paths, audio specs); zero play counts or play timestamps. |
| `home_unfinished_provider.dart` | [home_unfinished_provider.dart](../../lib/providers/home_unfinished_provider.dart#L235-L253) | Checked: derived wishlist, incomplete albums, recognition history, and failed download counts; no playback data. |
| `recent_access_provider.dart` | [recent_access_provider.dart](../../lib/providers/recent_access_provider.dart#L1-L60) | Checked: browsing/navigation history only (opened screens/search taps); never triggered by `MusicPlayerHandler`. |
| `system_search_index.dart` (iOS CoreSpotlight) | [system_search_wiring.dart](../../lib/providers/system_search_wiring.dart#L33-L163) | Checked: indexes library catalog only (downloaded/local songs, albums, artists, playlists); no play history/counts. |
| `activity_attachment.dart` | [activity_attachment.dart](../../lib/services/activity_attachment.dart) | Checked: 38-line Android headless Activity lifecycle helper; no data exposure. |
| `concert_calendar_service.dart` | [concert_calendar_service.dart](../../lib/services/concert_calendar_service.dart#L1-L27) | Checked: local OS calendar intent only; no network egress. |
| `music_recognition.dart` (Shazam) | [recognition.rs](../../rust_backend/crates/providers/src/recognition.rs#L146-L170) | Checked: strictly user-triggered microphone fingerprint; fresh random UUIDs per attempt; never automatic on play. |
| `motion_artwork_download.dart` / `cover_download_service.dart` | [player_motion_artwork_provider.dart](../../lib/providers/player_motion_artwork_provider.dart#L18-L28) | Checked: user-triggered downloads/re-enrich only; never fetches on play. |
| `windows_taskbar_controls.dart` | [windows_taskbar_controls.dart](../../lib/services/windows_taskbar_controls.dart#L69-L81) | Checked: sends button enabled/label/playing booleans only; zero track metadata. |
| `media3_playback_deck.dart` | [media3_playback_deck.dart](../../lib/services/media3_playback_deck.dart) | Checked: ExoPlayer deck only; creates no OS MediaSession. |
| `link_profile_sync.dart` / `link_app_settings_sync.dart` | [link_sound_sync_protocol.dart](../../lib/services/link/sync/link_sound_sync_protocol.dart#L88-L184) | Checked: profile sync sends `name`/`photo`/`shape` only; app settings sync sends 16 scalar prefs only. |
| Third-party analytics / crash SDKs | [pubspec.yaml](../../pubspec.yaml#L1-L244) | Checked: zero analytics, telemetry, or crash-reporting SDKs in Dart, Rust, Android, or iOS. |

---

## 4. Privacy Gate Design (`PlaybackPrivacyGate`)

### 4.1 Naming & Placement (Codebase Conventions)

Mornye uses `*Policy` for pure gating rules (`download_connectivity_policy.dart`, `download_queue_policy.dart`, `audio_quality_badge_policy.dart`) and `*Service`/`*Runtime` for stateful coordinators (`music_player_runtime.dart`). Consistent with [CONTRIBUTING.md](../../CONTRIBUTING.md) import boundaries:

- **New file (task 002)**: `lib/services/playback_privacy_policy.dart` — defines `PlaybackPrivacyMode`, `SettingsLoadStatus`, `PlaybackPrivacyPolicy`, and `PlaybackPrivacyGate` (imports only `models/` and `utils/`; zero `screens/`/`widgets/` imports).
- **Owner**: `MusicPlayerRuntime` — instantiated in `PlaybackPrivacyMode.unknown` (fail closed), configured inside `MusicPlayerRuntime.configure()` **before** `restoreSession()`, `AudioService.init()`, or listener binding. This closes the headless startup gap (section 2).
- **Provider (task 002)**: `lib/providers/playback_privacy_provider.dart` — thin Riverpod bridge exposing `PlaybackPrivacyGate` state to Link, backup, Radio, lyrics auto-translate, and manual share UI (task 003).

### 4.2 Fail-Closed Contract & API Sketch

`loadStartupPreferences()` and `loadBootstrapSettings()` must return an explicit `SettingsLoadStatus` (`loaded` vs `failedOrCorrupt`). On missing-file fresh install, status is `loaded` with defaults (`ghostModeEnabled = false`); on JSON corruption, I/O error, or backup-rename recovery, status is `failedOrCorrupt`, keeping `mode == PlaybackPrivacyMode.unknown` (**all sharing, statistics, scrobbling, presence, and Link playback egress stay off**).

```dart
enum PlaybackPrivacyMode {
  /// Preferences not yet loaded, unreadable, or corrupt. Fail closed.
  unknown,
  /// Normal operation; each integration still obeys its own user toggle.
  normal,
  /// Ghost Mode active; suppress collection, presence, queues, and sync.
  ghost,
}

enum SettingsLoadStatus { pending, loaded, failedOrCorrupt }

final class PlaybackPrivacyPolicy {
  const PlaybackPrivacyPolicy({
    required this.mode,
    required this.listeningStatisticsEnabled,
    required this.autoplayPersonalizationEnabled,
    required this.discordPresenceEnabled,
    required this.lyricsAutoTranslateEnabled,
    required this.taintedPlaybackInstance,
  });

  final PlaybackPrivacyMode mode;
  final bool listeningStatisticsEnabled;
  final bool autoplayPersonalizationEnabled;
  final bool discordPresenceEnabled;
  final bool lyricsAutoTranslateEnabled;
  final int? taintedPlaybackInstance;

  bool get isFailClosed => mode != PlaybackPrivacyMode.normal;

  bool allowsInstance(int? playbackInstance) =>
      mode == PlaybackPrivacyMode.normal &&
      (playbackInstance == null || playbackInstance != taintedPlaybackInstance);

  bool canRecordStatistics(int? instance) =>
      listeningStatisticsEnabled && allowsInstance(instance);
  bool canScrobble(int? instance) => allowsInstance(instance);
  bool canPublishDiscord(int? instance) =>
      discordPresenceEnabled && allowsInstance(instance);
  bool canBroadcastLinkPlayback(int? instance) => allowsInstance(instance);
  bool canLearnAutoplay(int? instance) =>
      autoplayPersonalizationEnabled && allowsInstance(instance);
  bool canRecordAutoplayHistory(int? instance) => allowsInstance(instance);
  bool canAutoTranslateLyrics(int? instance) =>
      lyricsAutoTranslateEnabled && allowsInstance(instance);
  bool canReportRadioClick() => mode == PlaybackPrivacyMode.normal;
  bool canFetchPodcastChapters() => mode == PlaybackPrivacyMode.normal;
  bool canPersistResume() => mode == PlaybackPrivacyMode.normal;

  /// Queue draining, history sync, and auto-backup check mode only;
  /// individual pre-Ghost scrobbles additionally require `!entry.held`.
  bool get canDrainScrobbleQueue => mode == PlaybackPrivacyMode.normal;
  bool get canSyncLinkHistory => mode == PlaybackPrivacyMode.normal;
  bool get canRunAutoBackup => mode == PlaybackPrivacyMode.normal;
  bool get requiresManualShareConfirmation =>
      mode != PlaybackPrivacyMode.normal || taintedPlaybackInstance != null;
}

class PlaybackPrivacyGate {
  // Starts in PlaybackPrivacyMode.unknown (fail closed).
  void configure(AppSettings settings, {required SettingsLoadStatus status});
  void onTrackChanged(int? playbackInstance); // clears taint if instance differs
  // Held-queue contract implemented by Scrobbler / ScrobbleStore:
  //   markQueuedEntriesHeld()  -> sets `held = true` atomically on Ghost entry
  //   releaseHeldQueue()       -> explicit user action after review
  //   discardHeldQueue()       -> explicit user action; deletes held entries
}
```

### 4.3 State Transition Table

`T` = playing song, `k` = `MediaItem.extras['playbackInstance']`.

| # | Scenario | `mode` | `taintedInstance` | Stats (`ListeningRecorder`) | Scrobblers & queue | Discord & artwork resolver | Mornye Link | Autoplay / Radio / Lyrics AI / Resume |
|---|---|---|---|---|---|---|---|---|
| 1 | Cold start before prefs load | `unknown` | `null` | Off (no accrual) | Off; queue paused | Off; no lookup | Idle; no push/sync | All off |
| 2 | Cold start, prefs corrupt / unreadable | `unknown` | `null` | Off (fail closed) | Off; queue paused | Off; no lookup | Idle; no push/sync | All off |
| 3 | Normal start, `ghostModeEnabled = false` | `normal` | `null` | Obeys `listeningStatisticsEnabled` | Obeys per-service toggle | Obeys `discordRichPresenceEnabled` | Normal paired behavior | Normal configured behavior |
| 4 | Restart while Ghost Mode ON (UI or headless, A08) | `ghost` | `null` (then first play `k`) | Off before restore/listeners | Off; pre-Ghost `held` stays held | Off; no lookup | Idle; no push/sync | All off; `playback_session` not written |
| 5 | **Enable Ghost Mode mid-song** (`T`, instance `k`) | `normal -> ghost` | **`k`** | Stop **without** `checkpoint()`; drop uncommitted `_pending` for `T`; reset `_sessionMilliseconds`/`_counted` | Reset `_listening` **without** `tick()`; atomically mark existing queue entries `held: true`; stop retry timer | Cancel `_pending`, bump `_artworkRequest`, immediate `clear` (keep iOS token) | Push one idle `player.state`; suppress all 7 host endpoints + `lyrics.translation`; stop Play Together | Drop active `AutoplayPersonalization` session without `finish()`; stop `AutoplayHistory`, Radio clicks, auto-translate, `playback_resume` |
| 6 | Track changes while Ghost Mode ON (`T -> T2`, `k+1`) | `ghost` | `k+1` | Zero deltas | Zero `nowPlaying`, zero queued items | Zero IPC/lookup | Stays idle | Zero writes / fetches |
| 7 | Offline playback + restart + reconnect while ON (A08) | `ghost` | `k'` | Zero deltas | Zero new items; `held: true` stays held on reconnect | Off | Stays idle; `_syncHistory` paused | Zero writes; `AutoBackupRunner` deferred |
| 8 | **Disable Ghost Mode mid-song** (`T2`, instance `k+1`, A09) | `ghost -> normal` | **`k+1` (kept!)** | Still off for `T2` (incl. pause/seek/metadata edit) | Still off for `T2`; **`held: true` stays held** | Still off for `T2` | Stays idle for `T2`; `_syncHistory` may sync prior non-private rows only | `T2` remains private |
| 9 | Next eligible play after disable (`T2 -> T3`, or repeat-one of `T2`, `k+2`) | `normal` | **`null` (cleared)** | Resumes if enabled | Resumes for `T3` (`held: false`); pre-Ghost `held: true` still waits for user | Resumes if enabled | Resumes for `T3` | Resumes for `T3` |
| 10 | Pre-queued scrobble created *before* enabling Ghost Mode | `ghost` -> `normal` | any | N/A | Marked `held: true` on step 5; survives restart/reconnect/disable; drains only after explicit `releaseHeldQueue()` or removed by `discardHeldQueue()` | N/A | N/A | N/A |
| 11 | Offline queue replay after disable (`T3` queued offline with `held: false`) | `normal` | `null` | Normal | Drains on reconnect / 30 s timer only while `mode == normal`; halts if re-entered `ghost`/`unknown` | Normal | Normal | Normal |
| 12 | Enable while paused on `T` (`k`), then resume `T` | `ghost` | `k` | Off | Off; `T` never re-announces `nowPlaying` | Off | Idle | Off |
| 13 | Disable while stopped / idle | `ghost -> normal` | `null` | Ready for next play | Ready for next play; `held: true` still awaits user | Ready for next play | Ready for next play | Ready for next play |
| 14 | Manual share while Ghost Mode ON or `taintedInstance != null` | `ghost` or tainted | `k` | Unchanged | Unchanged | Unchanged | Unchanged | Remains usable **after explicit confirmation** (brief §3 rule 5); "Share link" warns about extension queries |

> **Previous exposure note (task 003 explainer copy)**: Enabling Ghost Mode mid-song cannot undo (a) statistics deltas already flushed during the 10 s timer before toggle, (b) an already-sent `nowPlaying` status (services have no clear API), (c) Discord's last cached activity if offline when clearing, or (d) requests already seen by an external streaming/NAS server to deliver the audio stream.

### 4.4 Scope Split: Task 002 vs Follow-Ups

- **Wire in task 002 (core)**:
  - `AppSettings.ghostModeEnabled` (default `false`, excluded from `link_app_settings_sync`), `SettingsLoadStatus`, `PlaybackPrivacyGate` wired inside `MusicPlayerRuntime.configure()` before listeners/restore (fixes headless gap).
  - `ListeningRecorder` (instance-aware, no-checkpoint suppress + session reset), all 3 `Scrobbler`s + persisted `held` flag & discard/release API, `DiscordPresenceService` (before `_loadArtwork`), Mornye Link (`LinkSyncRunner._syncHistory`, `LinkSyncHandlers.scrobble`, `LinkPhoneSession`, `LinkDesktopHost`/`LinkDesktopOps` 7 endpoints, `LinkTogetherHost`, `LinkLyricsTranslations`, `LinkSoundSync` lyric offsets).
  - `AutoplayPersonalization` (cascades to `AutoplayTaste`/`AutoplayRanker`), `SuggestionOutcomes`, `AutoplayHistory`, `SongAnalysis` play-trigger, `HomeRecommendations` pause, `RadioProvider` click telemetry, `LyricsTranslationController` auto-translate, `PodcastChapters` auto-fetch, `AutoBackupRunner` defer, `playback_resume` / `playback_previous_queue` / `playback_session` suppression (documented in task 002 `docs/social/ghost-mode.md`), and gating playback title/path debug logs in `playback_provider.dart`, `music_player_service.dart`, and `platform_bridge.dart`.
- **Follow-ups (separate tasks / upstreamable fixes)**:
  - Task 003: UI toggle, persistent indicator, explainer sheet, held-queue discard/release UI, manual-share confirmation prompt.
  - Task 004 / 005: allowlist `SharedProfileCard` & `SongRecommendation` payloads (never serialize local profile or `Track` directly).
  - Separate hardening PRs: Android `MediaMetadataCompat` `extras` stripping (`AudioService.java:168-184`), home widget 0-widget disk-write fix, Profile PNG `overview.since` gating & temp PNG cleanup, `AutoplayHistory` in `resetAutoplayLearning()`, `ListeningStatisticsStore.clear()` vs `listening_sync`, mobile `Documents/` overlap exclusion & per-extension `FileRegistry.temporary` scoping in Rust, `LocalPlayerApi` Ghost Mode snapshot, Cast media server peer-IP check, and Dart/Rust log redaction parity (incl. ListenBrainz `Token` / Last.fm `sk=` / on-disk crash redaction).

---

## 5. Existing Test Inventory & Follow-Up Gaps

### 5.1 Audited Test Suites

| Domain | Key existing tests | Coverage summary | Specific privacy / Ghost Mode gaps |
|---|---|---|---|
| Statistics & views | [listening_statistics_test.dart](../../test/listening_statistics_test.dart), [listening_rewind_test.dart](../../test/listening_rewind_test.dart), [listening_chart_test.dart](../../test/listening_chart_test.dart), [listening_spans_test.dart](../../test/listening_spans_test.dart), [played_songs_test.dart](../../test/played_songs_test.dart), [profile_overview_test.dart](../../test/profile_overview_test.dart) | Elapsed accrual, 30 s play count, midnight split, retry without double count, Rewind/chart/profile aggregates, hiding listening section when disabled | No headless startup test; no mid-song toggle session reset test; no `playbackInstance` taint test; `clear()` vs `listening_sync` untested |
| Autoplay & runtime | [autoplay_history_test.dart](../../test/autoplay_history_test.dart), [autoplay_personalization_test.dart](../../test/autoplay_personalization_test.dart), [autoplay_taste_test.dart](../../test/autoplay_taste_test.dart), [native_autoplay_taste_test.dart](../../test/native_autoplay_taste_test.dart), [autoplay_ranker_test.dart](../../test/autoplay_ranker_test.dart), [suggestion_outcomes_test.dart](../../test/suggestion_outcomes_test.dart), [music_player_runtime_test.dart](../../test/music_player_runtime_test.dart), [playback_resume_store_test.dart](../../test/playback_resume_store_test.dart), [playback_session_storage_test.dart](../../test/playback_session_storage_test.dart), [media_progress_test.dart](../../test/media_progress_test.dart) | Model/taste/ranker/outcome caps & Dart↔Rust parity, SHA-256 rotation, runtime lifecycle/gapless/AutoMix/Android Auto, resume & session atomicity, spoken-only progress | No Ghost Mode gate tests; `AutoplayHistory` always-on write & omission from `resetAutoplayLearning()` untested; `playback_resume` write-suppression untested |
| Scrobblers | [scrobble_listening_test.dart](../../test/scrobble_listening_test.dart), [scrobble_timers_test.dart](../../test/scrobble_timers_test.dart), [scrobble_settings_test.dart](../../test/scrobble_settings_test.dart), [lastfm_api_test.dart](../../test/lastfm_api_test.dart), [lastfm_service_test.dart](../../test/lastfm_service_test.dart), [lastfm_store_test.dart](../../test/lastfm_store_test.dart), [listenbrainz_api_test.dart](../../test/listenbrainz_api_test.dart), [listenbrainz_service_test.dart](../../test/listenbrainz_service_test.dart) | Thresholds, speed scaling, seek immunity, `playbackInstance`, queue persistence, batch isolation, HTTPS enforcement, token redaction | No `held` queue test; no `MediaKind` filter test in `Scrobbler`; no 14-day/2000-entry cap test; no `setEnabled(false)` mid-threshold test; no `ScrobbleFailure.unavailable` test |
| Discord & external | [discord_presence_service_test.dart](../../test/discord_presence_service_test.dart), [discord_artwork_resolver_test.dart](../../test/discord_artwork_resolver_test.dart), [desktop_discord_channel_test.dart](../../test/desktop_discord_channel_test.dart), [lyrics_ai_client_test.dart](../../test/lyrics_ai_client_test.dart), [weekly_releases_test.dart](../../test/weekly_releases_test.dart), [app_remote_config_service_test.dart](../../test/app_remote_config_service_test.dart) | 15 s coalesce, immediate `clear`, public HTTPS allowlist, 6 s timeout, AI request builders, remote config | No suppression-without-shutdown test; no `MediaKind` test on Discord; `DiscordArtworkResolver` 20 s deadline/LRU/TTL untested; auto-translate trigger & Radio click telemetry untested |
| Mornye Link | [link_history_sync_test.dart](../../test/link_history_sync_test.dart), [link_history_artwork_test.dart](../../test/link_history_artwork_test.dart), [link_sync_handlers_test.dart](../../test/link_sync_handlers_test.dart), [link_sync_runner_test.dart](../../test/link_sync_runner_test.dart), [link_phone_session_test.dart](../../test/link_phone_session_test.dart), [link_remote_playback_test.dart](../../test/link_remote_playback_test.dart), [link_playback_details_test.dart](../../test/link_playback_details_test.dart), [link_handoff_test.dart](../../test/link_handoff_test.dart), [link_permissions_test.dart](../../test/link_permissions_test.dart), [link_computer_permissions_test.dart](../../test/link_computer_permissions_test.dart) | Sync triggers/convergence, cover repair, Subsonic scrobble, 250 ms/15 s `player.state`, handoff, permissions parity, Play Together (6 test files) | Zero Ghost Mode tests; Subsonic `scrobble` bypass of `listeningStatisticsEnabled` untested; idle `together/time` & `LinkLyricsTranslations` silencing untested |
| Backups | [backup_service_v2_test.dart](../../test/backup_service_v2_test.dart), [learning_backup_test.dart](../../test/learning_backup_test.dart), [backup_listening_test.dart](../../test/backup_listening_test.dart), [auto_backup_test.dart](../../test/auto_backup_test.dart), [native_backup_contract_test.dart](../../test/native_backup_contract_test.dart) | ZIP streaming, `learning.ndjson` round-trip, Link echo suppression on restore, 3-file rotation, 1 h retry | No test for `AutoBackupRunner` deferral during Ghost Mode or cleanup of plaintext `<AppDocuments>/backups/*.sflb` |
| Shares & local surfaces | [song_share_sheet_test.dart](../../test/song_share_sheet_test.dart), [playlist_share_text_test.dart](../../test/playlist_share_text_test.dart), [lyrics_share_screen_test.dart](../../test/lyrics_share_screen_test.dart), [player_widget_service_test.dart](../../test/player_widget_service_test.dart), [lock_player_feed_test.dart](../../test/lock_player_feed_test.dart), [lock_screen_lyrics_test.dart](../../test/lock_screen_lyrics_test.dart), [media_session_desktop_test.dart](../../test/media_session_desktop_test.dart), [media_session_filter_test.dart](../../test/media_session_filter_test.dart), [local_player_api_test.dart](../../test/local_player_api_test.dart), [outside_notices_test.dart](../../test/outside_notices_test.dart), [cast_output_test.dart](../../test/cast_output_test.dart), [dlna_server_test.dart](../../test/dlna_server_test.dart), [system_search_index_test.dart](../../test/system_search_index_test.dart) | Text/image share formatting, 200-track cap, 5-line lyrics cap, widget/lock/MPRIS/SMTC/Spotlight/DLNA contracts | No Ghost Mode manual-share confirmation test; no PNG chunk/EXIF assertion; no Android `MediaMetadataCompat` extras leak test; no 0-widget disk persistence test; `LocalPlayerApi` FFI test skipped without env var |
| Extensions & diagnostics | [extension_storage_service_test.dart](../../test/extension_storage_service_test.dart), [app_crash_report_test.dart](../../test/app_crash_report_test.dart), [desktop_diagnostics_test.dart](../../test/desktop_diagnostics_test.dart), [log_export_rendering_test.dart](../../test/log_export_rendering_test.dart), [native_log_source_test.dart](../../test/native_log_source_test.dart), `rust_backend/crates/extensions/tests/` (6 files) | AES-GCM/master-key lifecycle, QuickJS limits, SSRF/redirect policy, crash formatting, log rotation & polling | No Dart↔Rust redaction parity test; no on-disk crash redaction test; no track/path zero-leak log test; no cross-extension `FileRegistry.temporary` or mobile `Documents/` overlap test |

### 5.2 Follow-Up Test Priorities

- **Task 002**: Automated A08 (enable mid-song -> offline plays -> restart -> reconnect), A09 (disable mid-song -> current absent, next present), pre-queued scrobble `held` persistence + discard/release, corrupt-prefs fail-closed (`unknown`), headless startup gating, Subsonic `scrobble` gating, Link `player.state`/`together/time`/`lyrics.translation` silencing, `AutoplayHistory` + Radio click suppression.
- **Task 003**: Widget tests for Ghost Mode toggle, persistent indicator, explainer sheet, held-queue discard/release UI, and manual-share confirmation prompt.
- **Task 004 / 005**: A04 byte-level absence test on `SharedProfileCard` JSON; A05 local-only matching and stripped fields test on `SongRecommendation`.
- **Hardening backlog**: Android `MediaMetadataCompat` extras test, PNG `IHDR`/`IDAT`/`IEND`-only test, Dart↔Rust redaction parity test, mobile `appDatabaseDirectory()` extension overlap rejection test.
