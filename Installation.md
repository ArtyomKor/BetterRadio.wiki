# Installation and setup

**English** | [Русский](Installation-RU)

## Requirements

- My Summer Car or My Winter Car with **MSCLoader 1.4.2**.
- .NET Framework 3.5 (Unity Full profile) to build from source.
- Microsoft Edge **WebView2 Runtime** — for Spotify.

## Installation

1. Download `BetterRadio.dll` from GitHub Releases (or build it yourself).
2. Copy `BetterRadio.dll` to the game's `Mods` folder. Separate `radio_core.dll` files are not needed — the core is embedded into the DLL.
3. Start the game and open the mod settings in MSCLoader.

## Signing in to Yandex Music

In BetterRadio settings, click **Sign in to Yandex Music** and confirm the code on the page that opens.

## Signing in to Spotify

Two options:

- **Web player (legacy)**: click **Spotify login window (show/hide)** and sign in to the official web player in the hidden WebView2 window.
- **Spotify Premium via browser**: click **Spotify Premium: sign in with browser**.

## Frequencies and channels

| Where | Station |
|-------|---------|
| Car radio | YouTube: 74-75 MHz, Yandex Music: 76-77 MHz, Spotify: 85-86 MHz |
| Home stereo | `YOUTUBE`, `YANDEX`, `SPOTIFY` in the channel cycle |
| Portable radio | `YOUTUBE`, `YANDEX`, `SPOTIFY` between the vanilla channels |

Other frequencies and vanilla stations are not affected.
