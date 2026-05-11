# Модуль 04: Blueprints — продвинутый

**Время:** 15–20 часов
**Цель:** Чистая архитектура, масштабируемые системы. После этого модуля ты можешь писать средние системы без каши.

## Struct (структура)

Несколько данных в одной переменной.

**Пример:** структура `ItemInfo`:
- Name (String)
- Description (Text)
- Icon (Texture2D)
- Weight (Float)

Создание: Content Browser → ПКМ → **Blueprints → Structure**. Открой, добавь поля.

Теперь переменная `ItemInfo` — один объект с 4 полями. Удобно для инвентаря, квестов, настроек.

## Enum (перечисление)

Список фиксированных значений.

**Пример:** enum `WeaponType`: Pistol, Rifle, Shotgun, Sniper.

Создание: Content Browser → ПКМ → **Blueprints → Enumeration**.

Использование:
```
Switch on WeaponType:
  Pistol  ──> ...
  Rifle   ──> ...
  Shotgun ──> ...
```

Нода **Switch** — как Branch, но для нескольких значений сразу. Чище чем цепочка Branch.

## Data Tables

**Data Table** — таблица данных (как Excel). Каждая строка — экземпляр структуры.

**Пример:** таблица всех предметов в игре.

1. Создай struct `ItemInfo`.
2. Content Browser → ПКМ → **Miscellaneous → Data Table** → выбери `ItemInfo` как основу.
3. Добавь строки: `Sword`, `Shield`, `Potion` — и заполни поля.
4. В Blueprint: нода **Get Data Table Row** → выбери таблицу → введи Row Name → получи struct.

Отличный способ хранить **контент**. Гейм-дизайнер может редактировать таблицу, не лезя в код.

## Наследование Blueprint

Ты можешь создать **дочерний** Blueprint от существующего.

**Пример:** у тебя есть `BP_Enemy`. Ты хочешь `BP_EnemyFast` и `BP_EnemyTank` с разными характеристиками.

1. ПКМ на `BP_Enemy` → **Create Child Blueprint Class**.
2. В дочернем:
   - Можешь **переопределить** функции родителя (ПКМ в My Blueprint → Override Function).
   - Переменные родителя уже доступны.
   - Добавляй новые компоненты и функции.

Это ключевая штука для «одинаковые типом, разные настройками» объектов.

## Blueprint Interface

**Проблема без Interface:**
Ты хочешь, чтобы игрок мог «взаимодействовать» (нажимать E) с разными объектами: дверь, сундук, NPC. Без Interface придётся делать кучу `Cast To` — один на тип. Грязно.

**С Interface:**
1. ПКМ → **Blueprints → Blueprint Interface** → назови `BPI_Interactable`.
2. Добавь функцию `Interact` (без реализации, только сигнатура).
3. В `BP_Door`, `BP_Chest`, `BP_NPC`: **Class Settings → Implemented Interfaces → Add → BPI_Interactable**.
4. В каждом классе — реализация `Interact` своя.
5. В игроке: линию трейсом нашёл объект → **Interact (Message)** на нём. Если он реализует интерфейс — вызовется его `Interact`. Если нет — ничего.

**Cast не нужен!** Это паттерн «утиной типизации»: «я не знаю, кто ты, но если ты умеешь Interact — давай».

Используй Interface **везде, где объект N типов должен делать одно действие**.

## Event Dispatcher

**Проблема:** `BP_Enemy` умер. Кто должен об этом знать? `BP_QuestSystem`, `BP_ScoreManager`, `BP_LootSpawner`, `BP_Achievement`... Не хочется в `BP_Enemy` хардкодить ссылки на все эти классы.

**Решение: Event Dispatcher.**

`BP_Enemy` просто **кричит**: «я умер!» Кто подписан — тот отреагирует.

1. В `BP_Enemy`: My Blueprint → **Event Dispatchers → + Add**. Назови `OnEnemyDied`.
2. Добавь параметр (например, `Killer` типа Actor).
3. В смерти врага: **Call → OnEnemyDied** (передай Killer).
4. В `BP_ScoreManager.BeginPlay`:
   - Получи все Actor of class `BP_Enemy` → For Each.
   - **Bind Event to On Enemy Died** — привяжи Custom Event `HandleEnemyDied` к сигналу.
5. В `HandleEnemyDied`: прибавь очки.

Теперь `BP_Enemy` знает только о себе. Логика очков лежит в `BP_ScoreManager`. Чисто.

## GameMode и GameInstance

- **GameMode**: правила **уровня**. Живёт один на сервере. При смене уровня — пересоздаётся. Использование: «сколько жизней у игрока в этом уровне», «сколько врагов убито», «условие победы».

- **GameInstance**: живёт **всю игру**, между уровнями не умирает. Использование: «общее количество монет игрока», «настройки графики», «текущий сохранённый прогресс».

**Где хранить что?**
- Монеты в текущем уровне — GameMode.
- Монеты **всего игрока** за всю игру — GameInstance или SaveGame.
- Здоровье игрока — Player Character.
- Режим сложности, выбранный в меню — GameInstance.

## Timers

Альтернатива Delay для повторяющихся событий.

**Set Timer by Event** → передай Custom Event → интервал → Looping (true/false).

**Пример:** каждую секунду спавнить врага.
```
BeginPlay ──> Set Timer by Event
             Event: SpawnEnemy (custom event)
             Time: 1.0
             Looping: true
```

Отменить: **Clear Timer by Handle** (используй handle, возвращённый Set Timer).

## Spawn Actor from Class

Динамически создать объект на уровне.

```
Spawn Actor from Class:
  Class: BP_Enemy
  Transform: (позиция и поворот)
  Collision Handling: Adjust if necessary
  ──> Return Value (BP_Enemy)
```

На выходе — ссылка на созданный экземпляр, которую можно настроить.

## Line Trace / Sphere Trace / Overlap

Запросы к миру:
- **Line Trace** — луч между двумя точками. Что первое встретит — вернёт.
- **Sphere/Box/Capsule Trace** — не луч, а объём.
- **Multi** версии — вернут ВСЕ пересечения, не только первое.
- **Overlap** версии — возвращают все объекты, пересекающие объём, не физическим контактом.

**Debug:** параметр **Draw Debug Type → For Duration** — видно линии на экране во время игры. Очень помогает отладке.

## Collision: как это работает

Каждый компонент имеет:
- **Collision Object Type**: кто он (Pawn, WorldStatic, PhysicsBody и т.д.).
- **Collision Responses**: как реагирует на другие типы (Ignore / Overlap / Block).

### Profiles

Вместо ручной настройки используй готовые профили: `BlockAll`, `OverlapAll`, `Pawn`, `NoCollision`, `Custom`.

### Ключевые события

- **OnComponentBeginOverlap / EndOverlap** — зашёл в объём / вышел. Не блокирует движение.
- **OnComponentHit** — физическое столкновение. Блокирует.

**Правило:** для триггерных зон (чекпоинт, зона урона) — **Overlap**. Для стен и твёрдых тел — **Block**.

## Enhanced Input (новая система ввода UE5)

Старые `InputAction "Jump"` — устарели. В UE5 используем **Enhanced Input**.

### Концепции

- **Input Action (IA)** — что происходит (прыжок, огонь).
- **Input Mapping Context (IMC)** — какая клавиша на какой action (WASD на Move, Space на Jump).
- **Add Mapping Context** — включает набор маппингов (в меню одни, в игре другие).

### Setup

1. Content Browser → ПКМ → **Input → Input Action** → `IA_Jump`. Value Type: Digital (bool).
2. Создай `IA_Move`. Value Type: **Axis2D** (Vector2D).
3. ПКМ → **Input → Input Mapping Context** → `IMC_Default`.
4. В IMC добавь маппинги:
   - IA_Jump → клавиша Space.
   - IA_Move → WASD (Up/Down/Left/Right с Modifier: Negate для S и A).
5. В `BP_Character.BeginPlay`:
   - Get Controller → Cast To PlayerController → Get Enhanced Input Local Player Subsystem → **Add Mapping Context**(IMC_Default, Priority 0).
6. В Event Graph: **EnhancedInputAction IA_Jump** → Triggered → Jump().

Официальный шаблон Third Person уже настроен через Enhanced Input — посмотри, как там сделано.

## Архитектура: куда что класть

Частый вопрос: «где должна жить эта логика?»

Правила большого пальца:

| Логика | Где живёт |
|--------|-----------|
| Движение, здоровье, инвентарь игрока | BP_Character |
| Ввод игрока (клавиши) | BP_PlayerController или BP_Character |
| Правила матча, очки, таймер уровня | BP_GameMode |
| Настройки, сохранения, межуровневые данные | BP_GameInstance |
| HUD, меню | Widget Blueprints |
| Интерактивные объекты (дверь, сундук) | Свой BP Actor |
| Враг, NPC | Свой BP Character + AIController |

## Optimization-минимум (чтобы не было больно потом)

1. **Не используй Tick, если не надо.** Вместо Tick — события, таймеры, колбэки.
2. **Cast — сделай один раз, сохрани в переменной.** Не кастуй каждый кадр.
3. **Get All Actors Of Class — очень дорогая нода.** Не используй в Tick. Вообще редко используй.
4. **Компилируй часто.** Большие некомпилированные BP могут съесть твою работу при крэше.

## Практика: мини-система квестов

Сделай простую систему квестов на всём, что изучил.

### Требования

- Struct `QuestInfo`: Id (Name), Title (Text), Description (Text), IsCompleted (Bool).
- Data Table всех квестов.
- GameInstance хранит массив Active Quests и Completed Quests.
- Interface `BPI_QuestGiver`: функция `GiveQuest(QuestId Name)`.
- `BP_NPC` реализует интерфейс → при Interact → GiveQuest.
- Event Dispatcher `OnQuestCompleted` в GameInstance.
- UI покажет список квестов (это сделаем в модуле UI).

Попробуй сделать хотя бы логику без UI. Застрянешь — это нормально, вернись после модуля 10.

## Контрольные вопросы

- [ ] Когда использовать Interface, а когда Cast?
- [ ] В чём разница между GameMode и GameInstance?
- [ ] Как Event Dispatcher уменьшает зависимости между классами?
- [ ] Зачем нужна Data Table?
- [ ] Почему плохо юзать Tick для всего?

## Следующий шаг

[Модуль 05: Level Design](./05-level-design.md)
