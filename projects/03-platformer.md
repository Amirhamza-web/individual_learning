# Проект 3: 3D Platformer

**После модулей:** 05, 08
**Время:** 25–35 часов
**Цель:** Освоить персонажную механику и level design.

## Задача

3 уровня. Персонаж бегает, прыгает, делает двойной прыжок. Движущиеся платформы, ловушки, коллекционки. В конце каждого уровня — финиш.

## Тех требования

- [ ] Кастомный персонаж (retargeted Manny или свой).
- [ ] Движение + Jump + Double Jump.
- [ ] Coyote time (прыжок после схода с платформы — ~0.15 сек).
- [ ] Jump buffering (нажатие прыжка за ~0.15 сек до земли всё равно срабатывает).
- [ ] Движущиеся платформы (вверх-вниз, по кругу).
- [ ] Ловушки: шипы, падающие плиты.
- [ ] Чекпоинты.
- [ ] Коллекционки (star / gem) — 10 на уровне.
- [ ] HUD: жизней, собрано звёзд.
- [ ] 3 уровня с нарастающей сложностью.
- [ ] Main Menu, Level Select, Pause, End Screen.

## План

### Шаг 1: Character

Используй Third Person template.

Двойной прыжок:
- В Character: **Jump Max Count** = 2.
- Если хочешь кастомное поведение: Input IA_Jump → Branch(Can Double Jump?) → Launch Character.

Coyote Time:
- Variable `CoyoteTimer` (float, default 0.15).
- Character Movement OnMovementModeChanged: если stopped walking (falling) → запусти таймер.
- IA_Jump Triggered → Branch: IsFalling && CoyoteTimer > 0 → разрешить Jump.

Jump Buffering:
- IA_Jump → если !CanJump → сохрани время нажатия → если через X мс IsGrounded — выполни прыжок.

### Шаг 2: Движущаяся платформа

`BP_MovingPlatform` (Actor):
- Static Mesh → Mobility: Movable.
- **Timeline** с Vector track → OnUpdate → Set Actor Location.
- Loop = true.
- Так же Rotating Movement Component для вращающихся.

### Шаг 3: Ловушки

`BP_SpikeTrap`:
- Mesh шипов.
- Box collision → OnOverlap Player → Apply Damage 100 → игрок умирает.

`BP_FallingPlatform`:
- Player overlaps → Delay 1 сек → Set Physics Enabled → падает.
- Respawn: Timer через 3 сек → вернуть на позицию.

### Шаг 4: Checkpoints

`BP_Checkpoint`:
- Box trigger + флаг/пьедестал mesh.
- Overlap Player (first time) → Save Location → change color/emission.
- Game Mode хранит `LastCheckpoint`.

При смерти игрока → Teleport to LastCheckpoint.

### Шаг 5: Collectibles

`BP_Star`:
- Rotating movement + pulse scale.
- Overlap → Game Mode + 1 star → Play Sound + Destroy.

Total на уровне → показан в UI (collected/total).

### Шаг 6: HUD

- Lives (сердечки — ряд Image).
- Stars collected.
- Timer уровня.

### Шаг 7: Levels

**Level 1: Jungle Intro** (20–30 мин)
- Простое: ходить, прыгать, собирать.
- 2 движущиеся платформы.
- 10 звёзд.

**Level 2: Ruins** (30–40 мин)
- Ловушки: шипы, падающие плиты.
- Вертикальное построение: подниматься вверх.
- 10 звёзд.

**Level 3: Crystal Cave** (40–50 мин)
- Комбинация всего.
- Движущиеся шипы.
- Секретные области (скрытые звёзды).
- Босс-прыжок: длинная сложная серия платформ.

Используй Megascans для текстур, Foliage для травы.

### Шаг 8: Level Select

`WBP_LevelSelect`:
- Grid с 3 кнопками уровней.
- Каждая показывает best stars collected и best time (из SaveGame).
- Click → Open Level.

### Шаг 9: SaveGame

При завершении уровня → записать:
- Best Stars.
- Best Time.
- Unlocked Levels.

Применить при старте игры.

### Шаг 10: Polish

- **Camera shake** при посадке с высоты.
- **Dust particles** при приземлении.
- **Music** разная в разных уровнях.
- **Ambient sounds** — птицы в джунглях, эхо в пещере.
- **Post Process** уникальный для каждого уровня (атмосфера).

## Расширения

- Dash (рывок).
- Wall jump.
- Grappling hook.
- Персонажные способности, открываемые постепенно.
- Time trials (лидерборд лучших времён).

## Проверка

- [ ] 3 уровня играбельны.
- [ ] Движение ощущается **отзывчиво** (coyote и jump buffer — магия!).
- [ ] Ловушки и платформы работают.
- [ ] SaveGame держит прогресс.
- [ ] Level Select показывает правильные звёзды.
- [ ] FPS стабильный.

## Что ты изучил

- Character tuning и «game feel».
- Timeline для движений.
- Level Design на практике (3 разных уровня!).
- Save System.
- Level streaming или Open Level.
- Polish и атмосфера.

## Следующий шаг

[Проект 4: Horror Corridor](./04-horror-corridor.md)
