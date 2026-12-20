# Технический отчёт: архитектура игры (universe 1390601379, place 11979315221)

Дата: 2026-11-14. Метод: пассивный анализ через Real MCP (декомпиляция клиентских скриптов, обход дерева DataModel, статический ревью). **Никакие изменения в игре не производились** (без хуков, без вызовов ремоутов, без записи свойств).

---

## 1. Общие сведения

- **Кодовая база**: 5785 клиентских скриптов, ~20 МБ декомпилированных исходников, 0 ошибок декомпиляции.
- **Фреймворк**: собственный модульный лоадер **Eden** (клоун `Initialize`/`Priority` хуки) + **Rewire HotReloader** (обёртки модулей для хот-релоада) + **Rodux** (Redux на Luau).
- **Алиасы модулей**: `Client.Source` (254 системы), `Shared.Source` (233+), `Shared.Vendor` (48+), `Packages` (React/Roact, Cmdr, Charm, Iris, FastCast, Maid, Signal, DataStream…).
- Название по MarketplaceService: «Начинающие» (вероятно, фейковое/служебное отображение; описание пустое).

## 2. Точка входа и жизненный цикл клиента

```
ReplicatedFirst.ClientLoader
  ├─ StarterGuiHandlerClient.init()
  ├─ Server_.CurrentServerType.fetchCloudServerType()   -- тип сервера из облака
  ├─ RoduxStore.init()
  ├─ DataHandlerClient.init()
  ├─ CursorHandlerClient.init()
  └─ Eden:InitModules()                                 -- грузит ВСЕ модули Client+Shared
```
Eden-конфиг алиасов: Client→`ReplicatedStorage.Client.Source`, Server→`ServerStorage.Server.Source` (сервер не виден), Shared→`ReplicatedStorage.Shared.Source`, Vendor→`Shared.Vendor`, Packages→`ReplicatedStorage.Packages`. Модули опрашиваются на хуки `Initialize` и `Priority` — типовой паттерн систем: `function v1.Start(deps) ... Network:BindEvents({...}) end`.

PlayerScripts почти пуст (только стандартные PlayerModule/RbxCharacterSounds) — вся игровая логика клиента живёт в ReplicatedStorage.

## 3. Карта клиентских систем (254 системы Client.Source)

**Ядро/State**: State (StateHandlerClient, ClientDataStore, ClientSessionStore), Rodux (+DebugMenu), Data (DataHandlerClient + RS-middleware/reducers), EnvironmentCommunication.

**Движение**: Movement (WalkSpeedHandlerClient — клиент сам управляет WalkSpeed; 262 ссылки по системам), Air, Crouch, Slide, SlideCrouch, Parkour, Climb, Dash, Charge, DashActionCooldown, SpeedBoost, SuperJump, FlashStep, Fly, Noclip (игровые механики/итемы), Teleport, Trampoline, LaunchPad, Trampoline, Jump.

**Бой**: Weapon, Melee, Ranged (AK47/BFG50/Crossbow/Flamethrower/…), Viewmodel, Hitbox, Damage (+UI), Parry/ParryShield, Knockback, Stun, Charge, Throwable, KillEffect, GloryKill, FinisherAura, Finish, Downed/DownedActions, SelfBleedOut, SelfRevive, Revive, LimbDismemberment, Blood, SelfReset, LimitedLives, Nemesis, Killfeed, KillIcons, KillStreak, Skills, StatusEffect.

**Игроки/социальное**: Player, PlayerProfile, Character, CharacterAura, Chat/ChatTag/ChatTips/GlobalChat, Clan, Party, Friends/FriendBoost, SocialRewards, VoiceChat, Trading?? (TradeDown/TradeUp — апгрейды предметов), PlayerView, Spectator.

**Экономика/монетизация**: Currency (+Convert), CurrencyContract, Case (кейсы), ItemShop, Cosmetic, Bundle, Gamepass, Monetization, Purchase/PurchasePrompt, PremiumRewards, BattlePass, DailyReward/DailySpins/DailyStreak/DailyQuest/Quests, LimitedOffer, Gift, Donation, Refund, Codes, Perks, Enchant.

**UI**: UI (UIHandlerClient), InGameHud, AlertFrame, Notification(s), ToastNotification, MainMenu* (ScreenGui-шаблоны в _UITemplates), Loadout, MatchEnd, Loading, Transitions, Crosshair/SniperScope, Roact-компоненты повсеместно.

**Серверные типы**: Server_ (CurrentServerType, ServerTypes, RbxServerTypes), ServerList, Matchmaking, Round, Gamemode, RankedHub/RankedShop, Leaderboards, BossBar, Disasters, Weather, Events + Winter2024/2025Event.

**Разное**: AntiCheat (клиентский: только уведомления + AntiFling), Analytics, DebugMenu/DebugGraph/Fps (дев-тулзы), Cmdr (админ-консоль, RemoteFunction `CmdrFunction` в ReplicatedStorage), AFK, Camera/Shake/FOV/Freecam, VFX/VisualEffects/ForgeVFX, Sound/Music, Weather, Map, Loot/Inventory/Item.

## 4. Коммуникационный слой

- **`Shared.Vendor.Network`** — NetLayer-обёртка (аналог Knit Network): `Network:FireServer(name, ...)`, `Network:InvokeServer(name, ...)`, `Network:BindEvents({name = handler})`.
- Ремоуты создаются **динамически и без имён**: `ReplicatedStorage.Communication.Functions` (138 RemoteFunction) и `Communication.Events` (220 RemoteEvent) — все дети с пустым `Name`. Соответствие имя→инстанс хранится внутри модуля Network (порядковая индексация). Следствие: сторона «какой ремоут что делает» восстанавливается только из кода (`remote-spy`/`find-remote-callers`).
- **DataStream** (`Packages.DataStream`) — репликация таблиц Rodux-сторов: ремоуты создаются в `ReplicatedStorage._TABLE_REPLICATION_REMOTES` с атрибутом `StreamTarget` (по ключу `Function/Event` + имя потока).
- **EndpointRateLimiter** (`Shared.Vendor`) — общий rate-limiter per-player/per-endpoint (используется, например, в EmoteHandlerClient; почти наверняка и на сервере).

## 5. State management

- На каждого игрока два Rodux-стора: **DataStore** (persistent: валюта, инвентарь, кейсы, б passes…) и **SessionStore** (матчевое: киллы, статы, состояния).
- Начальное состояние: `Network:InvokeServer("GetInitialPlayerDataRoduxStoreState", player)` и `…SessionData…`, затем инкрементальная репликация через `StateHandlerClient.setupReplication(store, type, player)` + DataStream.
- Каждый домен (Damage, Currency, AntiCheat, Ranged…) поставляет `ReducerInfo` — расшаренные редьюсеры и сервера, и клиента (единый код в Shared.Source).

## 6. Боевой пайплайн (важнейшая находка)

**Ranged (стрелковое)** — `RangedWeaponClient`:
- Клиент сам кастит снаряд (FastCast `_mainCaster`), сам собирает попадания: на каждый выстрел `u652[shotId] = { {humanoid, position}, … }`.
- На сервер уходит: `Network:FireServer("RangedFire", Key, origin, directions[shotId], positions[shotId], shotIds, hitResults, cameraCFrame, ServerTimeNow, chargeValue)` — **клиент сам репортит, в кого попал**.
- Спред/отдача считаются на клиенте (`_realProjectileMaxSpread`, first-shot accuracy).

**Melee (ближний бой)** — `MeleeWeaponClient`/`ToolClient`:
- Клиент: `MeleeSwing(key, swingType)` → локальный hitbox-скан (`_humanoidsAlreadyHit`, `_slashHitDetectionStage`) → на каждое попадание `MeleeDamage(Key, part, containerName, position, ?, lookVector, unit, normal, tick() - lastSlashTick)`; финишер — `MeleeFinish(key, part, containerName, position, ?, normal, stage, unit)`; парирование — `Parry`/`CancelParry`.
- То есть **hit detection полностью клиент-авторитетный**; сервер получает репорт. Наличие серверной валидации (rate/геометрия/дистанция) из клиента не видно — это определяет, насколько пайплайн эксплуатируем.

**Экономика урона** (`DamageConstants`): XP/кредиты за килл 100/50, за хедшот 10/5, за коллат 10/5; ассист ≥25% урона; килл-каунт при ≥66%.

## 7. Античит

- **Серверный** (не виден): наказания — `kill`, `loadCharacter` («Respawned by anti-cheat»), `deployLockout` («Connection unstable»), `rectified` («Rectified by anti-cheat») — клиент только показывает уведомления (`AntiCheatNotificationClient` через `CreateAntiCheatNotification`).
- **Клиентский AntiFling**: обнаруживает «летящие» рядом персонажи (angular ≥250 или linear ≥125 studs/s) и временно ставит им `CollisionGroup = charactersNoCollide`, потом восстанавливает.
- **Rodux-редьюсер `AntiCheatReducerInfo`**: счётчики `disabledCounts[id]` — анти-чит можно выборочно отключать по id (реплицируемое состояние). Вместе с `DamageUtil.getShouldReward` (награды отключаются на платных (`rbxType == paid`) серверах и publicTesting) это указывает: на платных серверах часть проверок/наград меняется сервером.

## 8. Потенциальные ошибки в логике (статический ревью, read-only)

Оценки: 🔴 архитектурный риск, 🟡 вероятный баг, ⚪ мелочь/спорно.

1. 🔴 **Клиент-авторитетный урон**: `RangedFire`/`MeleeDamage`/`MeleeFinish` отправляют результаты попаданий (кто/куда/нормаль/тайминг) с клиента. Если сервер не дублирует проверку (rate swing/payload timing/дистанция/валидность humanoid), это прямая дыра. Серверный код недоступен — статус неизвестен, но сам паттерн уязвим по построению.
2. 🔴 **Клиент сам управляет своим WalkSpeed** (`WalkSpeedHandlerClient`) — сервер обязан отдельно валидировать скорость; иначе speed-эксплойт тривиален (наказание «Respawned by anti-cheat» намекает, что проверка есть, но пороги неизвестны).
3. 🟡 **Network (клиентский watchdog InvokeServer)**: если колбэк-корутина висит (не завершается и не умирает), цикл `while not finished … wait(0.5)` на клиенте крутится вечно — зависший `InvokeServer` без таймаута. Может подвешивать UI-флоу.
4. 🟡 **AntiFling пороги**: `linear ≥ 125 studs/s` у ЛЮБОГО соседа глушит коллизии персонажа против вас. Легитимные механики (SpeedBoost/Charge/Dash) с пиком скорости ≥125 дадут ложное «проваливание сквозь игроков». Threshold подбирался эмпирически — потенциальные фолс-позитивы.
5. 🟡 **MeleeDamage timing от клиента**: серверу уходит `tick() - lastSlashTick` — клиент контролирует значение полностью; сервер не может проверить достоверность (только консистентность с rate-лимитами).
6. ⚪ **AntiFling утечка состояния**: если noCollide применён, а персонаж-«летун» удаляется до restore, `savedCollisionGroups` остаётся висеть до своего cleanup — практических последствий нет (Restore проверяет `IsDescendantOf(game)`), но state не чистится сразу.
7. ⚪ **Формат-строки `"%*"`** в декомпилированном коде — НЕ баг: это артефакт рантайм-обфускации (ср. `Shared.Vendor.HardenConstants` — `map`/`keyMap`), строки декодируются в рантайме.
8. ⚪ **Безымянные ремоуты**: порядок/имя→функция держится в памяти модуля Network; сессионная хрупкость отсутствует (имена константны), но реверс и отладка усложнены — осознанный трейд-офф против спайеров.

Что **не** нашлось: leaderstats-паттерна (нет), клиентского бан-листа, клиентских кулдаунов боевых действий кроме UI (`ActionCooldown` — только компоненты отображения Dash/Parry кулдаунов).

## 9. Что не исследовано / ограничения отчёта

- Серверная часть (`ServerStorage.Server.Source`) не видна из клиента — все «если сервер не валидирует…» требуют серверного подтверждения (недоступно).
- Оценки не проверялись динамически (по ТЗ — ничего не менять: ремоуты не дёргались, свойства не писались, хуки не ставились).
- Осмотр ~10% систем детально, остальное — по дереву и grep-контексту.
