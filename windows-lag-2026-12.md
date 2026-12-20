# Почему лагала винда и что сделано (01.12.2026)

Машина: ASUS Vivobook X1502ZA, i3-1215U (6C/8T), 16 ГБ, Intel UHD, NVMe Micron 2400,
Windows 11 Pro 26200, BIOS X1502ZA.315 (2023-09-20).

## Главная причина: процессор зажат по базовой частоте

Замер под нагрузкой (6 потоков, ~60 % CPU):

```
freq=1050 MHz  %max=33        (P-ядра 1200, E-ядра 900 - ровно база)
Журнал System, источник Kernel-Processor-Power, Event ID 37:
  "Скорость процессора ... ограничена системным встроенным ПО."
  327 событий, начиная с 17.10.2026, каждый день по 3-21 штуку.
```

Турбо нет вообще: i3-1215U должен бустить до 4.4 ГГц, работает на 1.05 ГГц.
Это не Windows и не драйвер - частоту держит прошивка (EC/BIOS).

Почему прошивка это делает: ACPI-батарея возвращает мусор -

```
Win32_Battery:            Name=ASUS Battery, DesignVoltage=0, EstimatedChargeRemaining=<пусто>
root\wmi BatteryStatus:   RemainingCapacity=0, Voltage=0, Charging=False, Discharging=True, PowerOnline=True
root\wmi BatteryFullChargedCapacity: 0
powercfg /batteryreport -> ошибка 0x422 (нет ни одного устройства класса батареи с данными)
```

То есть ноут стоит на зарядке, но батарея рапортует 0 мАч / 0 В и "разряжается".
ASUS-прошивка в таком состоянии снимает турбо и держит частоту по низу, чтобы не
выхватить питание из адаптера. Отсюда фризы во всей системе и в Roblox.

Что с этим делать (по порядку):

1. Батарея: проверить в BIOS/MyASUS, видит ли она её; передёрнуть шлейф батареи;
   если банка вылетела - заменить. Это единственный настоящий фикс частоты.
2. BIOS: на X1502ZA есть версии новее 315; обновить (и после - сброс EC:
   выключить, вынуть зарядку, зажать кнопку питания на 30-40 с).
3. Пока не сделано - ничего в Windows турбо не вернёт: PROCTHROTTLEMAX=100 %,
   PERFBOOSTMODE=2 (aggressive) уже стоят, точка питания "Высокая производительность" активна.

## Вторая причина: жирный UMDF-хост жёг ядро

WUDFHost.exe (PID 1628) накрутил 3367 секунд CPU за 3 часа uptime - это ~90 % одного
ядра постоянно. В нём жил Intel IPF (`ipf_umdf2.dll`, драйвер `ipf_cpu.inf` от Intel
Graphics Software 26.32, поставленного 19.11.2026 - в тот же день два багчека 0x50).
Служба `ipfsvc` остановлена и переведена в Disabled, хост убит, спин не вернулся.

## Третья причина: паразитные драйверы эмуляторов и антивирус

- `MuMuPlayer Virtual Display Adapter` (ROOT\DISPLAY\0000) - виртуальный дисплей (IDD).
  Дёргает композицию DWM и даёт рывки на старом Intel-драйвере. Отключён (CM_PROB_DISABLED).
- Драйверы BlueStacks (`BlueStacksDrv`, `BlueStacksDrv_nxt`) и MuMu (`MuMuNxSup`) были в Auto,
  переведены в demand. Автозапуск `BlueStacksServices.exe` убран из HKCU\...\Run
  (строка сохранена: `%LOCALAPPDATA%\Programs\bluestacks-services\BlueStacksServices.exe --hidden`).
- MsMpEng жрал 60-90 % ядра в моменте. В исключения добавлен каталог воркспейса.
  Roblox/Bloxstrap уже были в исключениях.

## Четвёртая: MPO выключен (нужен ребут)

`HKLM\SOFTWARE\Microsoft\Windows\Dwm\OverlayTestMode = 5` - классический фикс рывков
и мигания на Intel iGPU. Применяется после перезагрузки.

## Что осталось на потом

- Драйвер Intel UHD - 31.0.101.4255 от 16.03.2023, а Intel Graphics Software стоит 26.32.
  Пакет лёг криво (драйвер не обновился, IPF поставился). Ставить драйвер 32.x и/или
  снести Intel Graphics Software.
- В памяти висело 15 процессов DeepAI Code (~3.5 ГБ). На 16 ГБ с Roblox это лишнее.

## Откат

```
sc.exe config ipfsvc start= auto ; sc.exe start ipfsvc
Enable-PnpDevice -InstanceId "ROOT\DISPLAY\0000" -Confirm:$false
sc.exe config BlueStacksDrv start= auto ; sc.exe config BlueStacksDrv_nxt start= auto
sc.exe config MuMuNxSup start= system
Remove-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\Dwm' -Name OverlayTestMode
```

## Дополнение 03:40 — таймерные ключи BCD (новое) и добитый UMDF-хост

В BCD стояли **`useplatformtick Yes` + `disabledynamictick Yes`** — принудительный HPET
вместо TSC-deadline и отключённый динамический тик. Это ровно те два ключа, что дают
`Kernel-Power 508 (система ограничена периодическим тактом)` и `HAL 17` в журнале и
добавляют DPC-дёрганье на ровном месте. Сняты:

```
bcdedit /deletevalue {current} useplatformtick
bcdedit /deletevalue {current} disabledynamictick
```

Применяется после перезагрузки. Обратно включать не надо — дефолт Windows на этом CPU быстрее.

Ещё по мелочи:

- `WUDFHost.exe` с Intel IPF (`ipf_umdf2.dll`, устройство `PCI\VEN_8086&DEV_461D...`)
  снова накрутил 14% ядра после повторного включения устройства — убит, `ipfsvc` опять
  `Disabled`. Отключить само устройство из ОС нельзя: `pnputil` отвечает
  `Cannot disable critical system device`, `Disable-PnpDevice` — `Не поддерживается`.
  Значит после ребута хост может подняться снова: если увидишь WUDFHost в диспетчере
  с ровным процентом — гасить его руками, лечится только сносом Intel Graphics Software/IPF.
- `Bloxstrap.exe` в трее держал 8% ядра на ровном месте — убит, при запуске Roblox поднимется сам.
- Счётчики производительности: английские имена объектов в этой сборке вырезаны
  (`Get-Counter '\Processor Information...'` -> «объекты не найдены», русское имя — «счётчик не найден»),
  хотя `Win32_PerfFormattedData_Counters_ProcessorInformation` отдаёт нормальные числа.
  На тормоза не влияет, но `lodctr /R` + `winmgmt /resyncperf` прогнаны — не помогло.

Итог по частоте не изменился: `ProcessorFrequency=1050`, `PercentProcessorPerformance=33`
под 70% нагрузкой. Все софтовые ручки (PROCTHROTTLEMAX=100, `PERFBOOSTPOL=100`,
`PERFBOOSTMODE=2`, EPP=0, план «Высокая производительность») стоят на максимум —
частоту держит прошивка. Пока батарея рапортует 0 В / 0 мАч, турбо не вернётся:
холодный сброс EC, шлейф батареи, BIOS новее 315.