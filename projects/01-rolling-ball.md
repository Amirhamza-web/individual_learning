# Проект 1: Rolling Ball

**После модулей:** 00, 01, 02, 03
**Время:** 10–15 часов
**Цель:** Собрать маленькую, завершённую игру. Закрепить основы Blueprints.

## Задача

Игрок управляет шаром, катится по уровню, собирает 10 монет, доходит до финиша. Есть таймер. Есть экран победы.

## Технические требования

- [ ] Шар управляется WASD (физика, не Character).
- [ ] Камера следит за шаром сверху-сзади.
- [ ] Минимум 10 монет на уровне.
- [ ] Столкновение с монетой: она исчезает, счёт +1, звук.
- [ ] Финиш: triggerBox, при пересечении — панель "You Win" с временем.
- [ ] UI: текущий счёт и таймер в правом верхнем углу.
- [ ] Минимум 2 препятствия (яма-падение → Respawn).
- [ ] Есть меню паузы (Esc).

## Дизайн

Простые формы: арена с платформами, пандусы, висящие над пропастью дорожки.

## Пошаговый план

### Шаг 1: Новый проект

**Third Person** шаблон, Blueprint, Starter Content. Назови `RollingBall`.

Удали весь контент папки ThirdPerson (смело, мы не используем её персонажа).

### Шаг 2: BP_BallPawn

ПКМ → Blueprint Class → **Pawn** (не Character) → `BP_BallPawn`.

Components:
- **Sphere** (Static Mesh) — меш `BasicShapes/Sphere`. Scale 1.
- **Camera Boom** (Spring Arm) — как child of Sphere. Length 1000, angle -40° вниз.
- **Camera** — child of SpringArm.
- **Sphere Collision** — не обязательно, меш уже умеет физику.

Sphere mesh:
- Collision preset: **PhysicsActor**.
- **Simulate Physics** ✅.
- Material: любой яркий.

### Шаг 3: Input

1. Создай **Input Action** `IA_Move` (Value Type: Axis2D).
2. Создай **Input Mapping Context** `IMC_Ball`.
3. В IMC добавь IA_Move → WASD (с негативами для S и A через Modifier: Negate; ось X/Y через Swizzle).
4. В `BP_BallPawn`:
   - Event BeginPlay: Get Controller → Cast to PlayerController → Get Enhanced Input Local Player Subsystem → Add Mapping Context (IMC_Ball, 0).
   - EnhancedInputAction IA_Move → Triggered → Get `Action Value (Axis2D)` → преобразуй в силу:
     - Make Vector (X = ActionValue.Y × 1000, Y = ActionValue.X × 1000, Z = 0).
     - **Add Force** (на Sphere mesh, Force = vector).

**Результат:** шар катится по давлению WASD.

### Шаг 4: GameMode

Создай `BP_BallGameMode`:
- Default Pawn Class: `BP_BallPawn`.
- Переменные: CoinsCollected (int), StartTime (float), TotalCoins (int).

В Project Settings → Maps & Modes → Default GameMode: `BP_BallGameMode`.

### Шаг 5: BP_Coin

Actor:
- Static Mesh: что-то блестящее (можно куб — серый → золотой material из Starter).
- Rotating Movement Component (чтобы крутилась).
- Sphere Collision → Generate Overlap Events ✅ → Collision Preset: OverlapAllDynamic.

Event Graph:
- OnComponentBeginOverlap (Sphere) → Other Actor → Cast to BP_BallPawn.
- If success:
  - Get Game Mode → Cast to BP_BallGameMode → increment CoinsCollected.
  - Play Sound 2D (любой звук из StarterContent/Audio).
  - Destroy Self.

### Шаг 6: BP_Finish

Trigger Box → OnBeginOverlap → если Other Actor is BP_BallPawn → вызвать GameMode.OnLevelComplete.

В GameMode: функция `OnLevelComplete`:
- Время прохождения = Current Time - StartTime.
- Create Widget `WBP_Victory` → set time text → Add to Viewport.
- Set Game Paused (true).

### Шаг 7: BP_FallZone

Большая невидимая плоскость под уровнем.
- On Overlap с BP_BallPawn → Teleport to spawn point (сохранённая ссылка в GameMode / PlayerStart).

### Шаг 8: UI

#### WBP_HUD

Canvas:
- Text `CoinsText` — якорь верхний правый. Binding на GameMode.CoinsCollected / TotalCoins.
- Text `TimerText` — под ним. Binding на функцию GetElapsedTime.

В `BP_BallGameMode.BeginPlay`:
- Create Widget WBP_HUD → Add to Viewport.
- StartTime = World's Time Seconds.

#### WBP_Victory

Canvas, центрирован:
- Title "You Win!" (большой).
- Text: "Time: XX.XX sec".
- Button "Restart" → Open Level (current).
- Button "Quit" → Quit Game.

#### WBP_Pause

Esc → Show Pause:
- Resume, Restart, Quit.
- Set Game Paused(true/false).

### Шаг 9: Уровень

В редакторе:
- Арена 30×30 м.
- 3 платформы на разной высоте, соединённые пандусами.
- 1 тонкий мост (вызов).
- 10 BP_Coin расставлены по уровню.
- BP_Finish в конце.
- BP_FallZone под всем.

Расставь свет: Directional + Sky Light. Простая атмосфера.

### Шаг 10: Полировка

- Добавь пост-процесс volume: небольшой Bloom, приятный цветокор.
- Звуки: подбор монеты, финиш.
- Музыка: Play Sound 2D в BeginPlay GameMode (Loop).
- Проверь что не висит FPS.

## Расширения (если хочешь)

- **Double jump шара** (IA_Jump → Add Impulse Z).
- **Ускорение при Shift** (IA_Boost).
- **3 уровня**, каждый сложнее.
- **Movement physics tuning**: mass, linear damping, angular damping.
- **Коллекционки** — редкие монеты за 5 обычных (ачивка).

## Проверка

- [ ] Игра запускается из меню.
- [ ] Шар катится естественно.
- [ ] Монеты собираются.
- [ ] Финиш работает, показывает время.
- [ ] Падение → респавн.
- [ ] Pause работает.
- [ ] Собран .exe (Модуль 15 забегая вперёд) и проверен.

## Что ты изучил на этом проекте

- Простая физическая игра без Character.
- Enhanced Input setup.
- Game Mode как хранилище состояния.
- UI → backend связь.
- Overlap events.
- Pause handling.

## Следующий шаг

После этого проекта — [Модуль 04: Blueprints продвинутый](../modules/04-blueprints-advanced.md), и потом [Проект 2: Top-Down Shooter](./02-top-down-shooter.md).
