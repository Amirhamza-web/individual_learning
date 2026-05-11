# Модуль 12: VFX с Niagara

**Время:** 8–12 часов
**Цель:** Делать визуальные эффекты: огонь, дым, искры, магию, снег.

## Что такое Niagara

**Niagara** — система частиц UE. Заменила старый Cascade. Очень мощная, много нод.

## Иерархия

- **Niagara Emitter** — источник частиц с набором модулей.
- **Niagara System** — набор из нескольких эмиттеров (например, огонь = пламя + дым + искры + свечение).
- **Niagara Module** — отдельный эффект внутри эмиттера (Spawn, Initialize, Update, Render).

## Создание

Content Browser → ПКМ → **FX → Niagara System → From Selected Emitters** (или пустая).

Или воспользуйся шаблонами: **Basic Fire**, **Explosion**, **Dust** и т.д. — хороший старт.

## Редактор Niagara System

Вкладки:
- **Timeline** сверху — эмиттеры как дорожки.
- **Selected Emitter** — модули выбранного эмиттера.
- **System Overview** — все эмиттеры разом.
- **Parameters** — глобальные параметры.
- **Preview** — предпросмотр справа.

## Модули эмиттера (порядок выполнения)

1. **Emitter Spawn** — один раз при старте.
2. **Emitter Update** — каждый кадр эмиттера.
3. **Particle Spawn** — при рождении частицы.
4. **Particle Update** — каждый кадр для каждой живой частицы.
5. **Render** — как рисуется (Sprite, Mesh, Ribbon).

## Основные модули

- **Spawn Rate** — сколько частиц в секунду.
- **Spawn Burst Instantaneous** — N частиц разом.
- **Initialize Particle** — масса, жизнь, размер, цвет, позиция.
- **Add Velocity / Acceleration** — движение.
- **Gravity** — сила тяжести.
- **Scale Color / Scale Sprite Size over Life** — кривые изменения.
- **Collision** — сталкиваются ли (дорого).
- **Sprite Renderer / Mesh Renderer / Ribbon Renderer** — тип визуала.

## Пример: искры

1. Пустой Niagara System → Add Empty Emitter.
2. **Spawn Burst**: 30 частиц.
3. **Initialize Particle**: Lifetime 0.5–1.0, Sprite Size 5.
4. **Add Velocity**: Random In Cone (угол 45°, speed 400).
5. **Gravity** -980 Z.
6. **Sprite Renderer**: Material = простой Additive material со светящейся точкой.
7. Цвет — оранжевый → исчезает (Scale Color over Life).

## Пример: дым

1. Sprite emitter.
2. Spawn Rate 30.
3. Initialize: Lifetime 3, Sprite Size 50.
4. Velocity: вверх 100 + Random Range (X/Y 30).
5. Scale Sprite Size over Life: от 50 до 200.
6. Scale Color over Life: alpha 0 → 1 → 0.
7. Material: dim grey, Translucent.

## Triggering VFX из Blueprint

**Spawn System at Location** (Niagara) — одноразовый эффект.
**Spawn System Attached** — прикреплён к объекту.

Можно менять параметры через **Set Niagara Variable (Float/Vector/Color)** — нужно сначала назначить **User Exposed** параметр в Niagara.

## Примеры применения

- Взрыв гранаты: Burst искр + волна дыма + вспышка.
- Лечение игрока: зелёные частицы сверху вниз + свечение.
- Холодное дыхание в хорроре: редкие холодные частицы у лица.
- Снег: большая зона, медленные частицы, gravity слабая.

## Практика

### Упражнение 1: Огонь на факеле (2 часа)
Переделай чей-то туториал или шаблон огня, пойми каждый модуль. Прицепи к кончику факела (Mesh + Niagara child component).

### Упражнение 2: Магический портал (2 часа)
- Ribbon или Sprites по кругу.
- Центральное свечение (Mesh Renderer с emissive сферой).
- Частицы, уходящие вовнутрь.

### Упражнение 3: Стрельба (2 часа)
- Dust у дула при выстреле.
- Искры по точке попадания (Spawn System at Hit Location).
- Trail ribbon от пули.

### Упражнение 4: Погода (2 часа)
- Дождь: sprite emitter над игроком, attached.
- Капли при ударе о землю: Collision → Generate Event → второй emitter на brings-up позиции.

## Ресурсы

- [Niagara Docs](https://docs.unrealengine.com/5.3/en-US/overview-of-niagara-effects-for-unreal-engine/)
- YouTube: **CGHOW** — лучший канал по Niagara, сотни туториалов.
- Fab / Marketplace — много бесплатных эффектов для декомпозиции.

## Следующий шаг
[Модуль 13: Gameplay Systems](./13-gameplay-systems.md)
