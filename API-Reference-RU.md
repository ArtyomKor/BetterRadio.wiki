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
- `Tick()` - вызывается каждый кадр в главном потоке для всех зарегистрированных станций (включая неактивные). Используйте для обновления UI/статусов; проверяйте `Context` на активность.
- `WarmUp()` — вызывается один раз после загрузки игрового мира, до включения радио. Используйте для фонового резолва первых треков и `Http.Prefetch(...)`; не блокируйте главный поток.
- `BuildWindowUi(StationWindowPanel panel)` — необязательные элементы станции в общем игровом окне BetterRadio (F8). Ядро уже рисует текущий трек, кнопки управления и единый список очереди/истории для `TrackListStation`; добавляйте чарты, плейлисты, настройки и т.д. методами `StationWindowPanel`.
- `HasCustomWindowContent` — верните `true`, если `BuildWindowUi` рисует свою прокручиваемую область и ей нужно дополнительное место под общим списком очереди/истории.
- `ShowInWindow` — по умолчанию `true`; переопределите на `false`, чтобы скрыть вкладку станции в игровом окне, оставив её доступной на радио.
- `protected Context` — контекст во время работы станции.

## TrackListStation / ITrack / TrackBatch

`TrackListStation` — готовый базовый класс для станций, играющих HTTP(S)-треки. Реализуйте `FetchTracks(int maxTracks)` (вызывается в фоновом потоке, можно делать сетевые запросы) и возвращайте `TrackBatch` до `TrackListStation.BatchSize` (5) треков `ITrack`. Ядро BetterRadio само занимается URL-очередью, прогревом следующих треков, сменой треков и `Skip()`.

Ядро автоматически поддерживает список треков заполненным: при загрузке игрового мира оно вызывает `FetchTracks(5)` ещё до включения радио и прогревает первые ссылки; по мере воспроизведения песен снова вызывает `FetchTracks`, пополняя список. Поэтому `FetchTracks` может вызываться до `OnStart`, должен быть самодостаточным/потокобезопасным и не полагаться на состояние, инициализируемое только в `OnStart`. При включении первый трек стартует со случайной позиции; выключение и включение в течение 1.5 секунд продолжает тот же трек с той же позиции, а после более долгой паузы включается следующий трек очереди со случайной позиции.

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

- `ITrack` — `Id`, `Title`, `Artist`, `Url`, `Extension` (`mp3/aac/m4a/ogg/flac`), `DurationMs`, `StartOffsetMs` (необязательное смещение для продолжения/включения с позиции). Реализуйте интерфейс для своих классов треков или используйте `StationTrack` (поля `Id`, `Title`, `Artist`, `Url`, `Extension`, `DurationMs`, `StartOffsetMs`, `Headers` и конструкторы `(url, title, artist)` / `(id, url, extension, title, artist, durationMs)`).
- `ITrackHeaders` — необязательный интерфейс для своих классов треков с `Dictionary<string, string> Headers` (например, свой `User-Agent`); `StationTrack` реализует его через поле `Headers`.
- `TrackBatch` — `Tracks` (`List<ITrack>`), `Add(ITrack)` / `Add(url, title, artist)` / `Add(url, title, artist, extension, durationMs)`, `Error` (текст временной ошибки; движок повторит попытку), `IsPlaylist`, `PlaylistComplete`, `Shuffle` (по умолчанию `true`).
- **Ограниченный плейлист** (`IsPlaylist = true`): ядро запрашивает батчи до `PlaylistComplete`, кэширует до 64 треков в ОЗУ (до 16 МиБ на трек), перемешивает и зацикливает их без повторной загрузки; кэш очищается при остановке станции. Для бесконечной станции `FetchTracks` вызывается снова, когда движку нужны новые треки.
- `TrackListStation.OnStart(StationContext)` / `OnStop()` — необязательные главнопоточные переопределения для проверки авторизации и очистки.
- `TrackListStation.OnTrackChanged(ITrack track, int index)` — главнопоточный хук при смене играющего трека.
- `TrackListStation.CanResolveTracks` / `ResolveTrack(ITrack)` — необязательное переопределение для сервисов, чья удалённая очередь содержит только ID/названия треков: верните `true` из `CanResolveTracks` и получите `StationTrack`/`ITrack` с URL в `ResolveTrack` (движок вызывает его в фоновом потоке).
- **Продолжение и включение с позиции**: первый трек после включения радио стартует со случайной позиции внутри трека (как будто включились в эфир). Если выключить и снова включить радио в течение 1.5 секунд, тот же трек продолжится с сохранённой позиции; после более долгого выключения следующее включение перейдёт к следующему треку очереди и запустит его со случайной позиции. `ReplaceQueue` / `PlayIndex` используют явно переданные смещения (если для `ReplaceQueue` не задан `randomizeFirstTrack`). Сохранённое состояние продолжения также хранит `Gain` между включениями радио.

### TrackListSession (удалённое управление / синхронизация в стиле Ynison)

`TrackListStation.Session` (доступно из `OnStart` и во время работы станции) открывает очередь движка и состояние воспроизведения и позволяет синхронизировать простую URL-станцию с внешними сервисами (протоколы вроде Ynison: очередь/текущий трек/позиция/пауза/громкость):

- `Queue` (снимок `IList<ITrack>`), `History` (`IList<ITrack>` — история проигранных треков), `CurrentIndex`, `CurrentTrack`, `State`, `Error`, `PositionMs`, `DurationMs`, `Paused`, `Gain`, `GetState()` (снимок `TrackListState`).
- `ReplaceQueue(IList<ITrack> tracks, int startIndex, long startOffsetMs, bool loop = false, bool randomizeFirstTrack = false)` — принять внешнюю очередь и играть с `startIndex`/смещения; при `loop` очередь зацикливается, а при `randomizeFirstTrack` первый воспроизводимый трек стартует со случайной позиции (используется станцией YouTube). У треков может быть пустой `Url`, если станция переопределила `CanResolveTracks`/`ResolveTrack`: движок резолвит их в фоне, отменяет устаревшие запросы, объединяет одинаковые ожидающие очереди и игнорирует повторные обновления, совпадающие с текущей очередью (при изменении только индекса делает `PlayIndex`).
- `PlayIndex(int index, long startOffsetMs = 0)` — перейти к треку из текущей очереди сессии.
- `PlayTrack(ITrack track, long startOffsetMs = 0)` — повторить трек из очереди/истории; если его уже нет в очереди, он играет как одиночный текущий трек.
- `Skip()`, `Paused = ...`, `Gain = ...`.
- Все методы потокобезопасны; изменения очереди применяются на следующем главнопоточном тике. Вместе с `BetterRadio.Api.WebSocketConnection`, `Http` и `Json` позволяет реализовать клиент удалённого управления вроде Ynison. Позиция учитывает `StartOffsetMs`, паузу/возобновление и переходы; JSON нативного состояния воспроизведения теперь также содержит `paused` и `gain`.

## StationDescriptor

`Id`, `Name`, `ShortName` (надпись на LCD), `MinFrequencyMHz`, `MaxFrequencyMHz`, `FrequencyToleranceMHz` (по умолчанию 0.05), `OnHomeStereo`, `OnPortableRadio`, `ChannelOrder`.

## StationContext

- `StationId`
- `Audio` (`StationAudio`)
- `SetNowPlaying(title, artist)`, `SetNowPlaying(StationTrack track)`, `SetStatus(state, title, artist)`, `ReportError(error)`
- `Log(message)`, `LogError(message)`

## StationSettingsPanel

- `AddHeader(title)`, `AddText(text)` → `StationSettingsLabel` (`SetValue`), `AddButton(text, onClick)`.
- `AddButtonWithVisibility(text, onClick)` → `StationSettingsButton` (`SetVisible(bool)`).

## StationWindowPanel

Построитель для `BuildWindowUi` — добавляет элементы станции в общее окно F8. Методы вызываются на каждом проходе `OnGUI`, поэтому изменяемое состояние (текст полей, переключатели, прокрутку) храните в экземпляре станции. Методы: `AddHeader(title)`, `AddText(text)`, `AddSeparator()`, `AddButton(text, onClick)` (возвращает `bool`), `AddSmallButton(text, width, onClick)` (возвращает `bool`), `AddTextField(value, maxLength, onChanged)` (возвращает новую строку `string`), `AddToggle(text, value, onChanged)` (возвращает `bool`), `BeginHorizontal()` / `EndHorizontal()`, `AddFlexibleSpace()`, `AddSpace(pixels)`, `BeginScrollView(key)` / `EndScrollView()`.

## StationAudio

- `StartUrlQueue()` / `EnqueueTrack(StationTrack)` / `EnqueueTrack(StationTrack, long startOffsetMs)` / `GetPendingTrackCount()`
- `PrefetchTrack(StationTrack[, maxBytes])` — заранее скачать начало следующего трека (используйте для 2 следующих песен), с учётом `ITrackHeaders` трека
- `StartPcmSink()` / `WritePcm(float[] samples, int frames)` / `WritePcm(float[] samples)`
- `Skip()`, `Stop()`, `SetPaused(bool)`, `SetGain(float)`
- `GetNativePlaybackInfo()` — JSON состояния (`state`, `paused`, `gain`, `track_id`, `title`, `artist`, `error`)

## Json

`Json.Parse`, `ParseObject`, `ParseArray`, `Serialize`, геттеры `GetString/GetLong/GetInt/GetDouble/GetBool/GetObject/GetArray/HasKey`.

## Http

- `HttpResponse` (возвращается `Http.Get/Post/PostForm/Request`): `Ok`, `StatusCode`, `Body`, `Error`, `Headers`, `SetCookies`, `IsSuccess`, `GetHeader(name)`.
- `Http.Get/Post/PostForm/Request/Request(...)` — запросы автоматически сохраняют `Set-Cookie` и отправляют подходящие cookie из `Http.Cookies`.
- `Http.Cookies` (`CookieJar`) — общий cookie-jar; `Http.SaveCookies(path)` / `Http.LoadCookies(path)` сохраняют его между запусками. Отдельный `CookieJar` можно передать в `Http.Request(..., int timeoutMs, CookieJar cookies)`.
- `Http.WaitCallback(port, timeoutMs)` → `HttpCallbackResult` (`Ok`, `Error`, `Method`, `Path`, `Query`, `Target`) — одноразовый loopback-listener для OAuth.
- `Http.Prefetch(url[, maxBytes[, headers]])` — фоновый HTTP Range-прогрев начала трека (по умолчанию 1 МиБ, ограничивается 64 КиБ..2 МиБ), при необходимости с HTTP-заголовками трека; при воспроизведении через URL-очередь кэшированный префикс используется сразу, докачиваются только остальные байты.

## CookieJar

- `Set(url, setCookieHeader)` / `SetFromResponse(url, headers)` — разбор `Set-Cookie` (срок действия, `Max-Age`, `Domain`, `Path`, `Secure`, `HttpOnly`).
- `GetCookieHeader(url)` / `GetCookies(url)` / `GetAll()` — подходящие cookie для URL (поддерживаются `http/https/ws/wss`).
- `SetCookie(...)`, `Remove(name, domain, path)`, `RemoveExpired()`, `Clear()`, `Count`.
- `Save(path)` / `Load(path)` — сохранение в JSON.

## WebSocket

`WebSocketConnection.Connect(url, headers[, cookies])`, `Send(text)`, `Poll(timeoutMs)`, `Close()`, `Dispose()`. Входящие cookie из handshake сохраняются в jar, исходящий `Cookie` подставляется автоматически, если не передан в `headers`.

`WebSocketEvent`: `Event` (`open`, `text`, `binary`, `closed`, `error`, `timeout`), `Data`, `Error`, `CloseCode`, `CloseReason`; удобные свойства `IsOpen/IsText/IsError/IsClosed/IsTimeout`.
