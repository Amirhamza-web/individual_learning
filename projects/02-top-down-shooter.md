# Проект 2: Top-Down Shooter

**После модулей:** 04, 05 (часть 1), 10 (часть 1)
**Время:** 25–35 часов
**Цель:** Первая полноценная геймплей-игра.

## Задача

Игрок с видом сверху ходит по арене, стреляет, отбивается от волн врагов. Есть здоровье, счёт, Game Over, рестарт. Волны нарастают.

## Тех требования

- [ ] Top-down шаблон (уже есть в UE).
- [ ] Движение WASD, стрельба направлена в курсор мыши.
- [ ] Оружие: пистолет (трейс, мгновенное попадание) или снаряды.
- [ ] 2+ типа врагов: медленный тяжёлый, быстрый слабый.
- [ ] Враги идут к игроку (простейший AI через Move To).
- [ ] Волны: 1-я (5 врагов), 2-я (8), 3-я (12), финальная босс-волна.
- [ ] HP игрока, HP врагов.
- [ ] HUD: HP, счёт, волна, таймер до следующей волны.
- [ ] Game Over экран + рестарт.
- [ ] Минимум 3 звука: выстрел, удар, смерть.
- [ ] Базовая атмосфера уровня.

## План

### Шаг 1: Шаблон

Новый проект → **Top Down** → `TopDownShooter`.

Шаблон даст:
- `BP_TopDownCharacter` (управляется click-to-move).
- `BP_TopDownPlayerController`.
- `BP_TopDownGameMode`.

Мы **переделаем** управление на WASD + мышь-aim.

### Шаг 2: Движение WASD

В `BP_TopDownCharacter`:
- Уберите click-to-move логику.
- Input Mapping:
  - IA_Move (Axis2D) → WASD.
  - IA_Fire (Digital) → LMB.
- IA_Move Triggered → Add Movement Input (ActionValue.Y на Forward, ActionValue.X на Right — с учётом направления камеры). Или используй мировое направление, если камера не вращается: Make Vector (ActionValue.Y, ActionValue.X, 0) → Add Movement Input.

### Шаг 3: Поворот к курсору

Каждый кадр персонаж должен смотреть в сторону мыши:
- Tick: Get Player Controller → **Get Hit Result Under Cursor by Channel** (Visibility).
- Hit Location → World direction from Character Location to HitLocation.
- Find Look At Rotation → Set Actor Rotation (только Z, Pitch и Roll = 0).

Либо: Character Movement → Orient Rotation to Movement = false, Controller Rotation Yaw = false. Управляй вручную.

### Шаг 4: Оружие

Простейший вариант — **hitscan** (трейс).

`BP_Character.IA_Fire Triggered`:
- Start = Muzzle location (дочерний компонент Arrow у руки).
- End = Start + Forward Vector × 3000.
- **Line Trace by Channel** (Visibility).
- If hit → Hit Actor → **Apply Point Damage** (Hit, 25, Damage Type, Instigator).
- Spawn Niagara у `Hit Location`.
- Play Sound 2D (shot).

### Шаг 5: BP_Enemy

Character-based:
- Skeletal Mesh (из StarterAnims — возьми Manny).
- AIController (см. Модуль 09).
- Behavior Tree с простой задачей: Move To PlayerActor (через Blackboard).
- Event AnyDamage → уменьшить HP → если ≤ 0 → Play Death Anim → Destroy (с Delay 2 с).

Создай вариант: `BP_EnemyFast` (Child Blueprint), где Speed = 900, HP = 30.
И `BP_EnemyTank` — Speed = 200, HP = 200, Damage = 20.

### Шаг 6: Damage игроку

Когда враг **касается** игрока или очень близко → Apply Damage игроку.
- В BP_Enemy: Sphere Collision (atk-zone) → OnOverlap → если Player → Apply Damage (10) → Delay 1 с (cooldown).

### Шаг 7: Wave System

Создай `BP_WaveManager` (Actor):
- Переменные: CurrentWave (int), EnemiesAlive (int), WaveData (array of FWaveInfo).
- Struct `FWaveInfo`: EnemyClass (class BP_Enemy), Count (int), SpawnInterval (float).
- Function `StartWave(Index)`:
  - Loop Count раз: Delay SpawnInterval → Spawn Actor at Random SpawnPoint.
  - На каждого Enemy → **Bind Event** OnDestroyed → decrement EnemiesAlive.
- Event Dispatcher `OnWaveCompleted`.

Ставь несколько `BP_EnemySpawnPoint` actors на карте, WaveManager использует их.

### Шаг 8: GameMode

`BP_ShooterGameMode`:
- Ref WaveManager, Player.
- Variable PlayerScore (int).
- Subscribe to wave events.
- When player dies → OnPlayerDeath → show Game Over widget.

### Шаг 9: UI

`WBP_HUD`:
- HP bar (прогресс-бар, зелёный).
- Score text.
- Wave text: "Wave 2/5".
- Timer до следующей волны.

`WBP_GameOver`:
- "GAME OVER".
- Final Score, Waves Completed.
- Restart, Quit buttons.

### Шаг 10: Уровень

- Арена 50×50 м.
- Стены по периметру.
- Внутренние укрытия (5–8 ящиков и стен).
- 4–8 точек спавна врагов на углах и по краям.
- Освещение: Directional Light (закат), Post Process volume.

### Шаг 11: Полировка

- **Damage numbers**: при попадании — маленький плавающий текст с числом урона (WBP_DamageNumber).
- **Screen shake**: при попадании в игрока (Camera Shake → Play Camera Shake).
- **Hit flash**: при попадании в врага — кратко белый материал (Dynamic Material Instance → Set Scalar).
- **Impact VFX**: Niagara при попадании.
- **Muzzle flash**: при выстреле.
- **Sound cue** для случайного звука стрельбы (из 3 вариантов).
- **Music**: напряжённый loop (Pixabay).

### Шаг 12: Пакетирование (Модуль 15)

Собери Shipping билд. Отправь другу. Получи фидбек.

## Расширения

- **Несколько оружий**: переключение 1/2/3.
- **Перезарядка**: ammo system.
- **Pickups**: HP potion, ammo.
- **Бафы**: x2 damage на 10 сек.
- **Босс**: большой враг с несколькими фазами.
- **Scoreboard** с сохранением рекорда (SaveGame).

## Проверка

- [ ] Можно играть минимум 5 минут без крашей.
- [ ] Сложность растёт от волны к волне.
- [ ] Game Over видно, рестарт работает.
- [ ] FPS ≥ 60 на твоём ПК.
- [ ] Звуки не перекрывают друг друга гадко.
- [ ] Собран и протестирован .exe.

## Что ты изучил

- Enhanced Input полностью.
- Цикл урон → смерть → спавн.
- Простой AI через BT.
- Волны и спавн.
- Событийная архитектура (Event Dispatchers).
- UI с динамическими данными.
- Оружейная механика.

## Следующий шаг

[Проект 3: 3D Platformer](./03-platformer.md)
