# Справочник API (`BetterRadio.Api`)

**Русский** | [English](API-Reference)

## BetterRadioApi

| Метод | Назначение |
|-------|------------|
| `RegisterModule(IRadioStationModule)` | Инициализировать модуль и зарегистрировать его станции/настройки |
| `RegisterStation(RadioStation)` | Зарегистрировать станцию напрямую |
| `UnregisterStation(string id)` | Удалить станцию по id |
| `GetStations()` | Список `StationDescriptor` |
| `ActiveStationId` | Id текущей играющей станции |
| `ApiVersion` | Версия API |

## RadioStation

Базовый класс станции.

- `Descriptor` — описание станции (`StationDescriptor`).
- `GetAvailability()` — `Available`, `Pending` или `Unavailable`.
- `Start(StationContext context)` — запуск; вернуть `true` при успехе.
- `Stop()` — остановка.
- `Skip()` — пропуск трека (по умолчанию `Context.Audio.Skip()`).
- `Tick()` — вызывается каждый кадр в главном потоке для всех зарегистрированных станций (включая неактивные). Используйте для обновления UI/статусов; проверяйте `Context` на активность.
- `WarmUp()` — вызывается один раз после загрузки игрового мира, до включения радио. Используйте для фонового резолва первых треков и `Http.Prefetch(...)`; не блокируйте главный поток.
- `protected Context` — контекст во время работы станции.

## TrackListStation / ITrack / TrackBatch

`TrackListStation` — готовый базовый класс для станций, играющих HTTP(S)-треки. Реализуйте `FetchTracks(int maxTracks)` (вызывается в фоновом потоке, можно делать сетевые запросы) и возвращайте `TrackBatch` до `TrackListStation.BatchSize` (5) треков `ITrack`. Ядро BetterRadio само занимается URL-очередью, прогревом следующих треков, сменой треков и `Skip()`.

```csharp
public sealed class MyStation : TrackListStation
{
    public override StationDescriptor Descriptor { get { return _descriptor; } }

    public override TrackBatch FetchTracks(int maxTracks)
    {
        var batch = new TrackBatch();
        for (int i = 0; i < maxTracks; i++)
            batch.Add("https://example.com/track" + i + ".mp3", "Title", "Artist", "mp3", 0);
        // Для ограниченного зацикленного плейлиста:
        // batch.IsPlaylist = true;
        // batch.PlaylistComplete = true; // в последнем батче
        return batch;
    }
}
```

- `ITrack` — `Id`, `Title`, `Artist`, `Url`, `Extension` (`mp3/aac/m4a/ogg/flac`), `DurationMs`. Реализуйте интерфейс для своих классов треков или используйте `StationTrack`.
- `TrackBatch` — `Tracks` (`List<ITrack>`), `Add(ITrack)` / `Add(url, title, artist, ...)`, `Error` (текст временной ошибки; движок повторит попытку), `IsPlaylist`, `PlaylistComplete`, `Shuffle` (по умолчанию `true`).
- **Ограниченный плейлист** (`IsPlaylist = true`): ядро запрашивает батчи до `PlaylistComplete`, кэширует все треки в ОЗУ (до 16 МиБ на трек), перемешивает и зацикливает их без повторной загрузки; кэш очищается при остановке станции. Для бесконечной станции `FetchTracks` вызывается снова, когда движку нужны новые треки.
- `TrackListStation.OnStart(StationContext)` / `OnStop()` — необязательные главнопоточные переопределения для проверки авторизации и очистки.

## StationDescriptor

`Id`, `Name`, `ShortName` (надпись на LCD), `MinFrequencyMHz`, `MaxFrequencyMHz`, `FrequencyToleranceMHz` (по умолчанию 0.05), `OnHomeStereo`, `OnPortableRadio`, `ChannelOrder`.

## StationContext

- `StationId`
- `Audio` (`StationAudio`)
- `SetNowPlaying(title, artist)`, `SetStatus(state, title, artist)`, `ReportError(error)`
- `Log(message)`, `LogError(message)`

## StationSettingsPanel

- `AddHeader(title)`, `AddText(text)` → `StationSettingsLabel` (`SetValue`), `AddButton(text, onClick)`.
- `AddButtonWithVisibility(text, onClick)` → `StationSettingsButton` (`SetVisible(bool)`).

## StationAudio

- `StartUrlQueue()` / `EnqueueTrack(StationTrack)` / `GetPendingTrackCount()`
- `PrefetchTrack(StationTrack[, maxBytes])` — заранее скачать начало следующего трека (используйте для 2 следующих песен)
- `StartPcmSink()` / `WritePcm(float[] samples, int frames)` / `WritePcm(float[] samples)`
- `Skip()`, `Stop()`, `SetPaused(bool)`, `SetGain(float)`
- `GetNativePlaybackInfo()` — JSON состояния (`state`, `track_id`, `title`, `artist`, `error`)

## Json

`Json.Parse`, `ParseObject`, `ParseArray`, `Serialize`, геттеры `GetString/GetLong/GetInt/GetDouble/GetBool/GetObject/GetArray/HasKey`.

## Http

- `Http.Response`: `Ok`, `StatusCode`, `Body`, `Error`, `Headers`, `SetCookies`, `IsSuccess`, `GetHeader(name)`.
- `Http.Get/Post/PostForm/Request/Request(...)` — запросы автоматически сохраняют `Set-Cookie` и отправляют подходящие cookie из `Http.Cookies`.
- `Http.Cookies` (`CookieJar`) — общий cookie-jar; `Http.SaveCookies(path)` / `Http.LoadCookies(path)` сохраняют его между запусками. Отдельный `CookieJar` можно передать в `Http.Request(..., int timeoutMs, CookieJar cookies)`.
- `Http.WaitCallback(port, timeoutMs)` → `HttpCallbackResult` (`Ok`, `Error`, `Method`, `Path`, `Query`, `Target`) — одноразовый loopback-listener для OAuth.
- `Http.Prefetch(url[, maxBytes])` — фоновый HTTP Range-прогрев начала трека (по умолчанию 1 МиБ); при воспроизведении через URL-очередь кэшированный префикс используется сразу, докачиваются только остальные байты.

## CookieJar

- `Set(url, setCookieHeader)` / `SetFromResponse(url, headers)` — разбор `Set-Cookie` (срок действия, `Max-Age`, `Domain`, `Path`, `Secure`, `HttpOnly`).
- `GetCookieHeader(url)` / `GetCookies(url)` / `GetAll()` — подходящие cookie для URL (поддерживаются `http/https/ws/wss`).
- `SetCookie(...)`, `Remove(name, domain, path)`, `RemoveExpired()`, `Clear()`, `Count`.
- `Save(path)` / `Load(path)` — сохранение в JSON.

## WebSocket

`WebSocketConnection.Connect(url, headers[, cookies])`, `Send(text)`, `Poll(timeoutMs)`, `Close()`, `Dispose()`. Входящие cookie из handshake сохраняются в jar, исходящий `Cookie` подставляется автоматически, если не передан в `headers`.

`WebSocketEvent`: `Event` (`open`, `text`, `binary`, `closed`, `error`, `timeout`), `Data`, `Error`, `CloseCode`, `CloseReason`; удобные свойства `IsOpen/IsText/IsError/IsClosed/IsTimeout`.
