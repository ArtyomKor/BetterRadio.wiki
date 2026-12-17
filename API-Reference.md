# API reference (`BetterRadio.Api`)

**English** | [Русский](API-Reference-RU)

## BetterRadioApi

| Method | Purpose |
|--------|---------|
| `RegisterModule(IRadioStationModule)` | Initialize a module and register its stations/settings |
| `RegisterStation(RadioStation)` | Register a station directly |
| `UnregisterStation(string id)` | Remove a station by id |
| `GetStations()` | List of `StationDescriptor` |
| `ActiveStationId` | Id of the currently playing station |
| `ApiVersion` | API version |

## RadioStation

Base class for a station.

- `Descriptor` — station description (`StationDescriptor`).
- `GetAvailability()` — `Available`, `Pending`, or `Unavailable`.
- `Start(StationContext context)` — start; return `true` on success.
- `Stop()` — stop.
- `Skip()` — skip the current track (defaults to `Context.Audio.Skip()`).
- `Tick()` — called every frame on the main thread for all registered stations (including inactive ones). Use it to update UI/status; check `Context` for active playback.
- `WarmUp()` — called once after the game world loads, before any radio is turned on. Use it for background resolution of the first tracks and `Http.Prefetch(...)`; do not block the main thread.
- `BuildWindowUi(StationWindowPanel panel)` — optional station-specific controls inside the common in-game BetterRadio window (F8). The core already draws now playing, pause/next/previous and the unified queue/history list for `TrackListStation`; add charts, playlists, settings, etc. with the `StationWindowPanel` methods.
- `HasCustomWindowContent` — return `true` when `BuildWindowUi` draws its own scrollable area and needs extra vertical space below the common queue/history list.
- `ShowInWindow` — default `true`; override to `false` to hide the station's tab in the in-game window while keeping it playable on the radio.
- `protected Context` — playback context while the station is active.

## TrackListStation / ITrack / TrackBatch

`TrackListStation` is a ready-made base class for stations that play HTTP(S) audio tracks. Implement `FetchTracks(int maxTracks)` (called on a background thread, may block for network requests) and return a `TrackBatch` with up to `TrackListStation.BatchSize` (5) `ITrack` items. The BetterRadio core handles the URL queue, prefetching the next tracks, track transitions and `Skip()`.

The engine automatically keeps the track list filled: when the game world loads it calls `FetchTracks(5)` before the radio is switched on and prefetches the first upcoming URLs; while songs are playing it calls `FetchTracks` again as tracks are consumed to replenish the list. `FetchTracks` may therefore run before `OnStart`, must be self-contained/thread-safe, and should not depend on state initialized only in `OnStart`. On activation the first track starts at a random offset; stopping and starting again within 1.5 seconds resumes the same track/position, while a longer pause moves to the next queued track with a random offset.

```csharp
public sealed class MyStation : TrackListStation
{
    public override StationDescriptor Descriptor { get { return _descriptor; } }

    public override TrackBatch FetchTracks(int maxTracks)
    {
        var batch = new TrackBatch();
        for (int i = 0; i < maxTracks; i++)
            batch.Add("https://example.com/track" + i + ".mp3", "Title", "Artist", "mp3", 0);
        // For a bounded looping playlist:
        // batch.IsPlaylist = true;
        // batch.PlaylistComplete = true; // on the final batch
        return batch;
    }
}
```

- `ITrack` — `Id`, `Title`, `Artist`, `Url`, `Extension` (`mp3/aac/m4a/ogg/flac`), `DurationMs`, `StartOffsetMs` (optional resume/tune-in offset). Implement it for custom track classes, or use the built-in `StationTrack` (which has `Id`, `Title`, `Artist`, `Url`, `Extension`, `DurationMs`, `StartOffsetMs`, `Headers` fields and the `(url, title, artist)` / `(id, url, extension, title, artist, durationMs)` constructors).
- `ITrackHeaders` — optional interface for custom track classes to supply per-track `Dictionary<string, string> Headers` (for example a provider-specific `User-Agent`); `StationTrack` implements it via its `Headers` field.
- `TrackBatch` — `Tracks` (`List<ITrack>`), `Add(ITrack)` / `Add(url, title, artist)` / `Add(url, title, artist, extension, durationMs)`, `Error` (temporary failure text; the engine retries), `IsPlaylist`, `PlaylistComplete`, `Shuffle` (default `true`).
- **Bounded playlist** (`IsPlaylist = true`): the core fetches batches until `PlaylistComplete`, caches up to 64 tracks in RAM (up to 16 MiB per track), shuffles and loops them without re-downloading; the cache is cleared when the station stops. `FetchTracks` is called again whenever the engine needs more tracks for an infinite station.
- `TrackListStation.OnStart(StationContext)` / `OnStop()` — optional main-thread overrides for credential checks and cleanup.
- `TrackListStation.OnTrackChanged(ITrack track, int index)` — main-thread hook called when the playing track changes.
- `TrackListStation.CanResolveTracks` / `ResolveTrack(ITrack)` — optional override for services whose remote queue provides only track IDs/titles: return `true` from `CanResolveTracks` and resolve a `StationTrack`/`ITrack` URL in `ResolveTrack` (called on a background thread by the engine).
- **Resume/tune-in behavior**: the first track after the radio is switched on starts at a random offset inside the track (so it feels like tuning into a live broadcast). Turning the radio off and on again within 1.5 seconds resumes the same track at the saved position; after a longer pause the next activation advances to the next track in the queue and starts it at a random offset. `ReplaceQueue` / `PlayIndex` use their explicit offsets instead (unless `randomizeFirstTrack` is set on `ReplaceQueue`). Saved resume state also preserves `Gain` between radio sessions.

### TrackListSession (remote-control / Ynison-like sync)

`TrackListStation.Session` (available from `OnStart` and while active) exposes the engine queue and playback state and allows remote-services sync (Ynison-like queue/current-track/progress/pause/volume protocols) without leaving the simple track-list model:

- `Queue` (`IList<ITrack>` snapshot), `History` (`IList<ITrack>` chronological played tracks), `CurrentIndex`, `CurrentTrack`, `State`, `Error`, `PositionMs`, `DurationMs`, `Paused`, `Gain`, `GetState()` (`TrackListState` snapshot).
- `ReplaceQueue(IList<ITrack> tracks, int startIndex, long startOffsetMs, bool loop = false, bool randomizeFirstTrack = false)` — adopt an external queue and play from `startIndex`/offset; with `loop` the queue repeats, and with `randomizeFirstTrack` the first played track starts at a random offset (used by the YouTube station). Tracks may have an empty `Url` when the station overrides `CanResolveTracks`/`ResolveTrack`: the engine resolves them in the background, cancels stale requests, coalesces identical pending queues and ignores repeated updates matching the current queue (seeking via `PlayIndex` if only the index changed).
- `PlayIndex(int index, long startOffsetMs = 0)` — jump to a track already in the session queue.
- `PlayTrack(ITrack track, long startOffsetMs = 0)` — replay a track from the queue/history; if it is no longer in the queue it is played as a single now-playing track.
- `Skip()`, `Paused = ...`, `Gain = ...`.
- All methods are thread-safe; queue changes are applied on the next main-thread tick. Combine with `BetterRadio.Api.WebSocketConnection`, `Http` and `Json` to implement a Ynison-like remote state/control client. Progress is tracked including `StartOffsetMs`, pause/resume and seeks; native playback info JSON now also includes `paused` and `gain`.

## StationDescriptor

`Id`, `Name`, `ShortName` (LCD label), `MinFrequencyMHz`, `MaxFrequencyMHz`, `FrequencyToleranceMHz` (default 0.05), `OnHomeStereo`, `OnPortableRadio`, `ChannelOrder`.

## StationContext

- `StationId`
- `Audio` (`StationAudio`)
- `SetNowPlaying(title, artist)`, `SetNowPlaying(StationTrack track)`, `SetStatus(state, title, artist)`, `ReportError(error)`
- `Log(message)`, `LogError(message)`

## StationSettingsPanel

- `AddHeader(title)`, `AddText(text)` → `StationSettingsLabel` (`SetValue`), `AddButton(text, onClick)`.
- `AddButtonWithVisibility(text, onClick)` → `StationSettingsButton` (`SetVisible(bool)`).

## StationWindowPanel

Builder passed to `BuildWindowUi` for station-specific controls in the shared F8 window. Methods are called on every `OnGUI` pass, so keep mutable state (text field contents, toggles, scroll data) in the station instance. `AddHeader(title)`, `AddText(text)`, `AddSeparator()`, `AddButton(text, onClick)` (returns `bool`), `AddSmallButton(text, width, onClick)` (returns `bool`), `AddTextField(value, maxLength, onChanged)` (returns the new `string` value), `AddToggle(text, value, onChanged)` (returns `bool`), `BeginHorizontal()` / `EndHorizontal()`, `AddFlexibleSpace()`, `AddSpace(pixels)`, `BeginScrollView(key)` / `EndScrollView()`.

## StationAudio

- `StartUrlQueue()` / `EnqueueTrack(StationTrack)` / `EnqueueTrack(StationTrack, long startOffsetMs)` / `GetPendingTrackCount()`
- `PrefetchTrack(StationTrack[, maxBytes])` — pre-download the beginning of an upcoming track (use for the next 2 songs), including the track's `ITrackHeaders` if present
- `StartPcmSink()` / `WritePcm(float[] samples, int frames)` / `WritePcm(float[] samples)`
- `Skip()`, `Stop()`, `SetPaused(bool)`, `SetGain(float)`
- `GetNativePlaybackInfo()` — playback state JSON (`state`, `paused`, `gain`, `track_id`, `title`, `artist`, `error`)

## Json

`Json.Parse`, `ParseObject`, `ParseArray`, `Serialize`, getters `GetString/GetLong/GetInt/GetDouble/GetBool/GetObject/GetArray/HasKey`.

## Http

- `HttpResponse` (returned by `Http.Get/Post/PostForm/Request`): `Ok`, `StatusCode`, `Body`, `Error`, `Headers`, `SetCookies`, `IsSuccess`, `GetHeader(name)`.
- `Http.Get/Post/PostForm/Request/Request(...)` — requests automatically store `Set-Cookie` and send matching cookies from `Http.Cookies`.
- `Http.Cookies` (`CookieJar`) — shared jar; `Http.SaveCookies(path)` / `Http.LoadCookies(path)` persist it between sessions. Pass a separate `CookieJar` to `Http.Request(..., int timeoutMs, CookieJar cookies)` to isolate a service.
- `Http.WaitCallback(port, timeoutMs)` → `HttpCallbackResult` (`Ok`, `Error`, `Method`, `Path`, `Query`, `Target`) — one-shot loopback listener for OAuth.
- `Http.Prefetch(url[, maxBytes[, headers]])` — background HTTP Range preload of the beginning of a track (1 MiB by default, clamped to 64 KiB..2 MiB), optionally with per-track HTTP headers; URL-queue playback consumes the cached prefix and downloads only the remaining bytes.

## CookieJar

- `Set(url, setCookieHeader)` / `SetFromResponse(url, headers)` — parse `Set-Cookie` (expiry, `Max-Age`, `Domain`, `Path`, `Secure`, `HttpOnly`).
- `GetCookieHeader(url)` / `GetCookies(url)` / `GetAll()` — matching cookies for a URL (supports `http/https/ws/wss`).
- `SetCookie(...)`, `Remove(name, domain, path)`, `RemoveExpired()`, `Clear()`, `Count`.
- `Save(path)` / `Load(path)` — JSON persistence.

## WebSocket

`WebSocketConnection.Connect(url, headers[, cookies])`, `Send(text)`, `Poll(timeoutMs)`, `Close()`, `Dispose()`. Incoming cookies are captured from the handshake and stored in the jar; outgoing `Cookie` is added automatically unless supplied in `headers`.

`WebSocketEvent`: `Event` (`open`, `text`, `binary`, `closed`, `error`, `timeout`), `Data`, `Error`, `CloseCode`, `CloseReason`; convenience properties `IsOpen/IsText/IsError/IsClosed/IsTimeout`.
