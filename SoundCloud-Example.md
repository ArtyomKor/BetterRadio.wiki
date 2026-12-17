# SoundCloud example

**English** | [Русский](SoundCloud-Example-RU)

A complete addon example: [SoundCloudExample](https://github.com/ArtyomKor/SoundCloudExample) (a separate repository). Requires **BetterRadio 2.1.0+**.

- **SoundCloud** station at 90–92 MHz, `SNDCLD`.
- OAuth 2.1 Authorization Code + PKCE via the browser and a local callback (`BetterRadio.Api.Http.WaitCallback`).
- Token storage and automatic refresh (`SoundCloudExample_tokens.json`).
- Built on `TrackListStation`: returns up to 5 tracks per `FetchTracks(maxTracks)` batch (also called before `OnStart` during world-load preload); BetterRadio handles queueing, prefetching, random tune-in/resume, playback and the unified queue/history window.
- A configured `PlaylistUrl` is returned as a bounded playlist (`IsPlaylist` / `PlaylistComplete`), so BetterRadio caches up to 64 tracks in RAM (16 MiB per track), shuffles and loops them.
- Stream mode starts from the personal `/stream` feed and expands with related tracks via `/tracks/{id}/related` when the core requests more.
- Uses `BetterRadio.Api.Json` and `BetterRadio.Api.Http`, with no custom JSON parser and no `System.Net`.

## Setup

1. Set your values in `SoundCloudConfig` (`SoundCloudAuth.cs`): `DefaultClientId`, `DefaultClientSecret`, `DefaultRedirectUri = http://127.0.0.1:8765/callback`.
2. Build the project and install `SoundCloudExample.dll` into `Mods` (next to `BetterRadio.dll`).
3. In BetterRadio settings, click **Sign in to SoundCloud**.

## Build

```powershell
msbuild SoundCloudExample.csproj /p:Configuration=Release
```

For details, see the [SoundCloudExample README](https://github.com/ArtyomKor/SoundCloudExample/blob/main/README.md).
