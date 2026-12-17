# Addon development

**English** | [Русский](Addon-Development-RU)

An addon is a regular MSCLoader mod that references `BetterRadio.dll` and registers its station or module through `BetterRadio.Api`.

## 1. Creating a project

### Using the VSIX template (recommended)

Install the [VSIX template](VSIX-Template), choose **Create a new project → BetterRadio Addon**, and specify the game folders and the path to `BetterRadio.dll` in the wizard.

## 2. Minimal station

The recommended base class is `TrackListStation`: return track batches and let BetterRadio handle queueing, prefetching, random tune-in, resume and the unified queue/history UI.

```csharp
using BetterRadio.Api;

public sealed class MyStation : TrackListStation
{
    private readonly StationDescriptor _d = new StationDescriptor(
        "mystation", "My Station (90–92 MHz)", "MYSTN")
    {
        MinFrequencyMHz = 90.0f,
        MaxFrequencyMHz = 92.0f,
        OnHomeStereo = true,
        OnPortableRadio = true,
        ChannelOrder = 50
    };

    public override StationDescriptor Descriptor { get { return _d; } }

    public override TrackBatch FetchTracks(int maxTracks)
    {
        var batch = new TrackBatch();
        for (int i = 0; i < maxTracks; i++)
        {
            batch.Add(
                "https://example.com/track" + i + ".mp3",
                "Example Track",
                "Example Artist",
                "mp3",
                0);
        }
        // For a bounded looping playlist:
        // batch.IsPlaylist = true;
        // batch.PlaylistComplete = true; // on the last batch
        return batch;
    }
}
```

Registration in the mod:

```csharp
private void Mod_OnLoad()
{
    BetterRadioApi.RegisterStation(new MyStation());
}
```

For a custom audio pipeline or manual queue control, inherit `RadioStation` directly and implement `Start(StationContext)` / `Stop()` with `context.Audio.StartUrlQueue()` / `EnqueueTrack(...)` (or the PCM sink). The VSIX wizard can generate either variant.

## 3. Module with settings

`IRadioStationModule` lets you register multiple stations and add a section to BetterRadio settings:

```csharp
public sealed class MyModule : IRadioStationModule
{
    public string Id { get { return "mymodule"; } }
    public string Name { get { return "My Module"; } }

    public void Initialize(IBetterRadioHost host)
    {
        host.RegisterStation(new MyStation());
        host.AddSettingsSection(panel =>
        {
            panel.AddHeader("My Module");
            StationSettingsLabel label = panel.AddText("Ready");
            panel.AddButton("Test", () => label.SetValue("Clicked"));
        });
    }
}
```

```csharp
BetterRadioApi.RegisterModule(new MyModule());
```

## 4. Audio

- **Track list (recommended)**: inherit `TrackListStation` and implement `FetchTracks(int maxTracks)` returning a `TrackBatch` of up to 5 `ITrack`/`StationTrack` items. BetterRadio handles the URL queue, prefetching, skipping and background refill requests when tracks are about to run out. Set `batch.IsPlaylist = true` (and `PlaylistComplete = true` on the last batch) for a bounded playlist: the core collects all tracks, caches them in RAM, shuffles and loops them until the station stops. For remote-control protocols (Ynison-like queue/state sync), use `Session` (`TrackListSession`) to inspect the queue/history and playback state, pause/set gain, jump with `PlayIndex`/`PlayTrack` or adopt an external queue with `ReplaceQueue`; override `OnTrackChanged` to react to track changes.
- **In-game window UI**: override `RadioStation.BuildWindowUi(StationWindowPanel panel)` to add station-specific controls (charts, playlists, settings) to the shared BetterRadio window (F8). Use `panel.AddHeader/AddText/AddSeparator/AddButton/AddSmallButton/AddTextField/AddToggle/BeginHorizontal/EndHorizontal/AddFlexibleSpace/AddSpace/BeginScrollView/EndScrollView`; the core renders now playing, controls and the unified queue/history list automatically for `TrackListStation`. Set `HasCustomWindowContent` to `true` when your section needs extra space, or `ShowInWindow` to `false` to hide the station tab while keeping it playable.
- **URL queue directly**: `StartUrlQueue()` + `EnqueueTrack(StationTrack)` — BetterRadio downloads and decodes MP3/AAC/M4A/OGG/FLAC itself. Suitable for custom playback logic.
- **PCM sink**: `StartPcmSink()` + `WritePcm(float[])` — if you generate the audio yourself (44.1 kHz, stereo, float).
- `GetPendingTrackCount()` returns the number of tracks waiting in the queue.
- `PrefetchTrack(StationTrack)` / `Http.Prefetch(url[, maxBytes[, headers]])` pre-download the beginning of upcoming tracks. `TrackListStation.WarmUp()` already preloads/refetches batches in the background; override `RadioStation.WarmUp()` only for your own custom preparation.

## 5. Network, JSON, and WebSocket

- `BetterRadio.Api.Http` — HTTP requests (`Get/Post/PostForm/Request`, `WaitCallback` for OAuth callbacks, `Prefetch` for track preloading).
- `BetterRadio.Api.CookieJar` — cookie storage used automatically by `Http`; can be saved/loaded with `Save(path)` / `Load(path)`.
- `BetterRadio.Api.Json` — JSON parser/serializer.
- `BetterRadio.Api.WebSocketConnection` — WebSocket client: `Connect`, `Send`, `Poll`, `Close` (also uses stored cookies for the handshake).

## 6. Publishing

- Distribute only your addon's DLL.
- Users install `BetterRadio.dll` separately.
