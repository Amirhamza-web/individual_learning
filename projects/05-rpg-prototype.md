# Проект 5: RPG Prototype

**После модулей:** 09, 10, 13
**Время:** 40–60 часов (самый большой до Capstone)
**Цель:** Сложные системы вместе. Портфолио-killer.

## Задача

Небольшая hub-локация (деревня) + 1 квестовое приключение. Полный цикл RPG-механик.

## Тех требования

- [ ] Персонаж с механикой боя ближнего боя (меч).
- [ ] HP/Stamina, регенерация.
- [ ] Инвентарь с UI (подбор, экипировка, использование).
- [ ] Диалоги с NPC (многовариантные).
- [ ] Квесты: хотя бы 1 главный (многошаговый) + 2 побочных.
- [ ] Враг с AI (патруль → зрение → атака → возврат).
- [ ] Боссы — опционально, но желательно 1.
- [ ] Save/Load.
- [ ] Hub (деревня с 3 NPC) + Dungeon.

## Сюжет-пример

Деревня атакована гоблинами. Староста просит игрока:
1. Разведать пещеру (подняться на холм, осмотреть вход).
2. Принести от NPC-кузнеца меч.
3. Зачистить пещеру (5 гоблинов + босс).
4. Вернуться и получить награду.

Побочные:
- Найти потерянную кошку бабки.
- Помочь жене крестьянина.

## План (компактный)

### Системы (собираем из Модуля 13)

- **BP_InventoryComponent** на Character.
- **BP_QuestComponent** на Character (или Manager).
- **BP_DialogManager** (Subsystem или actor).
- **BP_SaveGame**.
- **BPI_Interactable** (единая интеракция).

### Combat

- IA_Attack (LMB) → Play AnimMontage (slash).
- Во время атаки — AnimNotify → Sphere Trace вокруг меча → Apply Damage к врагам в зоне.
- **Block** (RMB): уменьшает входящий урон.
- Stamina: атака / блок стоит Stamina, регенерация.

### Enemies

- **BP_Goblin**: слабый, быстрый. 50 HP. BT: Patrol → Detect (sight) → Chase → Attack (ближний удар).
- **BP_GoblinChief** (боссик): 300 HP, 2 атаки (прямой удар + прыжковый), более сложный BT (решает что делать по дистанции).

### UI

- **HUD**: HP, Stamina, Level/XP, Quest tracker (активный квест).
- **Inventory** (Tab).
- **Dialog** UI.
- **Pause** + Save/Load menu.
- **Quest Log** (Q).

### Quests

Struct `FQuestStep` (Description, Type, Target, Progress, Required).
Struct `FQuestDefinition` (Title, Steps array, Rewards).
Manager listens to:
- Enemy death (Event Dispatcher) — Kill objectives.
- Zone enter (Trigger Box) — Reach objectives.
- Item collect (Inventory changed) — Collect objectives.
- Dialog choice — TalkToNPC objectives.

### Dialog

Data Table of FDialogLine. DialogManager читает, пробегает связанные Id, показывает в WBP_Dialog. Выбор → NextId или quest action.

### Save/Load

Save:
- Player: location, HP, level, XP, inventory, equipment.
- Quest state: active, progress, completed.
- World: какие враги уже убиты (по GUID или именам).
- Position of key objects.

Load: обратный процесс.

### Level Design

**Village (30×30 м)**:
- 5–7 домиков (Megascans — medieval).
- Центр с фонтаном или деревом.
- 3 NPC: Старейшина, Кузнец, Жена (у каждого — портрет + диалог).
- Выход в Dungeon (через триггер — Open Level).

**Cave (50×50 м)**:
- Вход.
- 3–4 зала с гоблинами.
- Финальная арена с боссом.
- Сундук с наградой.

### Optimization

- World Partition либо Level Streaming для village ↔ cave.
- Nanite на большинстве пропсов.
- Lumen.

### Polish

- Music: спокойный lute в деревне, drums в пещере.
- Weather: лёгкий туман.
- Kill feed (опционально).
- Loot drops из врагов (Pickup).
- Screenshots + короткое видео-демо.

## Milestones (по неделям, ~4 недели)

### Неделя 1: Fundament
- Character + combat + AnimMontages.
- Enemy basic (1 тип) с BT.
- HP/Stamina UI.

### Неделя 2: Systems
- Inventory + UI.
- Interaction system.
- Dialog system + 1 NPC.

### Неделя 3: Quests
- Quest system.
- Главный квест (3 шага) + 1 побочный.
- Save/Load (полный).

### Неделя 4: Content & Polish
- Dungeon level.
- Boss.
- Music, VFX, polish.
- Package & test.

## Расширения

- **Level up + skill tree**.
- **Crafting** (у кузнеца).
- **Экономика** — золото, покупка-продажа.
- **Компаньон** (NPC, идущий за игроком).
- **Day/Night cycle** с изменением NPC поведения.

## Проверка

- [ ] Главный квест проходится от начала до конца.
- [ ] Все диалоги работают.
- [ ] Save/Load сохраняет состояние квестов и инвентаря.
- [ ] Боевая система — играбельна и весела (fun test).
- [ ] Собран .exe, протестирован минимум 2 людьми.

## Это твоё первое серьёзное портфолио

Запиши:
- **Gameplay trailer** (2–3 мин, ключевые моменты).
- **Screenshots** (8–10 штук, разнообразных).
- **Devlog post** на itch.io с описанием сделанных систем.

Можешь **показывать работодателю** или на геймдев-форумах. Это уровень джуниора/мидла.

## Что ты изучил

- Интеграция нескольких сложных систем.
- Архитектура Quest + Dialog + Inventory.
- AI Behavior Trees в реальной игре.
- Save/Load сложного состояния.
- Управление бюджетом времени большого проекта.

## Следующий шаг

[Capstone](./capstone.md) — твой собственный финал.
