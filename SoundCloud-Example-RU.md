# Пример SoundCloud

**Русский** | [English](SoundCloud-Example)

Готовый пример аддона: [SoundCloudExample](https://github.com/ArtyomKor/SoundCloudExample) (отдельный репозиторий).

- Станция **SoundCloud** 90–92 МГц, `SNDCLD`.
- OAuth 2.1 Authorization Code + PKCE через браузер и локальный callback (`BetterRadio.Api.Http.WaitCallback`).
- Хранение и автообновление токенов (`SoundCloudExample_tokens.json`).
- Построен на `TrackListStation`: возвращает до 5 треков за вызов `FetchTracks(maxTracks)`; очередью, прогревом и воспроизведением занимается BetterRadio.
- Заданный `PlaylistUrl` возвращается как ограниченный плейлист (`IsPlaylist` / `PlaylistComplete`), поэтому BetterRadio кэширует весь плейлист в ОЗУ, перемешивает и зацикливает его.
- В режиме ленты старт идёт из `/stream`, а при запросе ядра добавляются похожие треки через `/tracks/{id}/related`.
- Использует `BetterRadio.Api.Json` и `BetterRadio.Api.Http`, без своего JSON-парсера и без `System.Net`.

## Настройка

1. Укажи свои значения в `SoundCloudConfig` (`SoundCloudAuth.cs`): `DefaultClientId`, `DefaultClientSecret`, `DefaultRedirectUri = http://127.0.0.1:8765/callback`.
2. Собери проект и установи `SoundCloudExample.dll` в `Mods` (рядом с `BetterRadio.dll`).
3. В настройках BetterRadio нажми **Войти в SoundCloud** / **Sign in to SoundCloud**.

## Сборка

```powershell
msbuild SoundCloudExample.csproj /p:Configuration=Release
```

Подробности — в [README SoundCloudExample](https://github.com/ArtyomKor/SoundCloudExample/blob/main/README.ru.md).
