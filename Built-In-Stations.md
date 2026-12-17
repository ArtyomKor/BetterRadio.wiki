# Built-in stations

**English** | [Русский](Built-In-Stations-RU)

All built-in stations are implemented as regular C# modules on the public BetterRadio API (`IRadioStationModule`): YouTube and Yandex Music use `TrackListStation`, Spotify uses `RadioStation` for its custom WebView2/WASAPI capture pipeline. Yandex Music and Spotify hide their F8 window tabs (`ShowInWindow = false`) and are controlled through the radio/settings; YouTube appears in the unified window.

## YouTube (74–75 MHz)

- In-game IMGUI window (F8 or the settings button): paste a playlist/mix link and press Load; until a playlist is loaded the station is hidden from the car/home/portable channel cycles and writes no console reminders. While the radio is tuned to YouTube, the playlist is shown in the unified queue/history list, click any track to play, the playlist loops continuously and playback starts at a random tune-in position.
- No account/cookies: playlist metadata is fetched via public InnerTube requests; direct audio URLs (AAC/M4A) are resolved lazily per track through the iOS InnerTube producer client first, with Android VR as fallback (iOS URLs handle Range requests past 1 MiB reliably).
- Works with regular `PL...` playlists and `RD...` mixes; dynamic mixes are tied to the link returned by YouTube.
- **Cast to TV**: the mod advertises a DIAL device (`BetterRadio`) via SSDP and runs a YouTube Lounge screen session (screen-id secret included); the YouTube mobile app can discover/link it (TV pairing code is shown in the window) and send play/pause/next/seek/queue commands.

## Yandex Music (76–77 MHz)

- Authorization: OAuth Device Flow (button in settings), tokens in `BetterRadio_tokens.json`, refresh via C# HTTP.
- Playlist: "My Wave" — requests to the rotor API, resolving direct track URLs, and a URL stream queue managed by `TrackListStation` (automatic world-load preload, refill as songs play, resume and random tune-in).
- Ynison: connects via the shared BetterRadio WebSocket API and `TrackListSession`; the phone sees the **BetterRadio** device and can pause/resume, choose tracks/queue, and control volume.

## Spotify (85–86 MHz)

Two modes:

1. **Web player**: hidden WebView2 with the official web player; audio is captured via WASAPI process loopback. Sign in with the **Spotify login window (show/hide)** button.
2. **Spotify Premium via browser**: OAuth PKCE in the browser (`http://127.0.0.1:8766/callback`), then Spotify Web API + official Web Playback SDK in hidden WebView2. Requires a Premium subscription.

Tracks for the Premium mode come from `top/tracks`, `me/tracks`, or `recently-played`; playback is controlled via Web API/SDK. Audio is still captured through WASAPI and routed through the game's radio output.
