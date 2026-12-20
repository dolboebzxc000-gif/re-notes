# DummyWar Alpha 0.0.5 Hotfix1 — разведка

Путь: папка `DummyWar Alpha 0.0.5 Hotfix1` на рабочем столе
Разработчик: Smilling Snaill Studios. Подпись exe: нет. Это ранний прототип (EULA прямо говорит
"early prototype, not a finished or fully playable game").

## Движок и сборка

- Unity **2022.3.22f1**, бандл `data.unity3d` = `UnityFS 5.x.x` (481 МБ, все сцены и ассеты внутри).
- Скриптинг: **Mono** (`MonoBleedingEdge\EmbedRuntime\mono-2.0-bdwgc.dll`), не IL2CPP.
- `DummyWar_Data\Managed\Assembly-CSharp.dll` — 1.66 МБ, читается без обфускации.
- Managed всего 9.4 МБ, зависимости обычные Unity-модули + `SteamAudioUnity`.
- Плагины только аудио/GPU: `phonon.dll`, `TrueAudioNext.dll`, `audioplugin_phonon.dll`, `libonigwrap.dll`, `GPUUtilities.dll`.

## Анти-чит

**Нет.** Ни драйверов, ни сервисов, ни `EasyAntiCheat`/`BattlEye` в exe, `UnityPlayer.dll` или
`Assembly-CSharp.dll`, ни папок защиты, ни подписи. Игры по сети тоже нет: в Assembly-CSharp
нет ни одного сетевого типа (ни Photon, ни Mirror, ни Netcode, ни сокетов, ни UnityWebRequest).
Всё офлайн, единственный внешний контакт — кнопка Discord и ссылка на DonationAlerts.
Локальные строки `EasyAntiCheat` в сканах — ложные совпадения подстроки.

## Что это за игра

Одиночная военная песочница/симулятор боя отрядов. Режимы (`GameMode`): **Battle, Capture, Sandbox**.
Игрок управляет одним солдатом, остальные — боты (`CombatBrain`), две команды воюют сами.

Есть встроенный **редактор сценариев** (`SandboxEditor`): расстановка солдат/техники/объектов,
команды (`team`, `playerTeam`), росписи (`Rosters`, `TeamRoster`), фракции и униформы (`Factions`,
`UniformCatalog`), брифинг, цель, правило победы (`WinRule`), undo/clipboard, сохранение миссий.
`GameSettings` содержит `NameTags` — штатные никнеймы над головами уже есть.

## Системы (по типам Assembly-CSharp)

- **Бой/ИИ**: `BattleDirector`, `CombatBrain` (зрение `SightRange`/`FieldOfView`, слух, реакция,
  точность, очереди, подавление), `CombatNavMesh`, `CaptureMode`/`CapturePoint` (тикеты, волны).
- **Медицина/урон**: `FleshDamage`, `Physiology`, `Anatomy`, `HitZone`, `WoundBleeding`,
  `BodyRegion` (голова, грудь, таз, плечо, предплечье, кисть, бедро, голень, стопа),
  `Organ` (мозг, сердце, лёгкие, печень, кишечник, аорта, кость...),
  `DeathCause` (Brain, BloodLoss, Hypoxia, Trauma), кровь (`BloodField`, `BloodSheets`, `BloodTracePool`).
- **Оружие**: `WeaponCatalog`, `CarriedRifle`, `BeltFeed`, `Ballistics`, `ScopeDope`, прицелы
  (`Iron`, `Reflex`, `Scope`), `GrenadeCatalog`, `RocketPack`.
- **Техника**: `Vehicle`, `Motorpool`, `Btr`, `M113`, `Buggy`, `QuadBike`, `VehicleNav`.
- **Дроны**: `AirDrone` → `FpvDrone`, `BomberDrone`; камеры `DroneView`, `HelmetCam`.

## Полезное для инструментария

- `CombatBrain.All` — **статический список всех солдат** (и своих, и чужих). ESP/аим не нужен скан памяти:
  достаточно перебрать список.
- `CombatBrain.Team` — `int`, номер команды. `BattleDirector.TeamKills[]` — счёт по командам.
- `BattleDirector.Possessed` — управляемый солдат, `Selected` — выбранный.
- `CombatBrain.Input` (`PlayerInput` struct): `Move`, `AimPoint`, `Fire`, `Aim`, `Reload`, `Jump`,
  `Crouch`, `Prone`, `Weapon` и т.д. — готовый канал инъекции ввода, если понадобится.
- Отладочные поля остались в билде: `BattleDirector.TestAim/TestFire/TestRest/TestUse/TestBrake/
  TestTurn/TestMove`, `SandboxEditor.TestMouse`.
- Камера: `BattleDirector.view` (`UnityEngine.Camera`), плюс `camYaw/camPitch/aimBlend`.

## Вывод

Читерить тут нечего «обходить»: защиты нет, сетевой игры нет, противники — боты.
Любой ESP/аим/тренер делается в процессе игры (BepInEx/Harmony или Mono-инъекция) без драйвера
и без сканов памяти. Ценность — потрогать механику и, при желании, собрать тренер/ESP для песочницы.