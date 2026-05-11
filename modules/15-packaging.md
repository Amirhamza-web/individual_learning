# Модуль 15: Packaging & Publishing

**Время:** 4–6 часов
**Цель:** Собрать .exe, который запускается у друга. Знать, как выложить на itch.io.

## Перед сборкой

1. **Удали test-уровни** из Project Settings → Packaging → List of maps to include.
2. **Назначь Default Map** и **Game Default Map** в Project Settings → Maps & Modes.
3. **Проверь Game Mode** — правильный ли выбран по умолчанию.
4. **Отключи Debug-актёров**, Print String с отладочными сообщениями.
5. **Запусти Standalone** (Play → Standalone) — это ближе к финалу, чем PIE.

## Project Settings перед packaging

### Description

Project Settings → **Description**:
- Company Name.
- Homepage.
- Copyright/Trademarks.
- Project Name, Version.

### Packaging

Project Settings → **Packaging**:
- **Build Configuration**: Shipping (для релиза).
- **For Distribution** ✅ если планируешь публикацию.
- **Use Pak File** ✅.
- **Use Io Store** ✅.
- **Cook everything in the project** — если хочешь все ассеты. Или укажи List of maps.

### Maps & Modes

- **Default GameMode**: твой GM.
- **Editor Startup Map** / **Game Default Map** — что грузится при запуске (обычно Main Menu).

## Сборка

**Platforms → Windows → Package Project**.

Выбери папку → подожди 5–30 минут (зависит от размера).

Готово: `YourGame.exe` + папка данных.

## Cooking vs Packaging

- **Cook** — конвертация ассетов в платформо-специфичный формат.
- **Package** — упаковка в .pak + генерация exe.

Обычно делаются вместе. «Cook content for Windows» — первый шаг.

## Размер билда

Нормально:
- Простой прототип: 500 МБ – 2 ГБ.
- Небольшая игра: 2–10 ГБ.
- Крупная: 20+ ГБ.

**Как уменьшить:**
- Удали Starter Content, если не используешь.
- Удали неиспользуемые ассеты (Tools → Audit → Fix Up Redirectors + Delete Unused).
- Compress Shaders.
- Unreal Engine Content Cleanup Tool.

## Тестирование билда

1. Запусти `YourGame.exe` у себя. Работает?
2. Скопируй папку на другой ПК — работает?
3. Архив в .zip → дай другу.

**Частые ошибки:**
- Недостающие DLL → обычно автоматически включается `_Prerequisites`.
- Отсутствующий уровень → проверь List of maps to include.
- Чёрный экран → не задан Game Default Map.

## Логирование в билде

В билде нет консоли по умолчанию. Для логов:
- Project Settings → Logs → Include Debug Files ✅.
- Логи появляются в `%LOCALAPPDATA%/YourGame/Saved/Logs/`.
- Запуск с `-log` покажет консоль.

## Publishing platforms

### itch.io (рекомендую старт)

1. Создай аккаунт на [itch.io](https://itch.io/).
2. Create new project → Game.
3. Zip папку билда → upload (Windows executable).
4. Выбери Pricing (Free или Pay what you want).
5. Cover image (600×450 или больше), Screenshots, Description.
6. Publish.

Отлично для прототипов, геймджемов и первого релиза. Нет процесса модерации.

### Steam

- Регистрация Steamworks — **$100** за право размещения.
- Нужен SteamSDK + интеграция.
- Модерация и настройка магазина занимают недели.
- Оставь на потом, когда будет серьёзная игра.

### Epic Games Store

Более строгая модерация. Также требует заявку.

## Проверка для релиза

- [ ] Main menu работает.
- [ ] Можно выйти из игры (Quit Game).
- [ ] Управление интуитивно (показана схема).
- [ ] Нет «тестовых» ассетов.
- [ ] Нет debug Print String.
- [ ] Звук: не слишком громкий.
- [ ] Фул-скрин/windowed — переключение работает.
- [ ] Разрешение экрана адаптируется (тест на 1080p / 1440p / 4K).
- [ ] Сохранения работают.
- [ ] FPS держится хотя бы 30 на среднем ПК.

## Обновления

При каждом обновлении:
- Version в Project Settings → Description → Version.
- Changelog на itch.io.
- Перезалей архив, itch обновит ссылку.

## Практика

### Финальное задание (2–3 часа)
Собери **любой свой проект** (подойдёт Rolling Ball для начала).
- Packaging for Shipping.
- Test на своём ПК.
- Загрузи на itch.io (как Unlisted или Public).
- Поделись ссылкой с одним человеком.

**Это важный шаг.** Многие «геймдевы» годами делают, но ни разу не релизят. Ты уже умеешь релизить.

## Ресурсы

- [Unreal Engine Packaging Docs](https://docs.unrealengine.com/5.3/en-US/packaging-unreal-engine-projects/)
- [itch.io Developer Docs](https://itch.io/docs/creators/getting-started)

## Следующий шаг

[Модуль 16: C++ (опционально)](./16-cpp-optional.md) — или сразу к [Capstone-проекту](../projects/capstone.md).
