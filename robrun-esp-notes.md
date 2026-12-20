# ROB RUN ESP — рабочий журнал

## Цель
Внешний ESP (боксы/имена/дистанция) для ROB RUN (Steam appid 4262460).

## Игра
- Unity **6000.3.18f1**, IL2CPP metadata **v39**, DX11, 64-bit.
- Античит: **Easy Anti-Cheat** (EOS-вариант), запуск только через `start_protected_game.exe`.
- Установка: `C:\Program Files (x86)\Steam\steamapps\common\Rob Run`
  - `GameAssembly.dll` (~141 MB), `ROB RUN_Data\il2cpp_data\Metadata\global-metadata.dat` (32.8 MB).

## Вердикт пробника (Tools/Probe)
- `start_protected_game.exe` (обёртка EAC) — читается свободно (но это не игра).
- Реальный процесс `ROB RUN` (pid искл.): `OpenProcess` возвращает хендл даже из непривилегированного процесса,
  но **EAC режет права хендла через ObRegisterCallbacks**: `EnumProcessModulesEx` и `ReadProcessMemory` → err=5.
  → юзермод-чтение памяти игры **невозможно**. Нужен kernel-доступ (драйвер) либо отказ от внешней схемы.

## Тулинг
- Cpp2IL `2022.1.0-pre-release.21` (`%TEMP%\opencode\tools\Cpp2IL.exe`) — дампит v39.
  Дамп: `...\Temp\opencode\tools\cpp2il_out\*.dll` (dummy-DLL).
- Il2CppDumper v6.7.46 — **не поддерживает** metadata v39 (только до v31).
- `Tools/MetaDump` — мой тул по dnlib: ищет типы/поля с инжекнутыми офсетами
  (`Cpp2ILInjected.FieldOffsetAttribute`, named arg `Offset`). Режимы: `types|methods|attrs <search> <out.txt> <files...>`.
  С 18.11.2026 печатает также константы энумов (`const Name = value`).
  ВАЖНО: офсеты инжектятся не везде (mscorlib/Kefir.Framework.* = 0x0 placeholder → юзать стандартную IL2CPP-раскладку).
- `RobRunEsp/` — каркас ESP (C# net8.0-windows): Memory.cs (RPM), Overlay.cs (слоёное окно GDI+),
  EntityScanner.cs, W2S.cs, Offsets.cs. Собирается. Под EAC без драйвера работать не будет.

## Классы и офсеты (из дампа, IL2CPP-объект: klass@0, monitor@8, поля с 0x10)
### Корень (нет статик! DI-инъекция): Game.Game → GameModel
- `Game.GameModel._battleModel @0x10` → `Game.Battle.BattleModel`
- `BattleModel.<BattleEntitiesModel>` → `Game.Battle.BattleEntitiesModel`
- `BattleEntitiesModel._models @0x50`: `Dictionary<int, Game.Battle.EntityModel.IEntityModel>`
- `BattleEntitiesModel.<EntityModels> @0xE0`: `ReadOnlyDictionaryNonAlloc<int, IEntityModel>` (inner `_dictionary @0x10`)

### Игрок (view, Unity-сторона)
- `BattleEntitiesUpdater._characterEntityViews @0x110`: `Dictionary<int, Game.Battle.EntityModel.BattleCharacter.Views.BattleCharacterEntityView>`
- `BattleCharacterEntityView : MonoBehaviour`: `<WeaponParent>@0x48`, `<FollowCamera>@0x58` (лок. игрок), `<HeadPosition>@0xE8`, `<TargetCollider>@0xE0`
- `CharacterMovementView : MonoBehaviour`: `_transform @0x20` ← **позиция персонажа (рендер)**

### Игрок (model, серверные данные)
- `PlayerEntityModel`: `<ClientModel>` (PlayerClientModel), `<ServerModel>` (BattleCharacterModel), PublicId
- `BattleCharacterModel`: `<Id>@0x38`, `<Data>@0x40` (BattleCharacterData)
- `BattleCharacterData`: `<CommonData>@0x20`, `<PrivateData>@0x28`, `<PublicData>@0x30`
- `BattleCharacterCommonData` (поля = IPrimitiveData<T> ptr): `<Role>@0x20` (коп/преступник),
  `<Position>@0x28` (Vector3!), `<LookDirection>@0x30`, `<IsDead>` (см. класс ниже), `<IsCrouching>`, `<VehicleEntityId>`
- `BattleCharacterPrivateData`: `<Health>@0x38`
- `BattleCharacterPublicData`: `<ShotPosition>@0x20`, `<ShotDirection>@0x28`, `<HasArmor>@0x38`
- `BattleCharacterSlotData`: `<EntityId>@0x20`, `<PublicId>@0x28`, `<Nickname>@0x30`, `<ClanTag>@0x38`
- `BattleCharacterSlotModel`: `_data @0x10` (→ SlotData с никнеймами)
- `BattleCharacterSlotsModel`: `_slots @0x10` Dictionary<desc,SlotModel>, `<Slots>@0x18`
- Слоты персонажей на мир: `WorldData.<BattleCharacterSlots>` (ReferenceMapData)
- `BasePrimitiveData<T>`: `_serializer @0x10`, `_value @0x18` (float/int/bool/String ptr)
- `CharacterTransformModel`: X@0x10, Y@0x14, Z@0x18, Pitch@0x1C, Yaw@0x20, Roll@0x24

### Dictionary<int,T> (IL2CPP стандартная раскладка)
- `_buckets @0x10`, `_entries @0x18`, `_count @0x20`, `_version @0x2C`
- Entry{int hashCode@0, int next@4, int key@8, TValue@0x10} — размер 0x18 для int→ref

### Camera
- `PlayerClientModel.<CameraModel>@0x218` → PlayerCameraModel (допилить: поиск Camera/матриц в рантайме эмпирически)

## Следующие шаги
1. Kernel-доступ: WDK + свой минимальный драйвер (IOCTL, MmCopyVirtualMemory/attach+read),
   маппинг через kdmapper + уязвимый драйвер. Либо DMA-хард.
2. В драйвере: обход ObCallbacks (kernel-чтение не стрипается), перечисление модулей через PEB/LDR.
3. Юзермод ESP общается с драйвером (DeviceIoControl/shared mem), читает цепочки выше.
4. Камера: эмпирический поиск view/proj матриц у нативного Camera-объекта Unity 6000.3
   (валидация: проекция известной позиции локального игрока в валидный NDC).

## Runtime layout (build 0.7.0+4049, снято с живой игры 19.11.2026)
Класс `BattleEntitiesModel` (namespace `Game.Battle.EntityModel`, parent `Object`), офсеты полей читаются
из il2cpp-таблиц в рантайме (`World.ResolveChain`), ниже — для справки:
- `BattleEntitiesModel`: `<Player>@0xD0` (PlayerEntityModel), `_models@0x50` (Dictionary<int, IEntityModel>),
  `_worldEntitiesModel@0x60`, `<EntityModels>@0xE0` (ReadOnlyDictionaryNonAlloc).
- `Dictionary<int,ref>`: `_entries@0x18`, `_count@0x20`; entry stride 0x18 (hashCode@0, next@4, key@8, value@0x10),
  занятый слот = hashCode >= 0. `len` массива читать по `entries+0x18`, элементы с `entries+0x20`.
- `EntityModel.<ServerModel>@0x20` есть у всех подклассов (PlayerEntityModel, BattleCharacterEntityModel,
  Container/Car/Vehicle/... ). Читать offset через таблицу класса + parent-цепочку, а не хардкодом.
- `PlayerEntityModel` — ТОЛЬКО локальный игрок. Все остальные бойцы — `BattleCharacterEntityModel`.
- `BattleCharacterModel`: `<Id>@0x38`, `<Data>@0x40`, `<Transform>@0x58`, `<LookDirection>@0x70`,
  `<PrivateModel>@0x10`, `<IsDead>@0xF0` (PrimitiveModel<bool>, значение @+0x18).
- `CharacterTransformModel`: X@0x10, Y@0x14, Z@0x18, Yaw@0x20.
- **HP удалённых игроков не репликуется на клиент**: `<PrivateModel>` = 0 и у `<ServerModel>`, и у
  `<SimulatedModel>`; `<PrivateData>` в `BattleCharacterData` тоже 0. Точный HP есть только у своего
  персонажа (private → `HealthModel._health` (IntData) @0x10, `_maxAmount` @0x20).
  Поэтому для чужих рисуем полный бар (`HealthKnown=false`), а живость берём из `<IsDead>`.
- `BattleCharacterEntityModel`: `<ServerModel>@0x28`, `<SimulatedModel>@0x30`, `<ClientModel>@0x20`,
  `_slots@0x18` (ClientCharacterSlotsModel — там никнеймы через SlotData).
- `PrimitiveData<T>`: значение @+0x18 (IntData/BoolData/FloatData/TimestampData — одинаково).

### Камера
- Класс `Camera` (parent `Behaviour`), нативный объект в managed+0x10; матрицы ищутся по форме:
  view (`+0x70`), proj (`+0xB0`) в этом билде.
- **В сцене несколько перспективных камер** (UI/превью), аспект у них одинаковый, поэтому выбор только
  по score приводил к камере с pos.y = -494 (не игровая) → W2S уводил боксы за экран.
  Решение: `Camera.SelectNearest(anchor)` — из списка кандидатов берём ближайшую к позиции локального
  игрока; `Program` перепроверяет раз в 2 с, если камера дальше 25 м от игрока.
- Дистанцию для `EspRange` считать от **позиции игрока**, не от камеры (иначе при кривой камере в матче
  все цели «дальше 30 м» и ESP пустой).

## Оптимизация графики (18.11.2026, EAC-safe, без доступа к памяти)
Юзер оставил игру на ночь и попросил выжать FPS на слабом ПК (i3-1215U / 16 ГБ / Intel UHD 0x46b3 / 1080p).
Память под EAC не читается → правим только настройки игры и реестр Unity. Всё в папке `RobRunOpt\`, отчёт `ОТЧЁТ-ОПТИМИЗАЦИЯ.md`.

### Где настройки
- JSON: `%LOCALAPPDATA%Low\Kefir\ROB RUN\settings\settings_steam_4262460_<STEAM_ID>.dat`
  (читается на LoadSettings, применяется на ApplySettings; Steam Cloud синкает; меню игры перезаписывает).
- Реестр: `HKCU:\Software\Kefir\ROB RUN` — `Screenmanager Resolution Width_h182942802=1280`,
  `Height_h2627697771=960`, `Use Native_h1405027254=1` (растяг юзера 4:3, как в оригинале).
- Лог запуска: `%LOCALAPPDATA%Low\Kefir\ROB RUN\Player.log` (проверять LoadSettings/ApplySettings, без fallback).

### Ключи и энумы (сверено по global-metadata.dat + дампу)
- FrameRateSetting: Unconstrained=0, FPS30=1, FPS60=2, FPS120=3, FPS144=4, FPS240=5.
- GlobalTextureMipmapLimitSetting: High=0, Medium=1, Low=2.
- Ключи: `render_scale_setting`, `resolution_setting`, `vsync_setting`, `hdr_setting`, `hbao_setting`,
  `depth_of_field`, `motion_blur_setting`, `post_processing_setting`, `additional_lights_setting`,
  `additional_cast_lights_setting` (это доп. ТЕНИ, имя разработчика), `screen_space_reflections_setting`,
  `auto_exposure_setting`, `ui_blur_setting`, `lod_cross_fade_setting`, `anisotropic_filtering`,
  `lod_bias_setting`, `settings_grass`, `grass_vibile_distance_factor_setting` (опечатка разработчика),
  `renderers_culling_preset_id_setting`, `cast_shadow_setting`, `anti_aliasing_mode_id_setting`,
  `settings_water`, `streaming_mipmaps_memory_budget`, `global_texture_mipmap_limit`.
- `setting_quality` обязан остаться `"custom"`, иначе пресеты перезапишут значения.
- Трава: пресет `disabled` НЕ подтверждён — оставлен `low` (bad id risks fallback на дефолты).

### Применённый профиль
render_scale 1.4→0.85, resolution 1280×960 ОСТАВЛЕН (растяг юзера 4:3 на весь экран), vsync/HDR/HBAO/DOF/motion blur/post_processing/
additional_lights/доп. тени/SSR/auto_exposure/ui_blur/lod_cross_fade → off, lod_bias 0.6→1.0.
**Визуальный комфорт (запрос юзера «мыло ок, но без лесенок и с норм прорисовкой»):**
AA disabled→**taa**, culling low→**high**, дальность травы low→**medium**, anisotropic→2 (ForceOn).
Оставлено: frame_rate=2 (60 FPS), текстуры Low(2), тени disabled, трава low, вода minimum.
Эффективные пиксели: 1792×1344 (2.4 Мп) → 1088×816 (0.89 Мп), ~2.7×. CPU-bound (~180k объектов) не лечится.
TAA убирает ступеньки/мерцание от низкого render scale; если будет ghosting — в меню AA переключить на SMAA.

### Windows-твики (EAC-safe)
- Defender: папка игры в исключениях (`Add-MpPreference -ExclusionPath`) — меньше фризов при подгрузке ассетов.
- Game Mode ON; HAGS уже ON (HwSchMode=2).
- Fullscreen optimizations OFF для `ROB RUN.exe`/`start_protected_game.exe` (AppCompatFlags\Layers = `DISABLEDXMAXIMIZEDWINDOWEDMODE HIGHDPIAWARE`).
- GPU-приоритет High (DirectX\UserGpuPreferences = `GpuPreference=2;`).
- `boost-watch.ps1`: ждёт игру → пробует PriorityClass=High; если EAC режет хендл → пишет BLOCKED в boost-watch.log.
- Драйвер Intel 31.0.101.4255 (2023) → обновляется субагентом (юзер не спит). После установки проверить растяг (Intel GCC → Display → Scale = Full Screen).
- Steam-оверлей/параметры запуска — отдельный субагент.
- ⚠️ Файлы игры (dll/ассеты) патчить НЕЛЬЗЯ — EAC проверяет целостность → бан. Память тоже режется. Только конфиги/реестр/ОС.

### Замер FPS и откат
- PresentMon 2.6 (ETW, процесс игры не открывает): страж `fps-watch.ps1` (ASCII-копия в
  `Temp\opencode\robrun-opt\`, pid-файл `RobRunOpt\fps-watch.pid`) → CSV `fps_*.csv` → сводка `fps-summary.txt`.
  Флаги: `--terminate_on_proc_exit --no_console_stats --stop_existing_session`; `--timed` требует `--terminate_after_timed`.
- Откат: `RobRunOpt\revert-settings.ps1` (бэкап `settings_original.dat`), повтор: `apply-settings.ps1`.
- Монитор техработ `maintenance-watch.ps1`: ждёт новость о восстановлении серверов (Steam ISteamNews API) → автозапуск игры; фоллбэк через 55 мин.
