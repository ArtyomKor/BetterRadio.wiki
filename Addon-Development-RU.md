# Создание аддонов

**Русский** | [English](Addon-Development)

Аддон — обычный MSCLoader-мод, который ссылается на `BetterRadio.dll` и регистрирует свою станцию или модуль через `BetterRadio.Api`.

## 1. Создание проекта

### Через VSIX-шаблон (рекомендуется)

Установи [VSIX-шаблон](VSIX-Template-RU), выбери **Create a new project → BetterRadio Addon**, укажи папки игр и путь к `BetterRadio.dll` в мастере.

## 2. Минимальная станция

Рекомендуемый базовый класс — `TrackListStation`: возвращайте пачки треков, а BetterRadio сам занимается очередью, прогревом, случайным стартом, продолжением и единым списком очереди/истории в окне.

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
        // Для ограниченного зацикленного плейлиста:
        // batch.IsPlaylist = true;
        // batch.PlaylistComplete = true; // в последнем батче
        return batch;
    }
}
```

Регистрация в моде:

```csharp
private void Mod_OnLoad()
{
    BetterRadioApi.RegisterStation(new MyStation());
}
```

Для собственного аудиотракта или ручного управления очередью наследуйте `RadioStation` напрямую и реализуйте `Start(StationContext)` / `Stop()` через `context.Audio.StartUrlQueue()` / `EnqueueTrack(...)` (или PCM-приёмник). Мастер VSIX умеет генерировать оба варианта.

## 3. Модуль с настройками

`IRadioStationModule` позволяет зарегистрировать несколько станций и добавить секцию в настройки BetterRadio:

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

## 4. Аудио

- **Список треков (рекомендуется)**: наследуйте `TrackListStation` и реализуйте `FetchTracks(int maxTracks)`, возвращая `TrackBatch` до 5 треков `ITrack`/`StationTrack`. BetterRadio сам занимается URL-очередью, прогревом, пропуском и фоновым дозапросом треков, когда они заканчиваются. Для ограниченного плейлиста задайте `batch.IsPlaylist = true` (и `PlaylistComplete = true` в последнем батче): ядро соберёт все треки, закэширует их в ОЗУ, перемешает и будет зацикливать до остановки станции. Для удалённого управления (синхронизация в стиле Ynison) используйте `Session` (`TrackListSession`): очередь/история и состояние воспроизведения, пауза/громкость, переход через `PlayIndex`/`PlayTrack` или принятие внешней очереди через `ReplaceQueue`; переопределите `OnTrackChanged` для реакции на смену трека.
- **Игровое окно**: переопределите `RadioStation.BuildWindowUi(StationWindowPanel panel)`, чтобы добавить свои элементы (чарты, плейлисты, настройки) в общее окно BetterRadio (F8). Используйте `panel.AddHeader/AddText/AddSeparator/AddButton/AddSmallButton/AddTextField/AddToggle/BeginHorizontal/EndHorizontal/AddFlexibleSpace/AddSpace/BeginScrollView/EndScrollView`; ядро само рисует текущий трек, кнопки управления и единый список очереди/истории для `TrackListStation`. Задайте `HasCustomWindowContent = true`, если вашей секции нужно дополнительное место, или `ShowInWindow = false`, чтобы скрыть вкладку станции, оставив её доступной на радио.
- **URL-очередь напрямую**: `StartUrlQueue()` + `EnqueueTrack(StationTrack)` — BetterRadio сам скачивает и декодирует MP3/AAC/M4A/OGG/FLAC. Подходит для своей логики воспроизведения.
- **PCM-приёмник**: `StartPcmSink()` + `WritePcm(float[])` — если вы генерируете звук сами (44.1 кГц, стерео, float).
- `GetPendingTrackCount()` возвращает число треков в очереди.
- `PrefetchTrack(StationTrack)` / `Http.Prefetch(url[, maxBytes[, headers]])` заранее скачивают начало следующих треков. `TrackListStation.WarmUp()` уже сам фоново прогревает/догружает пачки; переопределяйте `RadioStation.WarmUp()` только для своей подготовки.

## 5. Сеть, JSON и WebSocket

- `BetterRadio.Api.Http` — HTTP-запросы (`Get/Post/PostForm/Request`, `WaitCallback` для OAuth-callback, `Prefetch` для прогрева треков).
- `BetterRadio.Api.CookieJar` — хранилище cookie, автоматически используемое `Http`; сохраняется/загружается через `Save(path)` / `Load(path)`.
- `BetterRadio.Api.Json` — парсер/сериализатор JSON.
- `BetterRadio.Api.WebSocketConnection` — WebSocket-клиент: `Connect`, `Send`, `Poll`, `Close` (также подставляет сохранённые cookie в handshake).

## 6. Публикация

- Распространяй только DLL своего аддона.
- `BetterRadio.dll` пользователь устанавливает отдельно.
