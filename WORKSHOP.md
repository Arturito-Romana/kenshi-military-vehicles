# Steam Workshop Publishing Guide — KMV Modular Series

This document contains ready-to-paste **Steam BBCode** descriptions (trilingual **EN / RU / 简体中文**, verified strictly under Steam's 8,000-byte `k_cchPublishedDocumentDescriptionMax` cap) for the Workshop items in the KMV modular suite, plus the release upload checklist.

---

## 1. KMV Core (Required Engine — ~8.0 MB)

```bbcode
[h1]⚠ REQUIRED / ВАЖНО / 重要提示[/h1]
[b][EN][/b] Requires [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (>= 0.3.5)[/url] ([url=https://github.com/BFrizzleFoShizzle/RE_Kenshi]GitHub[/url]) & [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]! Without [b]RE_Kenshi[/b], [b]KMV_Vehicles.dll[/b] will NOT load and vehicles will not drive, fly, or shoot.
[b][RU][/b] ОБЯЗАТЕЛЬНО установите [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (>= 0.3.5)[/url] и [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]! Без [b]RE_Kenshi[/b] плагин [b]KMV_Vehicles.dll[/b] не запустится.
[b][中文][/b] 必须安装 [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (>= 0.3.5)[/url] 和 [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]！否则原生插件无法加载。

[hr][/hr]
[h1]🇬🇧 ENGLISH — KMV Core (Required Engine)[/h1]
[b]Native C++ engine powering the first true drivable military vehicles, artillery & 3D helicopters mod for Kenshi.[/b]
Not reskinned animals — [b]KMV Core[/b] (~8 MB) provides the shared [b]RE_Kenshi[/b] engine, 3D audio, particles & [b]F8[/b] UI required by [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673][b]Military Vehicles[/b][/url] and [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions[/b][/url] (zero world edits alone).
[list]
[*] [b]True Physics[/b]: Ackermann wheeled steering, tracked neutral pivot, terrain slopes, amphibious IFV swimming, city obstacle avoidance & NPC yield.
[*] [b]3D Helicopter Flight[/b]: Takeoff, hover, banking, cruise, live altitude & landing.
[*] [b]360° Turrets & Ballistics[/b]: Tank shells, 30 mm autocannons, ATGMs, Hydra-70, proximity SAMs, 24×122 mm MLRS & 96 m SRBM blasts.
[*] [b]Direct WASD (V) & F8 Menu[/b]: Native [b]WASDCombatPlugin[/b] support; live hotkey rebind (12 keys), 15 toggles (Friendly Fire, Fuel, etc.), audio/altitude sliders & [b]Unstuck Vehicle[/b].
[*] [b]Shared Assets[/b]: 27 particle effects, 18 3D sounds & automatic Workshop addon discovery.
[/list]
[b]Install & Load Order:[/b] Install [b]RE_Kenshi[/b] once, subscribe & enable mods in Kenshi Launcher — [b]KMV_Vehicles.dll[/b] auto-loads via [b]RE_Kenshi.json[/b] (no manual DLL copy). Load below overhauls, [b]ABOVE[/b] all [i]Military Vehicles[/i] packs.

[hr][/hr]
[h1]🇷🇺 РУССКИЙ — KMV Core (Обязательное ядро)[/h1]
[b]Нативный C++ движок первого полноценного мода на управляемый военный транспорт, артиллерию и 3D-вертолёты для Kenshi.[/b]
Не «животные со скином танка», а настоящий плагин для [b]RE_Kenshi[/b] (~8 МБ): физика, 3D-звуки, эффекты и меню [b]F8[/b]. Обязателен для [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673][b]Military Vehicles[/b][/url] и [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions[/b][/url].
[list]
[*] [b]Реальная физика[/b]: колёсное руление Аккермана, танковый разворот, наклон по рельефу, плавающие БМП, объезд препятствий в городах и уступание дороги NPC.
[*] [b]3D-полёты вертолётов[/b]: взлёт, зависание, крен, высота и посадка.
[*] [b]Башни 360° и баллистика[/b]: пушки, 30 мм автопушки, ПТУР, НАР, ЗРК, залпы РСЗО и ОТРК (взрыв 96 м).
[*] [b]WASD (V) и меню F8[/b]: совместимость с [b]WASDCombatPlugin[/b]; настройка 12 клавиш, 15 тумблеров (огонь по своим, топливо и др.), звук, высота и [b]Unstuck Vehicle[/b].
[*] [b]Общие ресурсы[/b]: 27 эффектов, 18 3D-звуков и автопоиск паков KMV.
[/list]
[b]Установка и порядок:[/b] Установите [b]RE_Kenshi[/b] один раз, подпишитесь и включите моды в лаунчере — [b]KMV_Vehicles.dll[/b] загрузится сам (копировать DLL не нужно). Ставьте ниже оверхолов, но [b]ВЫШЕ[/b] всех паков [i]Military Vehicles[/i].

[hr][/hr]
[h1]🇨🇳 简体中文 — KMV Core（必需核心引擎）[/h1]
[b]《剑士 (Kenshi)》首个真正可驾驶军用载具、重炮与 3D 飞行直升机模组的原生 C++ 引擎。[/b]
绝非动物换皮！本核心包（约 8 MB）基于 [b]RE_Kenshi[/b]，为 [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673][b]Military Vehicles[/b][/url] 与 [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions[/b][/url] 提供底层物理、音效、特效与菜单（单独启用不改世界）。
[list]
[*] [b]真实物理[/b]：轮式转向、履带原地转、地形贴合、两栖渡水、城镇避障与 NPC 避让。
[*] [b]3D 直升机飞行[/b]：起降、悬停、倾斜转向与高度控制。
[*] [b]360° 炮塔与弹道[/b]：主炮、机炮、反坦克导弹、火箭巢、防空导弹、火箭炮与 96 米弹道导弹。
[*] [b]WASD (V) 与 F8 菜单[/b]：兼容 [b]WASDCombatPlugin[/b]；实时改键、15 项开关、音量/高度与 [b]Unstuck Vehicle[/b] 脱离卡死。
[/list]
[b]安装与顺序：[/b] 安装一次 [b]RE_Kenshi[/b] 并在启动器勾选模组即可自动加载 [b]KMV_Vehicles.dll[/b]（无需手动复制）。置于整合包之后，所有 [i]Military Vehicles[/i] 包[b]之上[/b]。

[hr][/hr]
[h2]🔗 KMV Series & Links / Паки и ссылки / 系列与链接[/h2]
[list]
[*] [b]Content Packs:[/b] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673]Military Vehicles (16 Player Units)[/url] | [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390]Military Vehicles - NPC Factions[/url]
[*] [b]GitHub (Releases & Bug Reports):[/b] [url=https://github.com/Arturito-Romana/kenshi-military-vehicles]github.com/Arturito-Romana/kenshi-military-vehicles[/url]
[*] [b]RE_Kenshi:[/b] [url=https://www.nexusmods.com/kenshi/mods/847]Nexus #847[/url] | [url=https://github.com/BFrizzleFoShizzle/RE_Kenshi]GitHub[/url]
[*] [b]Boosty (Support / Поддержать):[/b] [url=https://boosty.to/pedropistoletto/donate]boosty.to/pedropistoletto/donate[/url]
[/list]
[i][b]P.S. [EN]:[/b] First mod — please don't judge harshly! Hit a bug? Don't rush a bad review — message me here or on GitHub and I'll fix it.[/i]
[i][b]P.S. [RU]:[/b] Не судите строго, первый мой мод! Если будут ошибки — не спешите оставлять плохой отзыв, напишите мне здесь или на GitHub, я всё исправлю.[/i]
[i][b]P.S. [中文]:[/b] 这是我的第一个模组，请多包涵！遇 Bug 请别急着差评，留言或去 GitHub 告诉我，我会尽快修复。[/i]
```

---

## 2. Military Vehicles (Player Vehicles — ~218 MB 2K Lite)

```bbcode
[h1]⚠ REQUIRED / ВАЖНО / 重要提示[/h1]
[b][EN][/b] Requires [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363][b]KMV Core[/b][/url] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (>= 0.3.5)[/url] ([url=https://github.com/BFrizzleFoShizzle/RE_Kenshi]GitHub[/url]) + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]! Install RE_Kenshi once & enable mods in Launcher — plugin auto-loads (no manual DLL copy).
[b][RU][/b] Требует [b]KMV Core[/b] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (>= 0.3.5)[/url] + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]! Установите RE_Kenshi один раз и включите моды в лаунчере — плагин загрузится сам.
[b][中文][/b] 需要 [b]KMV Core[/b] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (>= 0.3.5)[/url] + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]！安装 RE_Kenshi 并在启动器启用即可自动加载。

[hr][/hr]
[h1]🇬🇧 ENGLISH — Military Vehicles (16 Drivable Units)[/h1]
[b]The first true drivable military vehicles, artillery & 3D helicopter mod for Kenshi![/b] Clean player base — zero vanilla NPC or ruin edits (safe with [i]Genesis, UWE, Reactive World[/i] & mid-save). Want NPC armored patrols & ruin relics? Add [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions[/b][/url]!
[list]
[*] [b]Light & Transport:[/b] Jeep (4 seats), Jeep MG (12.7 mm), Troop Truck (20 seats), Cargo Truck (heavy hold).
[*] [b]Armor & Medical:[/b] Amphibious Tracked IFV (30 mm+ATGM), 8x8 IFV, Light Tank (105 mm), Classic Tank (Armour 4), MBT (125 mm, Armour 5), Medical Carrier (8 stretchers, [b]12x heal[/b]).
[*] [b]Artillery & SAM:[/b] 8x8 Mobile SAM (anti-air radar), MLRS (24×122 mm salvos), Ballistic Launcher (SRBM, [b]96 m blast[/b]).
[*] [b]3D Aviation:[/b] Utility Heli (10 seats, door MGs), Tandem Heavy Heli (18 seats), Strike Heli (twin 30 mm + Hydra-70 + ATGMs).
[/list]
[b]How to Get & Play:[/b] Buy Keys & Ammo from [b]Relic Vehicle Brokers[/b] in 6 bars ([i]Black Desert City, World's End, Flats Lagoon, Black Scratch, Waystation, Spring[/i]) or craft at [b]Vehicle Assembly Bench[/b]. Right-click a [b]Vehicle Key[/b] outdoors to deploy.
[b]Keys:[/b] [b]F8[/b] Menu/Unstuck | [b]G[/b] Board/Exit | [b]X[/b] Fire | [b]Z[/b] Heli Takeoff/Land | [b]V[/b] WASD Drive | [b]Shift/K[/b] Climb/Descend.

[hr][/hr]
[h1]🇷🇺 РУССКИЙ — Military Vehicles (16 единиц техники)[/h1]
[b]Первый полноценный мод на управляемый военный транспорт, артиллерию и 3D-вертолёты в Kenshi![/b] Чистый пакет для игрока без правок NPC и руин — совместим с [i]Genesis, UWE, Reactive World[/i], можно ставить на текущее сохранение. Хотите технику у NPC и реликты в руинах — ставьте [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions[/b][/url]!
[list]
[*] [b]Разведка и транспорт:[/b] Джип (4 места), Джип с 12.7 мм, Грузовик 6×6 (20 мест), Грузовой 6×6 (большой трюм).
[*] [b]Броня и медицина:[/b] Плавающая БМП (30 мм+ПТУР), БМП 8×8, Лёгкий танк (105 мм), Классический танк (броня 4), ОБТ (125 мм, броня 5), Медтранспортёр (8 носилок, [b]лечение 12×[/b]).
[*] [b]ПВО и артиллерия:[/b] ЗРК 8×8 (радар+ракеты), РСЗО (24×122 мм), ОТРК (баллистическая ракета, [b]взрыв 96 м[/b]).
[*] [b]Авиация:[/b] Утилитарный вертолёт (10 мест), Тяжёлый транспортник (18 мест), Ударный вертолёт (30 мм+НАР+ПТУР).
[/list]
[b]Как получить и управлять:[/b] Покупайте ключи и боеприпасы у [b]Relic Vehicle Broker[/b] в барах 6 городов ([i]Чёрная Пустыня, Край Мира, Лагуна Флэтс, Блэк Скрэтч, Дорожная станция, Спринг[/i]) или крафтите на [b]Vehicle Assembly Bench[/b]. ПКМ по ключу на открытой земле — развернуть.
[b]Клавиши:[/b] [b]F8[/b] Меню/Unstuck | [b]G[/b] Посадка/выход | [b]X[/b] Огонь | [b]Z[/b] Взлёт/посадка | [b]V[/b] WASD | [b]Shift/K[/b] Высота.

[hr][/hr]
[h1]🇨🇳 简体中文 — Military Vehicles（16 种可驾驶载具）[/h1]
[b]《剑士 (Kenshi)》首个真正可驾驶军用载具、火炮与 3D 直升机模组！[/b] 纯净玩家基础包，零原版 NPC/遗迹改动（兼容 Genesis/UWE/Reactive World，支持中途安装）。搭配 [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions[/b][/url] 可解锁势力装甲与遗迹残骸！
[list]
[*] [b]轻型与运输：[/b] 吉普、12.7mm 机枪吉普、20 座运兵卡车、重型货运卡车。
[*] [b]装甲与医疗：[/b] 两栖履带步战车、8×8 步战车、轻坦、经典坦克、现代主战坦克 (125mm/5级甲)、装甲医疗车（[b]12 倍治疗[/b]）。
[*] [b]防空与炮兵：[/b] 8×8 防空导弹车、24 管火箭炮、弹道导弹车（[b]96 米爆破[/b]）。
[*] [b]3D 直升机：[/b] 通用直升机 (10 座)、重型双旋翼 (18 座)、武装攻击直升机。
[/list]
[b]获取与操作：[/b] 在 6 城酒吧 [b]Relic Vehicle Broker[/b]（黑沙城、世界尽头、平沼湖、黑刮城、驿站、泉镇）购买钥匙，或研究并在 [b]Vehicle Assembly Bench[/b] 制造；室外右键钥匙部署。[b]F8[/b] 菜单 | [b]G[/b] 上下车 | [b]X[/b] 开火 | [b]Z[/b] 起降 | [b]V[/b] WASD | [b]Shift/K[/b] 升降。
[b]Load Order / Порядок / 加载顺序:[/b] Vanilla/Overhauls → [b]KMV Core.mod[/b] → [b]Military Vehicles.mod[/b] → [i]NPC Factions.mod[/i]

[hr][/hr]
[h2]🔗 KMV Series & Links / Паки и ссылки / 系列与链接[/h2]
[list]
[*] [b]KMV Packs:[/b] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363]KMV Core (Required)[/url] | [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390]Military Vehicles - NPC Factions (Optional Addon)[/url]
[*] [b]GitHub (Mirror, Docs & Bugs):[/b] [url=https://github.com/Arturito-Romana/kenshi-military-vehicles]github.com/Arturito-Romana/kenshi-military-vehicles[/url]
[*] [b]RE_Kenshi:[/b] [url=https://www.nexusmods.com/kenshi/mods/847]Nexus #847[/url] | [url=https://github.com/BFrizzleFoShizzle/RE_Kenshi]GitHub[/url]
[*] [b]Boosty (Support / Поддержать):[/b] [url=https://boosty.to/pedropistoletto/donate]boosty.to/pedropistoletto/donate[/url]
[/list]
[i][b]P.S. [EN]:[/b] First mod — please don't judge harshly! If you hit bugs, don't rush a bad review; message me here or on GitHub and I'll fix it.[/i]
[i][b]P.S. [RU]:[/b] Не судите строго, первый мой мод! Если будут ошибки — не спешите оставлять плохой отзыв, напишите мне здесь или на GitHub, я всё исправлю.[/i]
[i][b]P.S. [中文]:[/b] 这是我的第一个模组，请多包涵！遇 Bug 请别急着差评，留言或去 GitHub 告诉我，我会尽快修复。[/i]
```

---

## 3. Military Vehicles - NPC Factions (Optional World Addon — ~288 MB)

```bbcode
[h1]⚠ REQUIRED / ВАЖНО / 重要提示[/h1]
[b][EN][/b] Requires [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363][b]KMV Core[/b][/url] + [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673][b]Military Vehicles[/b][/url] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (>= 0.3.5)[/url] ([url=https://github.com/BFrizzleFoShizzle/RE_Kenshi]GitHub[/url]) + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]! Install RE_Kenshi once & enable mods in Launcher — plugin auto-loads.
[b][RU][/b] Требует [b]KMV Core[/b] + [b]Military Vehicles[/b] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (>= 0.3.5)[/url] + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]! Установите RE_Kenshi и включите моды в лаунчере — плагин загрузится сам.
[b][中文][/b] 需要 [b]KMV Core[/b] + [b]Military Vehicles[/b] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (>= 0.3.5)[/url] + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]！安装 RE_Kenshi 并在启动器启用即可自动加载。

[hr][/hr]
[h1]🇬🇧 ENGLISH — NPC Factions & Ruin Relics[/h1]
[b]Optional world expansion: 45 mechanized NPC squads (14 factions), autonomous helicopters, 54 custom 2K skins (7 themes) & 11 salvageable ruin caches.[/b] Zero vanilla town edits — safe with [i]Genesis, UWE, Reactive World[/i] & mid-save (no import needed).
[list]
[*] [b]Traders, Hunters & Mercs:[/b] Traders Guild, Slave Traders, Cannibal Hunters, Mercs & Tech Hunters (trucks, MG jeeps, medics, light armor & utility helis).
[*] [b]United Cities:[/b] Patrols & Elite Hunters with IFVs, Classic Tanks, Mobile SAMs & utility helis (no modern MBTs).
[*] [b]Raiders & Rebels:[/b] Reavers, Anti-Slavers, Rebel Swordsmen, Skeleton/Skin Bandits, Floodlands Skeletons & Venge Thrall Masters.
[*] [b]Ashlands — Skeleton Legion:[/b] The [b]ONLY[/b] faction fielding heavy [b]MBTs[/b] & [b]Strike Helicopters[/b]! [i](Holy Nation, Shek, Hives, Nomads & Swampers stay vehicle-free; MLRS/SRBM stay player & ruin-only.)[/i]
[*] [b]11 Ruin Relics & 54 2K Skins:[/b] Buy [i]Old Empire Vehicle Cache Map[/i] (map shops / Brokers), find 3-tier derelicts, repair with Skeleton Repair Kits ([b]>= 95%[/b]) & press [b]G[/b] to claim and restore factory paint! 7 themes: UC, Legion, Tech Hunters, Reavers, [b]Anti-Slavers (metallic steel)[/b], Rebels & rusted Relics.
[/list]

[hr][/hr]
[h1]🇷🇺 РУССКИЙ — NPC Factions & Ruin Relics[/h1]
[b]Расширение мира: 45 механизированных отрядов (14 фракций), автономные вертолёты NPC, 54 2K-скина (7 тем) и 11 руин с реликтами.[/b] Ноль правок ванильных городов — совместимо с [i]Genesis, UWE, Reactive World[/i], работает без импорта сохранения.
[list]
[*] [b]Торговцы и охотники:[/b] Гильдия торговцев, Работорговцы, Охотники на каннибалов, Наёмники и Охотники за технологиями (грузовики, джипы, медтранспортёры, лёгкая броня, вертолёты).
[*] [b]Союзные Города:[/b] патрули и Элитные охотники с БМП, Классическими танками, ЗРК и вертолётами (без современных ОБТ).
[*] [b]Налётчики и повстанцы:[/b] Разорители, Антирабовладельцы, Повстанцы-мечники, Бандиты-скелеты/шкуродёры, Скелеты Затопленных земель и Венге.
[*] [b]Пепельные Земли — Легион Скелетов:[/b] [b]ЕДИНСТВЕННАЯ[/b] фракция с современными [b]ОБТ[/b] и [b]Ударными вертолётами[/b]! [i](Святая Нация, Шеки, Ульи, Кочевники и Болотники без техники; РСЗО/ОТРК только у игрока и в руинах.)[/i]
[*] [b]11 руин и 54 2K-скина (7 тем):[/b] Купите карту [i]Old Empire Vehicle Cache Map[/i], найдите реликт, почините ремкомплектами скелетов ([b]>= 95%[/b]) и нажмите [b]G[/b] — машина перейдёт к вам и восстановит заводской окрас! Темы: UC, Легион, Tech Hunters, Разорители, [b]Антирабовладельцы (холодная сталь)[/b], Повстанцы и ржавые Реликты.
[/list]

[hr][/hr]
[h1]🇨🇳 简体中文 — NPC Factions & Ruin Relics（势力装甲与遗迹）[/h1]
[b]可选世界扩展：14 势力 45 支装甲/直升机部队、54 款 2K 涂装（7 主题）与 11 处动态遗迹残骸！[/b] 零原版城镇改动，兼容 Genesis/UWE/Reactive World，无需导入。
[list]
[*] [b]商队/猎人/佣兵：[/b] 商人行会、奴隶贩子、食人魔猎手、雇佣兵与科技猎人（卡车、机枪吉普、医疗车、轻甲与通用直升机）。
[*] [b]联合城/劫掠者/反抗军：[/b] 联合城配备步战车、经典坦克、防空车与通用直升机；掠夺者、反奴隶主、反抗军与骨人/剥皮土匪配备轻中型载具。
[*] [b]灰烬之地 — 骨人军团：[/b] [b]唯一[/b]装备现代[b]主战坦克[/b]与[b]武装直升机[/b]的 NPC！（圣国、沙克、蜂巢与游牧民保持无载具。）
[*] [b]11 处遗迹与 7 套 2K 涂装：[/b] 购买 [i]Old Empire Vehicle Cache Map[/i] 寻找遗迹载具，用骨人修理包修至 [b]>= 95%[/b] 按 [b]G[/b] 认领并恢复原厂漆！含全新[b]反奴隶主冷钢涂装[/b]。
[/list]
[b]Load Order / Порядок / 加载顺序:[/b] [b]KMV Core.mod[/b] → [b]Military Vehicles.mod[/b] → [b]Military Vehicles - NPC Factions.mod[/b]

[hr][/hr]
[h2]🔗 KMV Series & Links / Паки и ссылки / 系列与链接[/h2]
[list]
[*] [b]Required Mods:[/b] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363]KMV Core[/url] | [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673]Military Vehicles (16 Player Units)[/url]
[*] [b]GitHub (Mirror, Docs & Bugs):[/b] [url=https://github.com/Arturito-Romana/kenshi-military-vehicles]github.com/Arturito-Romana/kenshi-military-vehicles[/url]
[*] [b]RE_Kenshi:[/b] [url=https://www.nexusmods.com/kenshi/mods/847]Nexus #847[/url] | [url=https://github.com/BFrizzleFoShizzle/RE_Kenshi]GitHub[/url]
[*] [b]Boosty (Support / Поддержать):[/b] [url=https://boosty.to/pedropistoletto/donate]boosty.to/pedropistoletto/donate[/url]
[/list]
[i][b]P.S. [EN]:[/b] First mod — please don't judge harshly! If you hit bugs, don't rush a bad review; message me here or on GitHub and I'll fix it.[/i]
[i][b]P.S. [RU]:[/b] Не судите строго, первый мой мод! Если будут ошибки — не спешите оставлять плохой отзыв, напишите мне здесь или на GitHub, я всё исправлю.[/i]
[i][b]P.S. [中文]:[/b] 这是我的第一个模组，请多包涵！遇 Bug 请别急着差评，留言或去 GitHub 告诉我，我会尽快修复。[/i]
```

---

## 4. KMV - Modern Armory (Standalone Addon — <0.1 MB)

```bbcode
[h1]KMV — Modern Armory (Standalone)[/h1]
[b]Infantry anti-tank weaponry for both players and NPC factions — works standalone with [i]KMV Core[/i] alone, or alongside [i]Military Vehicles[/i]![/b]

[b]Requires: [i]KMV Core[/i] ONLY[/b] (does [b]not[/b] require downloading the vehicle pack).

[hr][/hr]
[h2]🚀 Contents[/h2]
[list]
[*] [b]Relic AT Launcher & Relic AT Rockets[/b]: Heavy Old Empire shoulder-fired anti-tank weapon capable of defeating Armour Class 5 composite MBTs (Penetration 6, 350 direct vehicle damage, explosive blast impact).
[*] [b]Shops & Ancient Ruins[/b]: Sold at [i]Scraphouse[/i] (Black Desert City), high-tier crossbow/adventure shops (Black Scratch, Flats Lagoon, World's End), and found in ancient ruin tech stock.
[*] [b]13 Elite & Scout NPC Loadouts[/b]: Rare spawns among Tech Hunters, Watchbots, Upgraded Watchbots, Legion Scouts, Sniperbots, Skeleton Drifters, Noble/Elite Hunters, Reaver Blooded, Anti-Slaver Jonins, Samurai Captains, and Mercenary Captains.
[*] [b]Data-Driven [code]KMV_Weapons.ini[/code][/b]: Automatically discovered by [i]KMV Core[/i], allowing clean customization without recompiling the plugin.
[/list]
```

---

## 5. Steam Workshop Upload Checklist

Stage a clean 2K Lite release folder outside Kenshi first:
```powershell
python tools/build_mod.py --release --stage "release/workshop"
```
This outputs 4 verified Workshop folders inside `release/workshop/mods/` (automatically excluding `Military Vehicles - Sandbox Test`), alongside `< 1 MB` JPEG preview images in `release/workshop/covers/`.

Upload in **exact dependency order** using Kenshi's mod uploader (`kenshi_x64.exe` Launcher / Workshop Upload Tool or `steamcmd` / FCS):
1. **`KMV Core`** (`release/workshop/mods/KMV Core/`)
   - Cover image: `release/workshop/covers/cover_kmv_core.jpg` (< 1 MB)
   - Required Items: *None* (note `RE_Kenshi` in description)
   - Published Steam Workshop ID: **`3856917363`** (https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363)
2. **`Military Vehicles`** (`release/workshop/mods/Military Vehicles/`)
   - Cover image: `release/workshop/covers/cover_military_vehicles.jpg` (< 1 MB)
   - Gallery images (`release/workshop/gallery/military_vehicles/`, all 1920×1080 < 1 MB):
     - `01_fleet_catalog_4x4.jpg` (complete 16-unit catalog — also copied at `release/workshop/covers/showcase_fleet_4x4.jpg`)
     - `02_armor_firepower.jpg` (combined-arms armor, 125 mm smoothbore, 30 mm autocannons, ATGM, F8 menu)
     - `03_aviation_air_defense.jpg` (3D helicopter flight, 18-seat heavy lift, gunship arsenal, 8×8 Mobile SAM)
     - `04_artillery_ballistic.jpg` (animated hydraulic SRBM & 24×122 mm MLRS dusk strike)
     - `05_logistics_medic_keys.jpg` (12× Medical Carrier, logistics trucks, medevac heli, real 3D inventory Key & Ammo icons)
   - Required Items: Link **`KMV Core`**
   - Published Steam Workshop ID: **`3856921673`** (https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673)
3. **`Military Vehicles - NPC Factions`** (`release/workshop/mods/Military Vehicles - NPC Factions/`)
   - Cover image: `release/workshop/covers/cover_npc_factions.jpg` (< 1 MB)
   - Gallery images (`release/workshop/gallery/npc_factions/`, all 1920×1080 < 1 MB):
     - `01_faction_liveries_2k.jpg` (all 7 custom 2K faction & relic livery themes + pack summary)
     - `02_ashlands_skeleton_legion.jpg` (endgame Skeleton Legion MBTs, Mobile SAM & Strike Gunship in the Ashlands)
     - `03_ruin_relics_restoration.jpg` (split-screen before/after: corroded Ruin Relic → repaired >= 95% & claimed factory paint restoration)
     - `04_great_desert_warfare.jpg` (living-world United Cities convoy clash vs Anti-Slavers & Reavers)
   - Required Items: Link **`KMV Core`** AND **`Military Vehicles`**
   - Published Steam Workshop ID: **`3856925390`** (https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390)
4. **`KMV - Modern Armory`** (`release/workshop/mods/KMV - Modern Armory/`)
   - Cover image: `release/workshop/covers/cover_modern_armory.jpg` (< 1 MB)
   - Required Items: Link **`KMV Core`** ONLY (do **not** require `Military Vehicles`)
