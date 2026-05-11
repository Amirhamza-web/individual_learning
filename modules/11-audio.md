# Модуль 11: Audio

**Время:** 6–10 часов
**Цель:** Делать 3D-звук, музыку, атмосферу. Знать MetaSounds и Sound Cues.

## Базовые ноды

- **Sound Wave** — импортированный .wav.
- **Sound Cue** — старый граф аудио-ноды.
- **MetaSound Source** — новое (UE5), мощнее, процедурный синтез.
- **Sound Class** — группа звуков (SFX, Music, VO, UI) с общими настройками.
- **Sound Mix** — ducking/mixing между классами.

**Рекомендация:** для новых проектов — **MetaSounds**.

## Импорт аудио

- Формат **.wav** (16 бит, 44.1 или 48 кГц).
- Drag-drop в Content Browser.
- Sample Rate должен совпадать с проектом (Project Settings → Audio → Sample Rate).

## Проигрывание

В Blueprint:
- **Play Sound 2D** — без позиции, UI-звуки.
- **Play Sound at Location** — 3D-звук в точке.
- **Spawn Sound at Location** — возвращает ref, можно остановить.
- **Spawn Sound Attached** — прикреплён к компоненту (для моторов, шагов).

## Attenuation (затухание)

**Sound Attenuation** asset — кривая громкости от расстояния.

- Inner/Outer Radius.
- Spatial Audio ✅ — 3D позиционирование.
- Air Absorption — далекие звуки теряют высокие частоты.
- Occlusion — препятствия глушат (нужен Ray-trace, чуть дорого).

Применяй к Sound Cue / MetaSound → Details → Attenuation Override.

## Music loops

1. Импортируй трек.
2. Sound Cue: Sound Wave → **Loop** нода → Output. Или в Details Sound Wave → Looping ✅.
3. В Level BP или GameMode → Play Sound 2D.

Для непрерывной музыки при смене уровней — играй из **GameInstance** (живёт между уровнями).

## MetaSounds в двух словах

Создай: ПКМ → **Sounds → MetaSound Source**.

Граф как Blueprint:
- **Wave Player** (проигрывает файл).
- **Oscillator** (генерит тон).
- **Filter** (EQ).
- **Mixer**.
- Inputs/Outputs.

Через Parameters можно менять из Blueprint (например, скорость зависит от speed персонажа).

## Audio Components

- В Character BP → Add **Audio Component** (для шагов).
- Set Sound → Play / Stop.
- Параметр в MetaSound — Set Float Parameter.

## Проиграть при событии анимации

В Animation Notify → **Play Sound** (Standalone notify из палитры). Шаги, удары, звуки снаряжения.

## Reverb

**Audio Volume** — объёмный актор. Внутри применяются настройки **Reverb Effect**. Эхо в пещере, гул в зале.

Создай Reverb Effect asset → привяжи к Audio Volume.

## Sound Classes + Sound Mix

- Группируй звуки по классам: MasterSFX, Music, UI, Dialog.
- В настройках громкости игры → Set Sound Class Volume (из BP).
- Sound Mix позволяет делать ducking (музыка тише, когда говорят).

## Практика

### Упражнение 1: Шаги (1 час)
- Импортируй 4 wav-файла шагов.
- Sound Cue → **Random** нода между ними.
- В анимации бега — Notify → Play Sound at Location (с Attenuation).

### Упражнение 2: Атмосфера леса (1 час)
- Пустой уровень + деревья.
- Ambient Sound с птицами, ветром — Loop.
- Точечные звуки с 3D attenuation — ручей, сова.

### Упражнение 3: Меню (1 час)
- Кнопки — hover и click sounds.
- Фоновая музыка меню (2D).
- При старте игры — fade out музыки, загрузка уровня.

### Упражнение 4: Система музыки (3 часа)
- В GameInstance — текущий трек.
- При смене уровней — crossfade между треками (через Sound Mix).

## Ресурсы

- [MetaSounds Docs](https://docs.unrealengine.com/5.3/en-US/metasounds-in-unreal-engine/)
- [Freesound.org](https://freesound.org/) — бесплатные звуки CC-лицензии.
- [Pixabay Music](https://pixabay.com/music/) — музыка без роялти.
- [ZapSplat](https://www.zapsplat.com/) — звуковые эффекты.

## Следующий шаг
[Модуль 12: VFX / Niagara](./12-vfx-niagara.md)
