# Модуль 08: Персонажи и анимация

**Время:** 15–20 часов
**Цель:** Понимать Skeletal Mesh, Animation Blueprints, State Machines, Blend Spaces, ретаргет.

## Базовая терминология

- **Skeletal Mesh** — меш со скелетом (набор костей), в отличие от Static Mesh.
- **Skeleton** — иерархия костей (shared между мешами, если совместимы).
- **Animation Sequence** — одна анимация (Idle, Run, Jump).
- **Animation Blueprint (AnimBP)** — «мозг» анимации, выбирает какую проигрывать.
- **State Machine** — конечный автомат состояний (Idle → Run → Jump → Fall → Idle).
- **Blend Space** — плавное смешивание анимаций (например, бег и ходьба по значению скорости).
- **Montage** — способ проиграть одну анимацию поверх (атака, перезарядка).

## Главный секрет: UE5 Mannequin + Retargeting

В UE5 есть **два меша** Mannequin: **Manny** и **Quinn**. Для них — готовый набор анимаций (Lyra, Game Animation Sample).

Любую купленную или скачанную анимацию (Mixamo, Animation Starter Pack) можно **ретаргетировать** на Manny.

### IK Rig + IK Retargeter

1. Скачай анимацию с Mixamo или из Marketplace.
2. Content Browser → ПКМ на скелете → **Create IK Rig from Skeletal Mesh**.
3. То же для целевого (Manny) скелета.
4. **IK Retargeter**: Source = старый рыцарь, Target = Manny.
5. Настрой chains (spine, left_arm и т.д.) — обычно автоматика справляется.
6. Выбери анимации → Export → Retarget.

Результат — твои анимации, работающие на Manny.

### Game Animation Sample

Epic выпустил бесплатный пак с ~500 анимациями: motion matching, базовое движение. Качай из Fab / Marketplace. Рекомендую.

## Character Blueprint

Шаблон Third Person уже имеет `BP_ThirdPersonCharacter`. Изучи его:
- **Capsule Component** (корень) — коллизия.
- **Skeletal Mesh Component** — визуальный меш.
- **Camera Boom (Spring Arm)** — «рука» камеры.
- **Camera** — сама камера.
- **Character Movement Component** (невидимый) — физика движения (ходьба, прыжок, падение, плавание).

В Details **Character Movement** → параметры:
- Max Walk Speed, Jump Z Velocity, Air Control, Walkable Floor Angle.

## Animation Blueprint: структура

Открой `ABP_Manny` (или аналог).

Две главные вкладки:

1. **Event Graph** — считает переменные **для анимации**:
   - Скорость (Speed).
   - В воздухе ли (IsFalling).
   - Стреляет ли (IsAiming).
2. **AnimGraph** — **использует** эти переменные для выбора/смешивания анимаций.

### Event Graph: базовые переменные

```
Event Blueprint Update Animation (каждый кадр):
  ──> Try Get Pawn Owner → Cast To BP_Character → save ref
  ──> Get Velocity → Vector Length → Set Speed (float)
  ──> Get Character Movement → Is Falling → Set IsFalling (bool)
```

### AnimGraph: State Machine

Выход — **Output Pose**.

1. Drag из Output Pose → **State Machine** → назови `Locomotion`.
2. Двойной клик → редактор States.
3. Состояния: **Idle**, **Walk/Run**, **Jump**, **Falling**, **Landing**.
4. Соединения (transitions) между ними — с условиями.

**Пример transition Idle → Run**: условие `Speed > 10`.

## Blend Space 1D

Например, Walk + Run + Sprint.

1. ПКМ → **Animation → Blend Space 1D**.
2. Axis: `Speed`, от 0 до 600.
3. Расставь на шкале: 0 = Idle, 200 = Walk, 400 = Run, 600 = Sprint.
4. В AnimBP: замени Play Anim на Blend Space, передай Speed.

Анимация будет плавно смешиваться в зависимости от скорости.

## Blend Space 2D

Две оси: Speed (вертикально) и Direction (-180 до 180, вбок).

Позволяет делать **strafe** — бег в любую сторону.

## Animation Montage

**Для одноразовых действий** (атака, кастовать заклинание, перезарядка).

1. ПКМ на анимации → **Create AnimMontage**.
2. Редактор: можно разбить на **секции** (Start, Combo1, End), добавить **notifies** (звук, VFX в момент удара).
3. В Character BP: **Play Anim Montage** (ноду) при нажатии кнопки.

### Animation Notifies

События внутри анимации. Типы:
- **Notify** — точка (выстрелил).
- **Notify State** — отрезок (весь период атаки).

Ставишь на таймлайне → в AnimBP → event `AnimNotify_XXX` ловит → делаешь логику (спавн пули, звук).

## Control Rig (быстрое касание)

**Control Rig** — риггинг прямо в UE. Можешь делать анимации в редакторе без Maya.

Для начала пропусти. Вернись, когда захочешь катсцены.

## Foot IK (ноги по рельефу)

Чтобы ноги персонажа не проваливались в неровную землю.

UE 5 имеет шаблон **Control Rig IK** в Manny. В Lyra и в Game Animation Sample тоже есть. Посмотри как реализовано.

## Практика

### Упражнение 1: Третий скин для Manny (2 часа)
Скачай бесплатный скелетный меш с Marketplace (кроме Manny). Создай IK Rig → Retarget → заведи его через `BP_ThirdPersonCharacter` (замени меш на нужный).

### Упражнение 2: Sprint (1 час)
Добавь Input Action `IA_Sprint` (Shift). В Character BP: при Sprint Started → Set Max Walk Speed 900. При Ended → 500. Создай Blend Space 1D, проверь плавные переходы.

### Упражнение 3: Attack Montage (3 часа)
- Скачай любую анимацию «attack sword».
- Создай AnimMontage.
- В персонаже: LMB → Play Montage.
- Добавь Notify в анимацию → спавни сферу-трейс → если попал в «BP_Dummy» с тегом Enemy → Destroy.

### Упражнение 4: Animation Layering (2 часа)
Сделай, чтобы верхняя часть персонажа могла прицеливаться, пока нижняя бежит. **Layered Blend Per Bone** от пояса (spine_01).

## Ресурсы

- YouTube: **Mocap Online**, **Ryan Laley** — анимации в UE.
- [Animation Blueprint | Unreal Docs](https://docs.unrealengine.com/5.3/en-US/animation-blueprints-in-unreal-engine/)
- [Mixamo.com](https://www.mixamo.com/) — бесплатные анимации + скины.

## Следующий шаг
[Модуль 09: AI](./09-ai.md)
