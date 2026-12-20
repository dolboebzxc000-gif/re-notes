# HANDOFF: ESP-радар для Standoff 2 (mod-клиент standfade 0.19.1)

Документ для продолжения разработки другой ИИ/разработчиком. Всё написано по состоянию на текущий момент.

## 1. Что за проект (что просил юзер)

Внешний ESP (MVP = радар-оверлей) для мод-клиента Standoff 2 «standfade 0.19.1» (пакет `com.b3bl1.standfade`) на телефоне юзера, пока он играет. Радар должен показывать точки игроков, цвет по команде, дистанцию. Потом (не MVP): боксы, W2S, здоровье.

Юзер: общается на русском, неформально, торопит («доделывай»). Играет в момент разработки — не дёргать телефон лишними запросами. Серверные баны не волнуют (пиратка/мод), байпас античита уже сделан ранее (не в рамках этой задачи).

## 2. Архитектура

- **Сканер** `sf2scan2` — рутовый бинарь (статический aarch64-musl, чистый C, pthreads), читает память игры через `/proc/<pid>/mem` (pread), сам ничего не инжектит. Поднимает TCP-сервер `127.0.0.1:27015`.
- **Оверлей** `sf2radar.apk` — чистый Java, `TYPE_APPLICATION_OVERLAY` + `NOT_TOUCHABLE`, рисует радар (круг радиус 40 м, внизу по центру экрана, точки цветом по тимe + дистанции). Сам подключается к сканеру и переподключается каждые 0.5 с. Центр радара = isLocal игрок.
- **Протокол** `SF2E`: `u32 LE magic 0x45324653 ('SF2E')`, `u32 count`, записи по 16 байт: `f32 x, f32 y, f32 z, u8 team, u8 isLocal, u8 pad, u8 pad`. Сканер шлёт пакет каждые 100 мс.

## 3. Файлы (точные пути)

На ПК (Windows):
- `%TEMP%\opencode\esp\scanner\scanner.c` — исходник сканера (АКТУАЛЬНЕЕ ЧЕМ БИНАРЬ НА ТЕЛЕФОНЕ — см. п.6).
- `%TEMP%\opencode\esp\scanner\sf2scan2` — собранный бинарь (отстаёт от scanner.c на последнюю правку).
- `%TEMP%\opencode\esp\overlay\` — оверлей: `AndroidManifest.xml`, `java\com\example\sf2radar\{MainActivity,RadarService,RadarView}.java`.
- `%TEMP%\opencode\esp\build_overlay.ps1` — сборка APK (aapt2 link --manifest, javac, d8, zipalign, apksigner, dex докидывается python-zipfile). Работает.
- `%TEMP%\opencode\esp\out\sf2radar.apk` — установлен на телефон.
- `%TEMP%\opencode\esp\runscan.sh`, `killsf.sh`, `diag.sh`, `rss.sh` — скрипты для телефона (push в `/data/local/tmp/`).
- `%TEMP%\opencode\zig\zig-windows-x86_64-0.11.0\zig.exe` — компилятор.
- `%TEMP%\opencode\asdk\` — Android SDK (build-tools\34.0.0, platforms\android-34\android.jar), debug.keystore создан.
- Дампы для RE (в репо не входят): `standfade-dump\dump.cs` (оффсеты полей) и `standfade-dump\il2cpp.h` (layout Il2CppClass v24.5).
- `%TEMP%\opencode\standfade\lib\arm64-v8a\libunity.so` — распакованная либа Unity (RE трансформов уже снят, см. п.5).

На телефоне:
- `/data/local/tmp/sf2scan2` — сканер (chmod 755).
- `/data/local/tmp/runscan.sh` — запуск: pkill sf2scan → rm scan.log → `nohup sf2scan2 >/data/local/tmp/scan.log 2>&1 &` (пид автодетектится).
- `/data/local/tmp/killsf.sh` — прибить все sf2scan2.
- `/data/local/tmp/scan.log` — лог сканера: `adb shell "su -c cat /data/local/tmp/scan.log"`.

## 4. Устройство/среда

- OnePlus 10 Pro NE2213, Android 14, KernelSU root (context u:r:ku:s0 → у adb-шелла рут без запросов).
- Игра: `com.b3bl1.standfade` v0.19.1. **ВАЖНО: процессов игры обычно ДВА** — реальная игра ~160 потоков, заглушка ~1 поток. Сканер выбирает по числу потоков (`count_threads`, берёт максимум). Не брать «больший пид»!
- **PowerShell ломает вложенные `$(...)` и кавычки в adb shell** — всегда пушить .sh-скрипт и запускать `su -c sh /data/local/tmp/xxx.sh`.

## 5. Ключевые RE-факты (проверены)

### IL2CPP / классы
- Метаданные у мода НЕСТАНДАРТНЫЕ: `global-metadata.dat` маппится из `/storage/emulated/0/Android/data/com.b3bl1.standfade/files/il2cpp/Metadata/` (всего ~1.5 МБ — формат лоадера мода). Стандартный хедер (sanity `0xFAB11BAF` + version 24) в памяти НЕ найден → метадата-путь (typeDefinitions и пр.) мёртв.
- Строки имён классов в памяти есть (по 9 копий «PlayerController» и т.д.), но единственные ссылки на них — записи по 0x50 байт в расшифрованном блобе мода (строка-указатель, длина, индексы) — НЕ Il2CppClass. Указатели name внутри реальных Il2CppClass зашифрованы/скремблированы → **поиск классов по именам — тупик, не повторять**.
- Il2CppClass v24.5 layout (из il2cpp.h): image@0x00, gc_desc@0x08, name@0x10, namespaze@0x18, byval_arg@0x20 (16B), this_arg@0x30, element_class@0x40, castClass@0x48, declaringType@0x50, parent@0x58, generic_class@0x60, typeDefinition@0x68, interopData@0x70, klass@0x78, fields@0x80, interfaceOffsets@0xB0, **static_fields@0xB8**, rgctx_data@0xC0, typeHierarchy@0xC8, **instance_size@0xF4**, **static_fields_size@0x104**.

### Рабочий способ находить игроков (реализован, БЕЗ метадаты)
Паттерн-скан кучи по layout `PlayerController` (dump.cs, TypeDefIndex 10877, line 544109; имена полей обфусцированы):
- `PC+0x30 BipedMap, +0x38 BipedMap, +0x40 GameObject, +0x48 bool, +0x49 Team(byte!), +0x4C float, +0x50 AimController, +0x58 WeaponryController, +0x60 MecanimController, +0x68 MovementController, +0x70 ArmsAnimationController, +0x78 PlayerHitController, +0x80 PlayerOcclusionController, +0x88 NetworkController, +0x90 ArmsLodGroup, +0x98 BipedMap, +0xA0 bool, +0xA4 float, +0xA8 PlayerSoundController, +0xB0 PlayerMainCamera, +0xB8 PlayerFPSCamera, +0xC0 PlayerMarkerTrigger, +0xC8 Transform`.
- Статик: `MaxCtHealth@0x8, MaxCtArmor@0xC, MaxTrHealth@0x10, MaxTrArmor@0x14` (int).
- **Team enum: None=0, Tr=1, Ct=2, Spectator=3** (byte @PC+0x49). В катке реальные игроки — 1/2, зрители/мусор — 3/0.
- Скан: 8-байт шаг по rw-регионам; фильтры: `b[0x48]∈{0,1}`, `b[0x49]∈{1,2,3}`, `*(o)` и qwords @0x50/0x58/0x60/0x68/0x70/0x78/0x88 — «указатели» (0x7000000000..0x8000000000, выравнены на 8). Пост-валидация: `*(klass+0xF4)` (instance_size) ∈ [0x30,0x4000]; цепочка `PC+0x68→MC`, `MC+0xB8→managed Transform`, `Transform+0x10→native`. Гистограмма по klass → `cls_pc`/`cls_mc` голосованием (≥3 голоса, побеждает максимум, **перекрепляется каждый раунд** — залипание уже убрано в исходнике).
- `PlayerManager : LazySingleton<PlayerManager>` (dump.cs line 544798, TypeDefIndex 10881): `+0x20 Dictionary<int,PC>, +0x28 HashSet<PC>, +0x68 PC backing, +0x70 PC backing`. Ищется так: скан кучи на qword == адрес PC-инстанса (до 4 игл), база = ref−0x68 / ref−0x70; валидация: PC в ОБОИХ 0x68 и 0x70, НЕ PC в 0x78/0x80 (отсекает массивы), указатели-словари @0x20/@0x28. isLocal = (obj == `*(pm+0x68)`); `*(pm+0x70)` логируется как «pm.alt» — эмпирически выяснить, кто из них локальный.

### Transform (Unity 2019.4, снято из libunity.so)
- managed `Transform` → native: `m_CachedPtr @+0x10`.
- native Transform → TransformData: оффсет `tf_off` НЕИЗВЕСТЕН ЗАРАНЕЕ, автодетект `detect_tf_off()`: перебор off 0x08..0x78 step 8, голосование ≥2 игроков: `*(nat+off)` = ptr на TransformData; `TD+0x38` = иерархия ctx; `TD+0x40` = индекс ноды u32; `ctx+0x18` = массив нод (stride 0x30: pos f32×3 @0x00, quat @0x10, scale @0x20); `ctx+0x20` = массив родителей i32; санити: позиция в пределах (|x|,|z| ≤ 10000, y ∈ [-2000,5000]), parent idx < idx.
- Мировая позиция: `compose_pos()` — идти по цепочке родителей от ноды к корню, компоновать кватернионы/позиции корень→лист (qmul/qrot реализованы).

## 6. ТЕКУЩЕЕ СОСТОЯНИЕ (критично!)

**Бинарь на телефоне ОТСТАЁТ от scanner.c**: последняя правка (снято залипание cls_pc — теперь класс перекрепляется по победителю голосования каждый раунд + печатает isize/name класса) ВНЕСЕНА В ИСХОДНИК, НО НЕ СОБРАНА/НЕ ЗАДЕПЛОЕНА.

Последний живой лог (старый бинарь, юзер в катке):
- `scan: 20 players` — тима 1/2/3, игроки НАХОДЯТСЯ ✓
- `cls_mc = 7c4ae53d40 (8 votes)` ✓
- `cls_pc = 7b13ba4f80 (2 votes)` — залип на мусор (в новом коде исправлено)
- `tf_off` НЕ определён, позиции все 0.0 — радар молчит.

## 7. Что делать дальше (по порядку)

1. **Пересобрать и задеплоить**: `zig cc -target aarch64-linux-musl -static -O2 -o ...\scanner\sf2scan2 ...\scanner\scanner.c` → `adb push` → `/data/local/tmp/sf2scan2` → `su -c sh /data/local/tmp/killsf.sh` → `su -c /data/local/tmp/runscan.sh` → попросить юзера зайти в катку → смотреть scan.log. Ожидание: `cls_pc = ... (N votes, isize ...)` с большим N, затем `tf_off = 0x..`, затем ненулевые `pos=`, оверлей рисует точки.
2. **Если tf_off так и не находится** — дебажить `detect_tf_off()`: печатать лучший оффсет и голоса; проверить на одном РЕАЛЬНОМ игроке цепочку `MC+0xB8 → Transform+0x10 → native`, продампить нативную структуру (0x80 байт) и найти TransformData глазами. Возможно tf_off > 0x78 — расширить диапазон. Возможно m_CachedPtr не 0x10 (проверить RE libunity.so).
3. **Если позиции есть, но кривые** — проверить порядок кватернионов/композицию родителей в compose_pos (ось Y вверх/вниз).
4. **isLocal/PM** — по логу `pm.alt` и позициям понять, какое из полей PM (0x68/0x70) локальный игрок; радар центруется по isLocal.
5. **Дальше (по запросу юзера)**: подстройка позиции/размера радара, потом боксы/W2S (камера: `PlayerMainCamera@0xB0`, искать матрицу view-projection), здоровье (`PlayerHitController@0x78` + статики MaxHealth/MaxArmor), alive-статус.
6. **Робастность**: перезапуск игры → пид меняется (автодетект уже есть, сканер перезапускать runscan.sh); оверлей сам переподключается.

## 8. Быстрая шпаргалка команд

```powershell
# сборка сканера
& "$env:TEMP\opencode\zig\zig-windows-x86_64-0.11.0\zig.exe" cc -target aarch64-linux-musl -static -O2 -o "$env:TEMP\opencode\esp\scanner\sf2scan2" "$env:TEMP\opencode\esp\scanner\scanner.c"
adb push "$env:TEMP\opencode\esp\scanner\sf2scan2" /data/local/tmp/sf2scan2
adb shell "chmod 755 /data/local/tmp/sf2scan2"
# перезапуск сканера
adb shell "su -c sh /data/local/tmp/killsf.sh"
adb shell "su -c /data/local/tmp/runscan.sh"
# лог
adb shell "su -c cat /data/local/tmp/scan.log"
# пересборка/установка оверлея
powershell -File "$env:TEMP\opencode\esp\build_overlay.ps1"
adb install -r "$env:TEMP\opencode\esp\out\sf2radar.apk"
```

Грабли: «bind failed: Address in use» = старый sf2scan2 жив (killsf.sh); «open mem failed» = пид умер (перезапуск runscan.sh, автодетект); strings/ref-проходы по всей памяти идут ~30-60 с — норм; rw-регионов ~950-960 (~4.5 ГБ).

## 9. История попыток (чтобы не повторять)

1. Поиск классов по строкам имён → референсы → валидация как Il2CppClass (name@0x10): кандидаты — мусор (освобождённые чанки). Провал ×3 (с разными оффсетами).
2. Включение file-backed регионов в скан + правильный layout v24.5 — не помогло: референсы оказались записями расшифрованной метадаты мода (0x50-стриды), не классами.
3. Поиск хедера метадаты по сигнатуре 0xFAB11BAF+24 — не найден (мод вырезал/патчит хедер, мапит свой файл 1.5 МБ).
4. **Рабочее решение (текущее)**: паттерн-скан инстансов PlayerController по layout + голосование по klass + PlayerManager по ссылкам + автодетект tf_off + композиция трансформов. Метадата и имена классов вообще не нужны.
