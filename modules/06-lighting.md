# Модуль 06: Lighting (Освещение)

**Время:** 10–15 часов
**Цель:** Собрать красивую сцену светом. Понимать Lumen, типы источников, Post Process.

## Типы источников света

| Тип | Когда использовать |
|-----|-------------------|
| **Directional Light** | Солнце/луна. Один на сцене. |
| **Point Light** | Лампочка. Светит во все стороны. |
| **Spot Light** | Прожектор/фонарик. Конус света. |
| **Rect Light** | Окно, экран монитора. Прямоугольный источник. |
| **Sky Light** | Общее рассеянное освещение (от неба). |

## Mobility (подвижность источника)

- **Static** — компилируется в лайтмапы. Бесплатный в рантайме, но не двигается. Для старых движков.
- **Stationary** — можно менять яркость/цвет, но не двигать. Полустатик.
- **Movable** — полностью динамический. Может двигаться. С Lumen — предпочтительный выбор в UE5.

**В UE5 с Lumen — ставь Movable.** Это «just works» для большинства случаев.

## Lumen

**Lumen** — система глобального освещения UE5. Свет отражается от поверхностей реалистично, без предзапечённых лайтмапов.

Включён по умолчанию в шаблоне. Project Settings → Engine → Rendering:
- **Dynamic Global Illumination**: Lumen.
- **Reflection Method**: Lumen.

Альтернатива: **Screen Space** (дешевле, но хуже), **Hardware Ray Tracing** (дороже, нужна RTX).

## Цветовая температура

- **3000 K** — тёплый (лампа накаливания).
- **5500 K** — дневной свет.
- **8000 K** — холодный (облачный день).

В Details источника → **Use Temperature** ✅ → крути в Kelvin.

## Intensity (яркость)

Единицы:
- **Unitless** — 0–100000, абстрактная.
- **Candelas** — физические канделы (для точечных).
- **Lumens** — люмены.
- **EV** — стопы экспозиции.

Не заморачивайся единицами сейчас. Глазами подбирай.

## Sky Light

Даёт рассеянный свет от неба и окружения. Ставь **всегда**, иначе тени будут чёрными.

**Real Time Capture** ✅ — автоматически обновляется при изменении неба.

## Sky Atmosphere + Volumetric Clouds

- **Sky Atmosphere** (Place Actors → Visual Effects) — реалистичное небо с рассеиванием.
- **Volumetric Clouds** — объёмные облака.
- **Exponential Height Fog** — туман, с Volumetric Fog ✅ — шахты света через окна.

В шаблоне Open World всё это уже есть. В пустом — добавляй руками.

## Post Process Volume

Объёмный актор с настройками постобработки: цветокоррекция, виньетка, bloom, экспозиция.

Place Actors → Volumes → **Post Process Volume**. Отметь **Infinite Extent (Unbound)** ✅ — работает везде.

Важные настройки:
- **Exposure** → Metering Mode: **Manual** + Exposure Compensation. Автоэкспозиция глючит у новичков.
- **Bloom** → Intensity.
- **Color Grading** → вкладки Global / Shadows / Midtones / Highlights. Крути цветовой круг.
- **Film Grain**, **Vignette**, **Chromatic Aberration** — кинематографичность (не перебарщивай).

## Три-точечная световая схема

Классика для сцены:

1. **Key Light** — главный, сильный, сбоку.
2. **Fill Light** — заполняет тени, слабее, с противоположной стороны.
3. **Rim / Back Light** — подсвечивает силуэт сзади.

Поэкспериментируй на одном персонаже или объекте.

## Практика

### Упражнение 1: Интерьер (3 часа)
Сделай комнату 10×10 м без окон:
- Потолочная лампа (Point Light, жёлтый).
- Настольная лампа (Point Light, оранжевая).
- Небольшой прожектор на картину на стене (Spot Light, белый).
- Post Process Volume с Manual Exposure.

Цель — атмосферный уют.

### Упражнение 2: Закат (2 часа)
Open World:
- Directional Light: угол 10° над горизонтом, оранжевый.
- Sky Atmosphere → увеличить Rayleigh.
- Exponential Height Fog с Volumetric Fog, оранжевый цвет.
- Post Process: лёгкий Bloom, тёплая цветокоррекция.

### Упражнение 3: Хоррор-коридор (3 часа)
- Тёмный коридор.
- Одинокая мерцающая лампа (скрипт в Blueprint с Random Float + Set Intensity на Tick).
- Луч из приоткрытой двери.
- Post Process: холодные тона, зелёноватый оттенок, Vignette, лёгкий Film Grain.

### Упражнение 4: Дневной экстерьер (2 часа)
Стандартная «мидлдэй» сцена:
- Directional Light: 5500K, вверх-над сценой.
- Sky Light с Real Time Capture.
- Sky Atmosphere + Volumetric Clouds.
- Экспозиция: Manual EV 10.

## Типичные проблемы

**«Всё слишком яркое/тёмное»** → почти всегда **Auto Exposure**. Переключи на Manual.
**«Тени чёрные»** → нет Sky Light, или слишком слабый.
**«Lumen мерцает»** → Project Settings → включи Lumen с High Quality, или используй Software RT.
**«Тормозит»** → для слабых ПК выключи Lumen, используй Static lighting с Light Baking.

## Ресурсы

- YouTube: **William Faucher** — лучший канал по лайтингу в UE.
- [Unreal Engine 5 Lighting Docs](https://docs.unrealengine.com/5.3/en-US/lighting-the-environment-in-unreal-engine/)

## Следующий шаг
[Модуль 07: Materials](./07-materials.md)
