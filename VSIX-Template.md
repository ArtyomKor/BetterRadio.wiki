# VSIX template for Visual Studio

**English** | [Русский](VSIX-Template-RU)

The extension sources live in the `Template/` folder of the BetterRadio repository. You can download the ready-to-use template [here](https://github.com/ArtyomKor/BetterRadio/releases/latest/download/BetterRadioAddonTemplates.vsix).

## Build

Requires Visual Studio 2022/2026 with MSBuild and the .NET Framework 4.8 targeting pack:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File Template\build.ps1
```

Output: `Template\dist\BetterRadioAddonTemplates.vsix`.

## Installation

Close Visual Studio and run:

```powershell
& "<VS>\Common7\IDE\VSIXInstaller.exe" "Template\dist\BetterRadioAddonTemplates.vsix"
```

After starting VS: **Create a new project** → search for `BetterRadio Addon`.

## What the wizard does

- Auto-detects My Summer Car / My Winter Car folders via Steam (`SteamPath`/`InstallPath` and `steamapps\libraryfolders.vdf`).
- Sets the path to `BetterRadio.dll` (defaults to `<game>\Mods\BetterRadio.dll`).
- Mod name, author, version, target game selection (`Both (MSC + MWC)`, `My Winter Car`, `My Summer Car`).
- **Station API** selection: `TrackListStation (new, recommended)` — only provide tracks via `FetchTracks`, while the engine handles preload, queueing, prefetch, resume and playlists; or `RadioStation (old, full control)` — manually manage `Start`/`Stop`, queues, PCM/custom audio, etc.
- `Setup ModSettings`.
- Extra references: `PlayMaker`, `Assembly-CSharp`, `cInput`, `UnityEngine.UI`, `0Harmony`, `Assembly-CSharp-firstpass`.

## What gets generated

- A ready `.csproj` for .NET 3.5 / Unity 5 with configured references and DLL copying to `Mods`.
- `<Mod>.cs` with `Mod_OnLoad` registering the `MyStationModule` example.
- `MyStation.cs` — example for the selected API: `TrackListStation` with `FetchTracks`, or `RadioStation` with `Start`/`Stop` and direct URL queue.
- `MyStationModule.cs` — `IRadioStationModule` example with a settings section.
- Item templates **BetterRadio Station** (`TrackListStation`) and **BetterRadio Station Module** under Add → New Item.
