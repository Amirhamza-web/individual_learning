# Модуль 10: UI и HUD (интерфейсы)

**Время:** 10–15 часов
**Цель:** Делать главное меню, HUD (полоска здоровья, счёт), инвентарь, паузу.

## UMG (Unreal Motion Graphics)

UI в UE делается через **Widget Blueprints** — виджеты, похожие на веб-страницы.

## Создаём первый виджет

1. Content Browser → ПКМ → **User Interface → Widget Blueprint**.
2. Выбери **User Widget**. Назови `WBP_HUD`.
3. Двойной клик — открылся UMG Designer.

### Структура окна

- **Designer** / **Graph** — переключатель вкладок (как Viewport/EventGraph в BP).
- Слева: **Palette** (все типы виджетов) и **Hierarchy** (дерево).
- Центр: **Canvas** (рабочая область).
- Справа: **Details** (настройки выбранного).

### Базовые виджеты

- **Canvas Panel** — корневой контейнер со свободным размещением.
- **Horizontal Box / Vertical Box** — контейнеры с автораскладкой.
- **Grid Panel** — сетка.
- **Text** — текст.
- **Image** — картинка.
- **Button** — кнопка.
- **Progress Bar** — полоска.
- **Border** — фон с отступами.

## Pivot, Anchor, Alignment

**Якорь (Anchor)** — к какой стороне экрана прикреплён виджет.
- Правый верх → виджет всегда справа сверху, независимо от разрешения.
- Растянут по всей горизонтали → ширина будет равна экрану.

**Alignment** — где «точка отсчёта» виджета (0,0 — левый верх; 0.5, 0.5 — центр).

Для **корректной адаптивности** правильно настраивай anchors.

## HUD: полоска здоровья

1. В `WBP_HUD`:
   - Canvas Panel → Progress Bar → anchor левый нижний угол.
   - Назови `HP_Bar`, отметь **Is Variable** ✅.
2. Graph:
   - Функция `UpdateHealth(Current float, Max float)`: Current / Max → Set Percent у HP_Bar.
3. В Player Character:
   - При BeginPlay → **Create Widget (WBP_HUD) → Add to Viewport** → сохрани ссылку в переменную `HUDRef`.
   - При изменении здоровья → `HUDRef.UpdateHealth(CurrentHP, MaxHP)`.

## Главное меню

1. Создай уровень `MainMenu` (пустой).
2. В нём — BP_MainMenuGameMode с простой логикой:
   - BeginPlay → Create Widget `WBP_MainMenu` → Add to Viewport.
   - Set Input Mode UI Only, Show Mouse Cursor ✅.
3. `WBP_MainMenu`:
   - Vertical Box с кнопками: Play, Options, Quit.
   - OnClicked Play → **Open Level (ByName)** `FirstLevel`.
   - OnClicked Quit → **Quit Game**.

## Пауза

1. Создай `WBP_PauseMenu`.
2. В Player: Input Action **IA_Pause** (Esc) → Create Widget → Add to Viewport.
3. **Set Game Paused (true)**.
4. Кнопка Resume → Set Game Paused (false) → Remove from Parent.

## Анимация виджетов

В UMG Designer снизу есть **Animations** panel. Создай анимацию → добавь Track для виджета → поменяй его свойство на таймлайне.

В Graph: **Play Animation** (reference на анимацию, mode Forward/Reverse).

## Слоты и разметка

**Scale Box** — автомасштабирует содержимое.
**Size Box** — фиксированный размер.
**Overlay** — виджеты друг на друге.

Для **адаптивности** юзай комбинации Horizontal/Vertical Box + Scale Box.

## Binding (осторожно)

В Details виджета можно **Bind** свойство на функцию: значение будет пересчитываться каждый кадр. **Удобно, но дорого**. Предпочти явный вызов `Update...`.

## Shared UI и HUD класс

**GameMode → HUD Class**: старый способ, в UE5 обычно используется просто Create Widget из Character / Controller.

## Локализация (краем глаза)

Весь текст пиши через **Text**, а не String. Text имеет **Namespace + Key** — система локализации их переводит. В Loc Dashboard (Window → Localization Dashboard) можно собрать таблицу переводов.

## Практика

### Упражнение 1: Полный HUD (3 часа)
- HP бар, Stamina бар.
- Счёт (Text).
- Иконка текущего оружия.
- Адаптивность: проверь на 16:9 и 21:9.

### Упражнение 2: Main Menu + Options (3 часа)
- Главное меню с 3 кнопками.
- Options: ползунок громкости → применяется к Audio Component или Sound Class.
- Back возвращает в главное.

### Упражнение 3: Inventory UI (3 часа)
- Сетка 4×4.
- В каждом слоте — иконка предмета и кол-во.
- При клике — popup с описанием.

### Упражнение 4: Диалог с NPC (2 часа)
- WBP_Dialog с портретом, именем, текстом и кнопками ответов.
- Связан с Data Table диалогов (Id → реплика → варианты ответа → следующая Id).

## Ресурсы

- [UMG Docs](https://docs.unrealengine.com/5.3/en-US/umg-ui-designer-for-unreal-engine/)
- YouTube: **Matt Aspland** — много UMG-туториалов.

## Следующий шаг
[Модуль 11: Audio](./11-audio.md)
