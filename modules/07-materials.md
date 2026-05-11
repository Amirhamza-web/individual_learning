# Модуль 07: Materials (Материалы)

**Время:** 10–15 часов
**Цель:** Создавать и редактировать материалы. Понимать PBR, текстуры, Material Instances.

## Что такое материал

**Материал** — программа, которая рассчитывает цвет каждого пикселя поверхности (shader). В UE редактируется нодами, как Blueprint.

## PBR (Physically Based Rendering)

Главный подход в UE. Поверхность описывается через:
- **Base Color (Albedo)** — собственный цвет.
- **Metallic** — металлический ли (0 = диэлектрик, 1 = металл).
- **Roughness** — шероховатость (0 = зеркало, 1 = матовая).
- **Normal** — рельеф поверхности (RGB-карта нормалей).
- **Ambient Occlusion** — самозатенение.
- **Emissive** — свечение (само светится, не нужен внешний свет).

## Создание первого материала

1. Content Browser → ПКМ → **Material** → `M_Brick`.
2. Двойной клик — открылся Material Editor.
3. Главная нода справа — **Material Attributes** с пинами Base Color, Metallic, Roughness, Normal и т.д.
4. Левая панель **Palette** — ноды.

### Минимальный материал

- ПКМ → **Constant3Vector** (или клавиша `3`) → поставь цвет → подключи к **Base Color**.
- **Constant** (клавиша `1`) → значение `0.5` → подключи к **Roughness**.

Всё. Apply → Save. Можно применить на объект.

## Текстуры

Импорт: drag-drop .png/.jpg/.tga в Content Browser.

Нода **Texture Sample** (клавиша `T` + клик) → выбери текстуру → соедини с Base Color.

**UV координаты** — автоматически. Для тайлинга:
- Нода **TexCoord** → **Multiply** на число (5.0) → в UVs текстуры. Текстура будет повторяться 5 раз.

## Material Instance

**Material Instance** — «наследник» материала с переопределёнными параметрами.

### Как сделать

1. В базовом материале вместо Constant — нода **ScalarParameter** (для float) или **VectorParameter** (для цвета). Назови `TintColor`.
2. ПКМ на материале в Content Browser → **Create Material Instance**.
3. Открой Instance → галочка около `TintColor` → поставь свой цвет.

**Зачем:** один базовый материал → десятки инстансов с разными цветами. Дёшево по памяти, удобно.

**Правило:** почти все материалы в UE — Material Instance. Материал-мастер ты делаешь один раз под тип объекта.

## Blend Modes

- **Opaque** — обычный твёрдый объект.
- **Masked** — с прозрачными дырами (трава, листья). По маске.
- **Translucent** — стекло, вода, дым. Частичная прозрачность. Дорого.

## Shading Models

- **Default Lit** — стандартный.
- **Unlit** — без освещения (UI, эмиссия).
- **Subsurface / Subsurface Profile** — кожа, воск, листья (просвет).
- **Hair / Eye / Cloth** — специализированные.

## Quixel Megascans (через Fab)

**Fab** (заменил Quixel Bridge в 2024) — огромная библиотека бесплатных PBR-материалов, моделей, текстур от Epic.

1. В UE: Window → **Fab** (или Epic Games Launcher → Fab).
2. Найди материал (например, Brick Wall).
3. Скачай → ставь в сцену drag-drop на поверхность.

Это экономит часы работы с текстурами. **Всегда начинай с Megascans**, прежде чем делать своё.

## Простые примеры материалов

### Material 1: Пульсирующая эмиссия
- Constant3Vector (цвет) → Multiply на ScalarParameter `Intensity` → в Emissive Color.
- Либо: **Time** → **Sin** → (0..1 → 0..5) → умножить на цвет → Emissive. Пульсирует.

### Material 2: Вода (простейшая)
- Blend Mode: Translucent.
- Base Color: синий.
- Metallic: 0, Roughness: 0.
- Normal: две Panner + Normal Map → Add → Normalize (анимация волн).
- Opacity: 0.7.

### Material 3: Волшебный куб
- Unlit shading.
- Fresnel (клавиша F) → умножить на цвет → Emissive. Светящиеся края.

## Оптимизация

- **Material Instances!** Один мастер, много инстансов.
- **Texture Size** — не надо 4K текстуры для маленькой монеты. 512 или 1024 достаточно.
- **Instruction Count** — в Material Editor → Stats. Следи за числом инструкций; простой мат = <100.

## Практика

### Упражнение 1: Кирпичная стена
Используй Megascans brick wall. Создай инстанс, поменяй tiling (TexCoord × 2), измени тинт.

### Упражнение 2: Магический кристалл
Blend Mode: Translucent + Emissive с Fresnel + анимация Time. Светящийся мистический камень.

### Упражнение 3: Дерево с листвой
Masked blend для листьев, Subsurface shading, ветер через WorldPositionOffset (продвинутое — можно пропустить).

### Упражнение 4: Параметрический материал
Сделай `M_MasterProp` с параметрами: BaseColor, Roughness, NormalIntensity. Создай 5 инстансов для 5 разных предметов.

## Ресурсы

- [Material Editor | Unreal Docs](https://docs.unrealengine.com/5.3/en-US/materials-in-unreal-engine/)
- YouTube: **Ben Cloward** — канал по шейдерам, золото.
- [PolyHaven.com](https://polyhaven.com/) — бесплатные PBR текстуры.

## Следующий шаг
[Модуль 08: Characters & Animation](./08-characters-animation.md)
