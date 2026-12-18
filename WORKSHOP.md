# Steam Workshop Publishing Guide — KMV Modular Series

This document contains ready-to-paste **Steam BBCode** descriptions (trilingual **EN / RU / 简体中文**, verified strictly under Steam's 8,000-byte `k_cchPublishedDocumentDescriptionMax` cap) for the Workshop items in the KMV modular suite, plus the release upload checklist.

---

## 1. KMV Core (Required Engine — ~8.0 MB)

```bbcode
[h1]Install First / Установка / 安装前提[/h1]
[b][EN][/b] Needs [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (0.3.5+)[/url] ([url=https://github.com/BFrizzleFoShizzle/RE_Kenshi]GitHub[/url]) and [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]. Install RE_Kenshi once and enable mods in the launcher: [b]KMV_Vehicles.dll[/b] loads automatically.
[b][RU][/b] Нужны [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (0.3.5+)[/url] и [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]. Установите RE_Kenshi один раз и включите моды в лаунчере — [b]KMV_Vehicles.dll[/b] подхватится сам.
[b][中文][/b] 需要 [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (0.3.5+)[/url] 与 [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]。安装一次 RE_Kenshi 并在启动器勾选即可自动加载。

[hr][/hr]
[h1]ENGLISH — KMV Core (Relic Vehicles Engine)[/h1]
[b]Core C++ engine for Relic Military Vehicles, the first mod adding real drivable ground vehicles, artillery, and flying helicopters to Kenshi.[/b]
Built around surviving Old Empire war machines recovered across the continent. This lightweight (~8 MB) package provides the shared [b]RE_Kenshi[/b] plugin, 3D audio, particle effects, and in-game [b]F8[/b] settings menu needed by [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673][b]Relic Military Vehicles[/b][/url] and [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions & Ruin Relics[/b][/url]. Alone it makes no world edits.
[list]
[*] [b]Ground Physics:[/b] Wheeled steering, neutral tank pivot, slope alignment, amphibious IFV swimming, city obstacle bypass, and NPC yield.
[*] [b]3D Helicopter Flight:[/b] Vertical takeoff, hover, banking turns, altitude control, and landing.
[*] [b]Turrets & Ordnance:[/b] 360° turrets, tank cannons, 30 mm autocannons, ATGMs, Hydra-70 rockets, anti-air SAMs, 24×122 mm MLRS, and 96 m ballistic strikes.
[*] [b]WASD (V) & F8 Menu:[/b] Works with [b]WASDCombatPlugin[/b]; live hotkey rebinding (12 keys), 15 gameplay toggles (Friendly Fire, Fuel, etc.), sound/altitude sliders, and [b]Unstuck Vehicle[/b].
[*] [b]Shared Assets:[/b] 27 particle effects, 18 3D sounds, and automatic addon lookup in Steam Workshop folders.
[/list]
[b]Load Order:[/b] Below vanilla/overhauls ([i]Genesis, UWE, Reactive World[/i]), [b]ABOVE[/b] all KMV vehicle packs.

[hr][/hr]
[h1]РУССКИЙ — KMV Core (Ядро для Relic Military Vehicles)[/h1]
[b]C++ движок для Relic Military Vehicles — первого мода на полноценный управляемый наземный транспорт, артиллерию и летающие вертолёты в Kenshi.[/b]
По задумке это уцелевшая техника Старой Империи, которую фракции и игроки восстанавливают из руин. Ядро (~8 МБ) содержит плагин для [b]RE_Kenshi[/b], 3D-звук, эффекты и меню [b]F8[/b]. Обязательно для [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673][b]Relic Military Vehicles[/b][/url] и [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions & Ruin Relics[/b][/url]; само по себе мир не меняет.
[list]
[*] [b]Наземная физика:[/b] колёсное руление, разворот танков на месте, наклон по рельефу, плавающие БМП, объезд препятствий в городах и уступание дороги NPC.
[*] [b]Полёты вертолётов:[/b] взлёт, зависание, крен в поворотах, регулировка высоты и посадка.
[*] [b]Башни 360° и стрельба:[/b] танковые пушки, 30 мм автопушки, ПТУР, НАР, ЗРК, залпы РСЗО и ОТРК (взрыв 96 м).
[*] [b]WASD (V) и меню F8:[/b] поддержка [b]WASDCombatPlugin[/b]; переназначение 12 клавиш, 15 настроек (огонь по своим, топливо и др.), звук, высота и [b]Unstuck Vehicle[/b].
[*] [b]Общие ресурсы:[/b] 27 эффектов, 18 3D-звуков и автопоиск аддонов KMV.
[/list]
[b]Порядок загрузки:[/b] Ниже ванилы и оверхолов, но [b]ВЫШЕ[/b] всех паков техники KMV.

[hr][/hr]
[h1]简体中文 — KMV Core（旧帝国载具核心引擎）[/h1]
[b]《剑士 (Kenshi)》首个真正可驾驶地面载具、火炮与飞行直升机模组（Relic Military Vehicles）的原生 C++ 引擎。[/b]
基于「旧帝国遗存军用载具」设定，本核心包（约 8 MB）提供 [b]RE_Kenshi[/b] 插件、3D 音效、粒子特效与 [b]F8[/b] 菜单，是 [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673][b]Relic Military Vehicles[/b][/url] 与 [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions[/b][/url] 的必需前置（单独启用不改世界）。
[list]
[*] [b]真实驾驶物理：[/b] 轮式转向、履带原地旋转、地形贴合、两栖渡水、城镇避障与 NPC 避让。
[*] [b]直升机 3D 飞行：[/b] 起降、悬停、倾斜转向与高度调节。
[*] [b]360° 炮塔与弹道：[/b] 主炮、机炮、反坦克导弹、火箭巢、防空导弹、火箭炮与 96 米弹道导弹。
[*] [b]WASD (V) 与 F8 菜单：[/b] 兼容 [b]WASDCombatPlugin[/b]；实时改键、15 项开关、音量/高度及 [b]Unstuck Vehicle[/b] 脱离卡死。
[/list]
[b]加载顺序：[/b] 置于原版/整合包之后，所有 KMV 载具包[b]之上[/b]。

[hr][/hr]
[h2]Links & Full Pack / Ссылки / 链接[/h2]
[list]
[*] [b]1-Click Full Collection:[/b] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3857995025]Relic Military Vehicles (KMV) - Full Pack[/url]
[*] [b]Packs:[/b] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673]Relic Military Vehicles (16 Units)[/url] | [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390]NPC Factions & Ruin Relics[/url]
[*] [b]Mirrors & Bugs:[/b] [url=https://www.nexusmods.com/kenshi/mods/2349]Nexus Mods[/url] | [url=https://github.com/Arturito-Romana/kenshi-military-vehicles]GitHub[/url] | [url=https://boosty.to/pedropistoletto/donate]Boosty (Support)[/url]
[/list]
[i][b]P.S. [EN]:[/b] This is my first mod, so please go easy on it. If you run into a bug, don't rush a bad review — drop a comment here or on GitHub and I'll fix it.[/i]
[i][b]P.S. [RU]:[/b] Не судите строго, это мой первый мод. Если найдёте ошибку — не спешите с плохим отзывом, напишите здесь или на GitHub, я всё поправлю.[/i]
[i][b]P.S. [中文]:[/b] 这是我的第一个模组，请多包涵。遇到 Bug 请别急着差评，留言或去 GitHub 告诉我，我会尽快修复。[/i]
```

---

## 2. Military Vehicles (Player Vehicles — ~218 MB 2K Lite)

```bbcode
[h1]Install First / Установка / 安装前提[/h1]
[b][EN][/b] Needs [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363][b]KMV Core[/b][/url] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (0.3.5+)[/url] ([url=https://github.com/BFrizzleFoShizzle/RE_Kenshi]GitHub[/url]) + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]. Install RE_Kenshi once and enable both mods in the launcher. [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3857995025][b]Subscribe to Full Collection[/b][/url].
[b][RU][/b] Нужны [b]KMV Core[/b] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (0.3.5+)[/url] + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]. Плагин загружается сам после включения в лаунчере.
[b][中文][/b] 需要 [b]KMV Core[/b] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (0.3.5+)[/url] + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]。安装一次 RE_Kenshi 并在启动器勾选即可自动加载。

[hr][/hr]
[h1]ENGLISH — Relic Military Vehicles (16 Drivable Ground & Air Units)[/h1]
[b]First mod adding real drivable ground vehicles, artillery, and flying helicopters to Kenshi.[/b]
A lore-friendly take on surviving Old Empire machinery pulled from forgotten armouries and rebuilt by scavengers and Tech Hunters. Wheels steer, tanks pivot, 360° turrets fire, helicopters fly, and squads ride sheltered inside. Zero vanilla NPC or ruin edits (safe with [i]Genesis, UWE, Reactive World[/i] & mid-save). Add [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions[/b][/url] for faction patrols & ruin relics.
[list]
[*] [b]Recon & Transport:[/b] Jeep (4 seats), Jeep MG (12.7 mm), Troop Truck (20 seats), Cargo Truck (heavy hold).
[*] [b]Armor & Medical:[/b] Amphibious Tracked IFV (30 mm+ATGM), 8x8 IFV, Light Tank (105 mm), Classic Tank (Armour 4), Heavy MBT (125 mm, Armour 5), Medical Carrier (8 stretchers, [b]12x heal[/b]).
[*] [b]Air Defense & Artillery:[/b] 8x8 Mobile SAM, MLRS (24×122 mm), Ballistic Launcher (SRBM, [b]96 m blast[/b]).
[*] [b]Flying Helicopters:[/b] Utility Heli (10 seats, door MGs), Tandem Heavy Heli (18 seats), Strike Heli (twin 30 mm + Hydra-70 + ATGMs).
[/list]
[b]How to get & play:[/b] Buy Keys & Ammo from [b]Relic Vehicle Brokers[/b] in 6 bars ([i]Black Desert City, World's End, Flats Lagoon, Black Scratch, Waystation, Spring[/i]) or craft at [b]Vehicle Assembly Bench[/b]. Right-click a Key outdoors to deploy.
[b]Keys:[/b] [b]F8[/b] Menu/Unstuck | [b]G[/b] Board/Exit | [b]X[/b] Fire | [b]Z[/b] Heli Takeoff/Land | [b]V[/b] WASD | [b]Shift/K[/b] Altitude.

[hr][/hr]
[h1]РУССКИЙ — Relic Military Vehicles (16 единиц техники Старой Империи)[/h1]
[b]Первый мод для Kenshi на полноценный управляемый наземный транспорт, артиллерию и летающие вертолёты.[/b]
Фантазия на тему уцелевшей техники Старой Империи из забытых оружейных. Колёса рулят, танки разворачиваются на месте, башни крутятся на 360°, вертолёты летают, экипаж защищён от погоды. Без правок NPC и руин — совместим с [i]Genesis, UWE, Reactive World[/i] и текущими сохранениями. Для техники NPC и руин ставьте [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions[/b][/url].
[list]
[*] [b]Разведка и транспорт:[/b] Джип (4 места), Джип 12.7 мм, Грузовик 6×6 (20 мест), Грузовой 6×6.
[*] [b]Броня и медицина:[/b] Плавающая БМП (30 мм+ПТУР), БМП 8×8, Лёгкий танк (105 мм), Классический танк (броня 4), ОБТ (125 мм, броня 5), Медтранспортёр (8 носилок, [b]лечение 12×[/b]).
[*] [b]ПВО и артиллерия:[/b] ЗРК 8×8, РСЗО (24×122 мм), ОТРК ([b]взрыв 96 м[/b]).
[*] [b]Вертолёты:[/b] Утилитарный (10 мест), Тяжёлый (18 мест), Ударный (30 мм+НАР+ПТУР).
[/list]
[b]Как получить:[/b] У [b]Relic Vehicle Broker[/b] в барах 6 городов ([i]Чёрная Пустыня, Край Мира, Лагуна Флэтс, Блэк Скрэтч, Дорожная станция, Спринг[/i]) или на [b]Vehicle Assembly Bench[/b]. ПКМ по ключу на земле — развернуть.
[b]Клавиши:[/b] [b]F8[/b] Меню/Unstuck | [b]G[/b] Посадка | [b]X[/b] Огонь | [b]Z[/b] Вертолёт | [b]V[/b] WASD | [b]Shift/K[/b] Высота.

[hr][/hr]
[h1]简体中文 — Relic Military Vehicles（16 种旧帝国可驾驶陆空载具）[/h1]
[b]《剑士 (Kenshi)》首个真正可驾驶地面载具、火炮与飞行直升机模组。[/b]
围绕「旧帝国遗存军用载具」设定，从失落军械库修复的古代战车与飞行器。纯净玩家基础包，零原版 NPC/遗迹改动（兼容 Genesis/UWE/Reactive World，支持中途安装）。搭配 [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390][b]NPC Factions[/b][/url] 可解锁势力装甲与遗迹残骸。
[list]
[*] [b]轻型与运输：[/b] 吉普、12.7mm 机枪吉普、20 座运兵卡车、重型货运卡车。
[*] [b]装甲与医疗：[/b] 两栖履带步战车、8×8 步战车、轻坦、经典坦克、现代主战坦克 (125mm/5级甲)、装甲医疗车（[b]12 倍治疗[/b]）。
[*] [b]防空与炮兵：[/b] 8×8 防空导弹车、24 管火箭炮、弹道导弹车（[b]96 米爆破[/b]）。
[*] [b]3D 直升机：[/b] 通用直升机 (10 座)、重型双旋翼 (18 座)、武装攻击直升机。
[/list]
[b]获取与操作：[/b] 在 6 城酒吧 [b]Relic Vehicle Broker[/b]（黑沙城、世界尽头、平沼湖、黑刮城、驿站、泉镇）买钥匙或制造台生产；室外右键钥匙部署。[b]F8[/b] 菜单 | [b]G[/b] 上下车 | [b]X[/b] 开火 | [b]Z[/b] 起降 | [b]V[/b] WASD | [b]Shift/K[/b] 升降。
[b]Load Order / Порядок / 加载顺序:[/b] Overhauls → [b]KMV Core.mod[/b] → [b]Military Vehicles.mod[/b] → [i]NPC Factions.mod[/i]

[hr][/hr]
[h2]Links & Full Pack / Ссылки / 链接[/h2]
[list]
[*] [b]1-Click Collection:[/b] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3857995025]Relic Military Vehicles (KMV) - Full Pack[/url] | [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363]KMV Core[/url] | [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390]NPC Factions[/url]
[*] [b]Mirrors & Bugs:[/b] [url=https://www.nexusmods.com/kenshi/mods/2349]Nexus Mods[/url] | [url=https://github.com/Arturito-Romana/kenshi-military-vehicles]GitHub[/url] | [url=https://boosty.to/pedropistoletto/donate]Boosty (Support)[/url]
[/list]
[i][b]P.S. [EN]:[/b] This is my first mod, so please go easy on it. Hit a bug? Don't rush a bad review — message me here or on GitHub and I'll fix it.[/i]
[i][b]P.S. [RU]:[/b] Не судите строго, это мой первый мод. Если будут ошибки — не спешите с плохим отзывом, напишите здесь или на GitHub, я всё исправлю.[/i]
[i][b]P.S. [中文]:[/b] 这是我的第一个模组，请多包涵。遇 Bug 请别急着差评，留言或去 GitHub 告诉我，我会尽快修复。[/i]
```

---

## 3. Military Vehicles - NPC Factions (Optional World Addon — ~288 MB)

```bbcode
[h1]Install First / Установка / 安装前提[/h1]
[b][EN][/b] Needs [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363][b]KMV Core[/b][/url] + [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673][b]Relic Military Vehicles[/b][/url] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (0.3.5+)[/url] + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]. [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3857995025][b]Subscribe to Full Collection[/b][/url].
[b][RU][/b] Нужны [b]KMV Core[/b] + [b]Relic Military Vehicles[/b] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (0.3.5+)[/url] + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]. Плагин загружается сам после включения модов в лаунчере.
[b][中文][/b] 需要 [b]KMV Core[/b] + [b]Relic Military Vehicles[/b] + [url=https://www.nexusmods.com/kenshi/mods/847]RE_Kenshi (0.3.5+)[/url] + [url=https://www.microsoft.com/en-us/download/details.aspx?id=26999]VC++ 2010 SP1 (x64)[/url]。

[hr][/hr]
[h1]ENGLISH — NPC Factions & Old Empire Ruin Relics[/h1]
[b]Optional world addon for Relic Military Vehicles: 45 mechanized NPC squads (14 factions), autonomous helicopters, 54 custom 2K faction/relic skins (7 themes), and 11 abandoned Old Empire ruin caches.[/b]
Built to fit Kenshi's faction asymmetry: tech-savvy powers and skeletons field salvaged Old Empire hardware, while anti-tech or tribal factions stay on foot. Zero vanilla town edits — works with [i]Genesis, UWE, Reactive World[/i] and existing saves (no import needed).
[list]
[*] [b]Traders, Hunters & Mercs:[/b] Traders Guild, Slave Traders, Cannibal Hunters, Mercs & Tech Hunters (trucks, MG jeeps, medics, light armor, utility helis).
[*] [b]United Cities:[/b] Patrols & Elite Hunters with IFVs, Classic Tanks, Mobile SAMs & utility helis (no modern MBTs).
[*] [b]Raiders & Rebels:[/b] Reavers, Anti-Slavers, Rebel Swordsmen, Skeleton/Skin Bandits, Floodlands Skeletons & Venge Thrall Masters.
[*] [b]Ashlands — Skeleton Legion:[/b] The [b]ONLY[/b] NPC faction fielding preserved heavy [b]MBTs[/b] & [b]Strike Helicopters[/b]. [i](Holy Nation, Shek, Hives, Nomads & Swampers stay vehicle-free; MLRS/SRBM stay player & ruin-only.)[/i]
[*] [b]11 Ruin Relics & 54 2K Skins:[/b] Buy [i]Old Empire Vehicle Cache Map[/i] (map shops / Brokers), find rusted derelicts across 11 ruins, repair with Skeleton Repair Kits ([b]>= 95%[/b]) and press [b]G[/b] to claim them and restore factory paint. 7 themes: UC, Legion, Tech Hunters, Reavers, [b]Anti-Slavers (metallic steel)[/b], Rebels & weathered Relics.
[/list]

[hr][/hr]
[h1]РУССКИЙ — NPC Factions & Реликты Старой Империи[/h1]
[b]Опциональное расширение для Relic Military Vehicles: 45 отрядов (14 фракций), вертолёты NPC, 54 2K-скина (7 тем) и 11 руин с техникой Старой Империи.[/b]
Фракции распределены по лору Kenshi: технологичные силы и скелеты используют восстановленную технику, фанатики и племена остаются без неё. Без правок городов — совместим с [i]Genesis, UWE, Reactive World[/i], импорт не нужен.
[list]
[*] [b]Торговцы и охотники:[/b] Гильдия торговцев, Работорговцы, Охотники на каннибалов, Наёмники и Охотники за технологиями (грузовики, джипы, медтранспортёры, лёгкая броня, вертолёты).
[*] [b]Союзные Города:[/b] патрули и Элитные охотники с БМП, Классическими танками, ЗРК и вертолётами (без современных ОБТ).
[*] [b]Налётчики и повстанцы:[/b] Разорители, Антирабовладельцы, Повстанцы-мечники, Бандиты-скелеты/шкуродёры, Скелеты Затопленных земель и Венге.
[*] [b]Пепельные Земли — Легион Скелетов:[/b] [b]ЕДИНСТВЕННАЯ[/b] фракция с уцелевшими тяжёлыми [b]ОБТ[/b] и [b]Ударными вертолётами[/b]. [i](Святая Нация, Шеки, Ульи, Кочевники и Болотники без техники; РСЗО/ОТРК только у игрока и в руинах.)[/i]
[*] [b]11 руин и 54 2K-скина (7 тем):[/b] Купите карту [i]Old Empire Vehicle Cache Map[/i], почините ржавый реликт ремкомплектами скелетов ([b]>= 95%[/b]) и нажмите [b]G[/b] — машина станет вашей и вернёт заводской окрас. Темы: UC, Легион, Tech Hunters, Разорители, [b]Антирабовладельцы (сталь)[/b], Повстанцы и ржавые Реликты.
[/list]

[hr][/hr]
[h1]简体中文 — NPC Factions & 旧帝国遗迹载具[/h1]
[b]可选世界扩展：14 势力 45 支装甲/直升机部队、54 款 2K 涂装（7 主题）与 11 处旧帝国废墟残骸。[/b]
贴合剑士世界观分布：科技势力与骨人使用修复的旧帝国载具，圣国、沙克、蜂巢与游牧民保持无载具。零原版城镇改动，兼容 Genesis/UWE/Reactive World，无需导入。
[list]
[*] [b]商队/猎人/佣兵：[/b] 商人行会、奴隶贩子、食人魔猎手、雇佣兵与科技猎人（卡车、机枪吉普、医疗车、轻甲与通用直升机）。
[*] [b]联合城/劫掠者/反抗军：[/b] 联合城配备步战车、经典坦克、防空车与通用直升机；掠夺者、反奴隶主、反抗军与骨人/剥皮土匪配备轻中型载具。
[*] [b]灰烬之地 — 骨人军团：[/b] [b]唯一[/b]装备重型[b]主战坦克[/b]与[b]武装直升机[/b]的 NPC。
[*] [b]11 处遗迹与 7 套 2K 涂装：[/b] 购买 [i]Old Empire Vehicle Cache Map[/i] 寻找遗迹残骸，用骨人修理包修至 [b]>= 95%[/b] 按 [b]G[/b] 认领并恢复原厂涂装（含反奴隶主冷钢涂装）。
[/list]
[b]Load Order / Порядок / 加载顺序:[/b] [b]KMV Core.mod[/b] → [b]Military Vehicles.mod[/b] → [b]Military Vehicles - NPC Factions.mod[/b]

[hr][/hr]
[h2]Links & Full Pack / Ссылки / 链接[/h2]
[list]
[*] [b]1-Click Collection:[/b] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3857995025]Relic Military Vehicles (KMV) - Full Pack[/url] | [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363]KMV Core[/url] | [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673]Relic Military Vehicles[/url]
[*] [b]Mirrors & Bugs:[/b] [url=https://www.nexusmods.com/kenshi/mods/2349]Nexus Mods[/url] | [url=https://github.com/Arturito-Romana/kenshi-military-vehicles]GitHub[/url] | [url=https://boosty.to/pedropistoletto/donate]Boosty (Support)[/url]
[/list]
[i][b]P.S. [EN]:[/b] This is my first mod, so please go easy on it. Hit a bug? Don't rush a bad review — message me here or on GitHub and I'll fix it.[/i]
[i][b]P.S. [RU]:[/b] Не судите строго, это мой первый мод. Если будут ошибки — не спешите с плохим отзывом, напишите здесь или на GitHub, я всё исправлю.[/i]
[i][b]P.S. [中文]:[/b] 这是我的第一个模组，请多包涵。遇 Bug 请别急着差评，留言或去 GitHub 告诉我，我会尽快修复。[/i]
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
