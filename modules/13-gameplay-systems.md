# Модуль 13: Gameplay Systems

**Время:** 15–20 часов
**Цель:** Уметь собирать полноценные системы: инвентарь, сохранения, диалоги, квесты, торговля.

## Inventory System

### Data

- Struct `FItemData`: Id (Name), Name (Text), Description (Text), Icon (Texture), MaxStack (int), Type (Enum).
- Struct `FInventorySlot`: ItemId (Name), Quantity (int).
- Data Table `DT_Items` с FItemData строками.

### Component

Создай `BP_InventoryComponent` (ActorComponent):
- Variable `Slots`: array of FInventorySlot.
- Variable `MaxSlots` (int) = 20.

Функции:
- `AddItem(ItemId Name, Quantity int) → Remaining int`
  - Если ItemId уже в слоте и не достиг MaxStack — докидываем.
  - Иначе — пустой слот.
  - Возвращает, сколько не влезло.
- `RemoveItem(ItemId Name, Quantity int) → Success bool`
- `HasItem(ItemId, MinQty) → bool`
- `GetItemCount(ItemId) → int`

Подвесь компонент на Player Character: Add Component → BP_InventoryComponent.

### UI

- `WBP_Inventory`: Grid Panel → `WBP_InventorySlot` (иконка + количество).
- При открытии → запросить у компонента Slots → OnUpdate обновить.
- Event Dispatcher `OnInventoryChanged` в компоненте → UI подписан.

## SaveGame System

### SaveGame class

1. ПКМ → **Blueprint Class** → **SaveGame** → `BP_SaveGame`.
2. Добавь переменные: PlayerLocation (Vector), PlayerHealth (float), InventorySlots (array), CompletedQuests (array of Name).

### Сохранение

```
Create Save Game Object (BP_SaveGame) ──> save local var
Set all fields (PlayerLocation = Player's location...)
Save Game to Slot (slot: "Save01", UserIndex 0)
```

### Загрузка

```
Does Save Game Exist? ──> True ──>
  Load Game from Slot ("Save01", 0) ──>
  Cast to BP_SaveGame ──>
  Apply fields (Teleport player, set HP, refill inventory...)
```

### Когда сохранять

- Автосейв при переходе уровня, у чекпоинта, перед боем.
- Ручной сейв в меню паузы.

### Сохранение уровня (продвинутое)

Для сохранения положения объектов уровня — добавляешь каждому сохраняемому Actor interface `BPI_Saveable` с функциями `OnSave` и `OnLoad`. Пишешь массив `SavedActors` в SaveGame.

## Dialog System

### Data

Struct `FDialogLine`:
- Speaker (Text)
- Line (Text)
- NextId (Name)  — следующая реплика
- Choices (array of FDialogChoice) — если развилка

Struct `FDialogChoice`:
- Text (Text)
- NextId (Name)
- RequiresItem (Name, optional)

Data Table `DT_Dialogs` → строки с Id.

### Runtime

Component `BP_DialogComponent` на NPC с полем `StartDialogId`.

При интеракции → GameMode или DialogManager запускает диалог:
- Загружает строку из Data Table.
- Передаёт в `WBP_Dialog`.
- При выборе ответа → next Id → по кругу, пока NextId ≠ None.

## Quest System

См. часть 04 (черновик был там). Полная реализация:

- Struct `FQuestDefinition`: Id, Title, Description, StartCondition, CompleteCondition, Rewards.
- Struct `FQuestObjective`: Description, Type (Kill/Collect/Reach), TargetId, RequiredAmount.
- Enum `EQuestStatus`: Inactive, Active, Completed, Failed.

`BP_QuestManager` (на GameInstance или компонентом на Player):
- `ActiveQuests` (array).
- `CompletedQuests` (array).
- Functions: StartQuest, CompleteQuest, UpdateObjective, IsQuestActive.

Integration:
- BP_Enemy On Death → QuestManager → UpdateObjective("KillGoblins", 1).
- Trigger Zone → UpdateObjective("ReachRuins", 1).

## Interaction System

Общая система взаимодействия (E для любого объекта).

1. BP Interface `BPI_Interactable` с функциями `Interact(Instigator)`, `GetInteractionText() → Text`.
2. В Player Character — Line Trace перед собой каждый кадр (или каждые 0.1 с через Timer).
3. Если трейс попал в объект с `BPI_Interactable` → показать `WBP_InteractPrompt` с текстом.
4. Нажал E → вызвать Interact.

Реализуй интерфейс во всех интерактивных объектах: Door, Chest, NPC, PickupItem, Lever.

## Pickup Items

`BP_Pickup`:
- Static Mesh + Sphere collision (overlap).
- Implements `BPI_Interactable`.
- Variable: `ItemId (Name)`, `Quantity (int)`.
- Interact: Instigator → Get InventoryComponent → AddItem → Destroy.

Альтернатива: auto-pickup на overlap (без E) — для монет, hp, аммо.

## Checkpoints

`BP_Checkpoint`:
- Trigger box.
- OnOverlap → GameMode.SetLastCheckpoint(self).
- При смерти игрока → Teleport to LastCheckpoint.Location.

## Health / Damage

Используй UE **Apply Damage** ноду и **Event AnyDamage** / **Event Point Damage** / **Event Radial Damage**.

- В Player Character: Event AnyDamage → уменьшить HP → если ≤ 0 → Die.
- Оружие: Line Trace → Apply Point Damage(Hit, 10, Instigator, DamageType).

## Respawn

При смерти → Delay 2s → SetActorLocation(Checkpoint) → HP = 100 → Enable Input.

Либо destroy actor → GameMode.RespawnPlayer (спавн нового с сохранением инвентаря).

## Практика

Все эти системы **будут использоваться в Проекте 5 (RPG Prototype)**. Здесь попрактикуйся на мини-версиях:

### Мини 1: Инвентарь с 3 предметами
- Поставь 3 pickup'а. Подними — появляются в UI.

### Мини 2: Сейв-лоад
- Сохраняй позицию и HP. Выйди из игры, зайди → продолжает с той же точки.

### Мини 3: Диалог с 1 NPC
- NPC говорит 3 реплики → даёт квест → потом при выполнении поздравляет.

### Мини 4: Квест «собери 5 монет»
- Отслеживается прогресс. При 5 → выполнен → награда 100 золота.

## Ресурсы

- YouTube: **Gorka Games**, **Reid's Channel** — туториалы по полным системам.
- [Lyra Starter Game](https://docs.unrealengine.com/5.3/en-US/lyra-sample-game-in-unreal-engine/) — Epic's пример, смотри как устроены inventory и abilities.

## Следующий шаг
[Модуль 14: Optimization](./14-optimization.md)
