# Модуль 14: Optimization

**Время:** 6–10 часов
**Цель:** Понимать, где тормозит, и как чинить.

## Главное правило

**Не оптимизируй заранее.** Сначала сделай, чтобы работало. Потом — профайлинг, потом — фикс того, что реально тормозит.

## Где смотреть FPS

`~` (тильда) → `stat fps`.
`stat unit` — время на CPU, GPU, Draw.
`stat game` — раскладка по системам (Tick, Physics, AI).
`stat gpu` — что жрёт GPU.

Хорошо:
- 60 FPS стабильно.
- CPU/GPU ~равны (если сильно разные — один бутылочное горлышко).

Плохо:
- 30 FPS с рывками.
- GPU 40 мс, CPU 8 мс — GPU-bound.
- CPU 30 мс, GPU 5 мс — CPU-bound (чаще у новичков).

## Инструменты

### Unreal Insights

Window → **Tools → Unreal Insights**. Запиши сессию → посмотри фреймы → какие системы жрут.

### GPU Visualizer

`profilegpu` в консоли → запись одного кадра на GPU с разбивкой.

### Stat Commands

- `stat scenerendering` — счётчики рендера (draw calls, triangles).
- `stat rhi` — что отправляется видеокарте.
- `stat memory` — память.
- `stat sounds` — активные звуки.

## Rendering

### Nanite

**Nanite** — виртуализированная геометрия. Модели с миллионами треугольников работают как 1000.

Включи на Static Mesh: ПКМ → **Nanite → Enable**. ЛИБО импорт-настройка.

**Когда использовать:**
- ✅ Большинство твёрдых объектов.
- ❌ Skeletal Mesh (пока не все кейсы).
- ❌ Листва с masked материалом (есть Nanite Foliage, но аккуратно).
- ❌ Прозрачные объекты.

### LOD (Level of Detail)

Для не-Nanite мешей — автоматическая генерация LOD: ПКМ на SM → **Static Mesh Editor → LOD 0...4**.

Далеко — низкополигональная версия.

### Texture Size

В Static Mesh Editor → **Material Slots** → кликни материал → увидишь текстуры. Если прочные 4K — уменьшай до 1K/2K для маленьких объектов.

Project Settings → **Texture Streaming** → Pool Size 1000–3000 MB.

### Foliage и Instanced Static Mesh (ISM/HISM)

Тысячи деревьев как отдельные акторы = смерть. Используй Foliage Tool или ISM — батчатся в один draw call.

### Lumen

Lumen — дорогой. Настройки:
- **Final Gather Quality**, **Global Illumination Quality**, **Reflection Quality** — снижай для слабых ПК.
- **Screen Traces**, **Hardware Ray Tracing** (если есть RTX).

Для слабых — можно отключить Lumen, использовать статик свет с Light Baking.

### Shadow Maps

Dynamic shadows дорогие. Настрой **Dynamic Shadow Distance** — тени только близко.

## CPU: Blueprints

1. **Tick** — избегай. Используй события, таймеры, колбэки.
2. **Get All Actors Of Class** — очень дорого. Кешируй в переменной.
3. **Cast To** — само по себе не дорого, но **держит reference** на класс. Много Cast в загрузке — тянут классы в память.
4. **Nativize Blueprints** (устарело в UE5, не используй).
5. **Convert Blueprint Function Graph to C++** — в UE5 только вручную. Когда действительно нужно.

## Physics

- Не ставь 10000 физ-объектов. Mobility = Static если объект не двигается.
- CCD (Continuous Collision Detection) — только где критично (пули).
- Sleep — объекты, не движущиеся долго, спят и не считаются.

## Audio

- Sound Cues с **Concurrency** ограничением — не более N одновременных экземпляров одного звука.
- Attenuation с Occlusion — дорого (рейкасты). Выборочно.

## Packaging Settings

Project Settings:
- **Rendering → Forward Shading** ✅ — дешевле на слабых ПК (но без Lumen).
- **Rendering → Bloom/DOF/Motion Blur** — можно отключать глобально.
- **Packaging → Shipping Config** для релиза.

## Правила большого пальца

| Категория | Следи за |
|-----------|----------|
| Draw Calls | < 5000 на кадр |
| Triangles на экране | < 10 млн (с Nanite — много больше) |
| Dynamic Lights | < 10 в кадре, касающихся игрока |
| Skeletal Meshes | < 50 на экране одновременно |
| Active Particles | < 10000 |
| Texture Memory | < 3 ГБ на топовых ПК |

## Типичные «внезапные» тормоза

1. **Shader compilation** — первый запуск. Нормально.
2. **Texture streaming** — резкие расфокусировки. Увеличь Pool Size.
3. **Garbage Collection** — микрофризы. Не создавай тысячи объектов в Tick.
4. **Open World → many WorldPartition cells** — подбирай cell size.

## Практика

### Упражнение 1: Профайлинг (2 часа)
Возьми свой Horror Corridor или RPG prototype. Запусти `stat unit` и `profilegpu`. Найди самый дорогой элемент. Попробуй оптимизировать (отключить, уменьшить, упростить).

### Упражнение 2: Лес на 1000 деревьев (2 часа)
Сделай большой лес. Сравни FPS:
- Как отдельные акторы.
- Как Foliage.
- С LOD / без LOD.
- С Nanite / без.

### Упражнение 3: Оптимизация BP (1 час)
Возьми любой свой BP с Tick. Переведи на события/таймеры. Замерь.

## Ресурсы

- [Unreal Engine Performance Profiling](https://docs.unrealengine.com/5.3/en-US/testing-and-optimizing-your-content/)
- YouTube: **William Faucher** — серия по оптимизации UE5.

## Следующий шаг
[Модуль 15: Packaging & Publishing](./15-packaging.md)
