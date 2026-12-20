# Armo — рабочие заметки по читу

Place: `87257407887054`, universe `10772237699`. Клиент: Real (MCP), инжект в Roblox.
Основной файл: `%LOCALAPPDATA%\Real\scripts\MCP\bape-armo.luau`, метка live-reload — `bape-armo`.

> **Где живёт скрипт.** В этом workspace папки `Real\scripts\MCP\` нет — только копия
> `%LOCALAPPDATA%\Real\autoexec\war-auto.luau`, другого скрипта. Сам `bape-armo.luau`
> правится в экзекуторе Real, вне workspace. Всё ниже — наблюдения на живом клиенте, не
> воспроизводимые из этой папки. Изменения скрипта в workspace не зеркалируются.

## Что уже проверено вживую

- ESP боксами (Drawing: Square + два Text + HP-бар), тим-чек по команде работает.
- Радар (Drawing Circle/Line/Text), враги красным, тим-чек работает.
- No-recoil: `WeaponCombatConfig.Recoil` зануляется + вотчдог 0.5 с.
- Fast heal: `MedicalConfig.TreatmentCooldown/Duration = 0`, `UsesMinigame = function() return false end`.
- Silent hook устанавливается и переписывает `Direction` в `Fire` (счётчик доходил до 20).
- Меню Rayfield: открывается, держится 685×450 слева по центру, клики ЛКМ/ПКМ его не трогают, RightShift открывает/скрывает.

## Протокол выстрела (декомпил `Workspace.<player>.WeaponCombat`)

1. `ArmoWeaponRemote:FireServer("Fire", { Character, Weapon, Origin, Direction, ZeroingMeters, ImpactSeed, TriggerPressId, FiredAt, FireMode, MuzzleBlocked })`
2. Клиент **сам** симулирует пулю по `Heartbeat` через `BulletBallistics.Step` + `raycastWithPenetration` и шлёт
   `"ShotResolved" { ImpactSeed, HitInstance, HitPosition, HitNormal, HitMaterial, HitSpeed, PenetrationHits, BodyPenetrationHits, RicochetHits }`.
3. Также есть `"ShotRicochet"`, `"CancelReload"`, `"ReloadMarker"`, `"EnemySpotted"`.

## WeaponCombatConfig (`require(ReplicatedStorage.WeaponCombatConfig)`)

`Ballistics.MuzzleVelocity = 2142.857`, `Ballistics.Gravity = 35.036`, `MaxRange = 1800`,
`ServerStepTime = 1/60` (сервер сам считает баллистику), `Damage = 34`, `HeadshotMultiplier = 2`,
`MagazineSize = 30`, `ReloadDuration = 2.45`, `RemoteName = "ArmoWeaponRemote"`, `FriendlyFire = true` (x0.1).

**Важно:** в хуке раньше были захардкожены `BULLET_SPEED = 800`, `GRAVITY = 9.81` — из-за этого на дистанции
вектор уходил ниже головы на 2+ метра. Теперь константы читаются из конфига, наведение итеративное.

## Состояния игрока, которые выглядят как «чит сломал стрельбу»

- `Player:GetAttribute("ArmoAmmoSelections") == []`, `ArmoOwnedWeaponAmmo == []` — магазин не заряжен,
  `AmmoHud` показывает `ReadyCount = "—"`. Стрелять и перезаряжаться физически нечем.
- `ArmoWeaponHolstered = true`, `WeaponInHands = false`, `ArmoWeaponReady = false` — оружие в кобуре.
- `ArmoRestrictedZoneOverlay` видим — игрок в запретной зоне (база), огонь режется.
- `IsRagdoll = true`, `Humanoid.Health = 0`, `UnconsciousPrompt` активен — лежит без сознания,
  поднимают сокомандники, стрелять нельзя. Первый вопрос при жалобе «не стреляет» — проверить это.

## Ловушки Rayfield Gen2 в этом месте

- `settings.toggleKeybind = None` → **каждый клик мыши** дёргает `ToggleHide` (у клика `KeyCode` тоже `None`).
  Стоит `Insert`, основной хоткей `RightShift`.
- `Hide()` тянет `windowCorner.CornerRadius` в `UDim.new(1,0)` — отсюда «пузырь»/пилюля.
- Ручная подмена `hidden`/`size`/`_setContentVisible`/`_fadeSurfaces` даёт видимую, но **пустую тёмную плашку**:
  прозрачность текста и панелей остаётся 1. Восстанавливает только штатный `Show()`.
- Библиотека сама сворачивается примерно через 5 с после старта.
- `ScreenGui`, вложенный в `CoreGui.RobloxGui`, в этом экзекуторе не рендерится: `gethui()` пропатчен на `CoreGui`.
- Любое закрытие окна (крестик, RightShift) помечается как осознанное — скрипт больше не открывает его обратно.

## Открытые вопросы (следующая живая сессия)

1. **Регистрируется ли урон от silent.** Проверять так: встать так, чтобы враг был виден (не за стеной),
   выстрелить очередью, смотреть `Armo.silentShots` и атрибуты здоровья цели (`MedicalHealth_*`).
2. Подмена `ShotResolved` (HitInstance/HitPosition на голову цели) была добавлена и **откачена**:
   после неё пользователь сообщил «один выстрел и всё ломается». Возвращать только с проверкой,
   что клиентский отчёт о попадании сервер не сверяет с `Fire.Direction`.
3. Если `Direction`-подмены недостаточно — вариант: подменять рейкасты клиентской симуляции пули
   (`raycastWithPenetration`/`workspace:Raycast`) в окне ~1 с после `Fire`, чтобы клиент сам честно
   доложил попадание в голову.
4. Проверить fast heal (auto-Treat) на живом ранении.

## Журнал багов, чтобы не повторять

| Симптом | Причина |
|---|---|
| Меню открывается на ЛКМ/ПКМ | `toggleKeybind = None` совпадал с `KeyCode` клика мыши |
| Меню висит на перекрестии | окно центрировалось (AnchorPoint 0.5/0.5, Position 0.5/0.5) |
| Пустая тёмная плашка вместо окна | самодельное раскрытие вместо `Show()`, прозрачности не восстановлены |
| Меню не закрывается | вотчдог каждые 0.5 с вызывал `Show()` |
| «Не могу стрелять/перезаряжаться» | нет патронов (`ArmoAmmoSelections = []`), оружие в кобуре, зона базы, или персонаж без сознания |
| «Один выстрел и всё ломается» | подмена `ShotResolved`: клиенту и серверу уходили противоречивые данные |
