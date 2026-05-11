# Модуль 16: C++ (опциональный)

**Время:** 40–60 часов (это отдельный большой путь)
**Цель:** Понимать, когда и зачем писать C++ в UE. Уметь создавать простые классы и интегрировать с Blueprint.

## Нужен ли тебе C++?

**Ты можешь сделать коммерческую игру целиком на Blueprints.** Примеры успешных игр: **Kingdom Come: Deliverance**, **Hellblade 2** использует C++, но очень многие AA и инди — в основном BP.

### Когда C++ действительно нужен

- Тяжёлые вычислительные системы (свой pathfinding, процедурная генерация, сетевой код).
- Глубокая интеграция с плагинами.
- Работа в студии, где кодовая база на C++.
- Когда BP становится «огромной кашей» из 500 нод в одной функции.

### Когда можно без C++

- Одиночные инди-прототипы.
- Визуальные новеллы, симуляторы, пазлы.
- Большинство RPG, шутеров, стратегий на уровне хобби.

## С чего начать

**До** UE C++ — выучи **базовый C++** (лучше не через UE):
1. [learncpp.com](https://www.learncpp.com/) — проходи разделы 1–10 хотя бы.
2. Понятия: типы, указатели, ссылки, классы, наследование, шаблоны, умные указатели.
3. ~30–50 часов.

**Потом** — UE C++:
1. UE имеет свой диалект: макросы (`UCLASS`, `UPROPERTY`), **Garbage Collector**, `TObjectPtr`, `TArray`, `FString`.
2. Не стандартный C++, но основан на нём.

## Setup

1. **Visual Studio 2022 Community** (бесплатно) + Game Development with C++ workload + Unreal Engine installer.
2. В UE: **Tools → Refresh Visual Studio Project** или создать первый C++ класс — VS откроется автоматически.

## Первый класс C++

В UE редакторе: **Tools → New C++ Class → Actor → MyActor**.

UE создаст два файла:
- `MyActor.h` — объявление.
- `MyActor.cpp` — реализация.

### Минимальный пример

**MyActor.h**
```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "MyActor.generated.h"

UCLASS()
class MYPROJECT_API AMyActor : public AActor
{
    GENERATED_BODY()
public:
    AMyActor();

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float Health = 100.f;

    UFUNCTION(BlueprintCallable)
    void TakeDamage(float Amount);

protected:
    virtual void BeginPlay() override;
    virtual void Tick(float DeltaTime) override;
};
```

**MyActor.cpp**
```cpp
#include "MyActor.h"

AMyActor::AMyActor()
{
    PrimaryActorTick.bCanEverTick = true;
}

void AMyActor::BeginPlay()
{
    Super::BeginPlay();
    UE_LOG(LogTemp, Warning, TEXT("MyActor spawned with %f HP"), Health);
}

void AMyActor::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
}

void AMyActor::TakeDamage(float Amount)
{
    Health -= Amount;
    if (Health <= 0.f)
    {
        Destroy();
    }
}
```

После **Build** в VS → ассет `MyActor` появится в Content Browser. Создай **Blueprint Class** на его основе — получишь доступ к `Health` и `TakeDamage` из BP.

## Ключевые макросы

- `UCLASS()` — класс доступен Unreal Reflection.
- `USTRUCT()` — структура.
- `UENUM()` — перечисление.
- `UPROPERTY()` — переменная для Reflection (Editor, Replication, GC).
  - Флаги: `EditAnywhere`, `BlueprintReadWrite`, `VisibleAnywhere`, `Category`.
- `UFUNCTION()` — функция для Reflection.
  - Флаги: `BlueprintCallable`, `BlueprintPure`, `BlueprintImplementableEvent`.
- `GENERATED_BODY()` — обязательно внутри класса.

## Garbage Collector

В UE нет `delete` для UObject — за них отвечает GC.

- Удерживай ссылку на UObject через `UPROPERTY()` или `TObjectPtr<>`.
- Иначе GC может удалить, пока ты ещё используешь.

## Стандартные типы UE

- `FString` — строка.
- `FText` — локализованный текст.
- `FName` — короткий hashed идентификатор.
- `TArray<T>` — динамический массив.
- `TMap<K,V>` — словарь.
- `TSet<T>` — множество.
- `FVector`, `FRotator`, `FTransform` — математика.

## Blueprint ↔ C++

- `UFUNCTION(BlueprintCallable)` — зовётся из BP.
- `UFUNCTION(BlueprintImplementableEvent)` — объявляется в C++, реализуется в BP.
- `UFUNCTION(BlueprintNativeEvent)` — дефолт в C++, можно переопределить в BP.

**Паттерн:** тяжёлые/системные куски на C++, геймплей-настройки на BP.

## Ресурсы

- [Unreal Engine C++ Documentation](https://docs.unrealengine.com/5.3/en-US/programming-and-scripting/)
- Книга: **«Unreal Engine 5 C++ The Ultimate Game Developer's Handbook»** (Druckrey).
- Курс: [Stephen Ulibarri — Unreal Engine C++ Developer](https://www.udemy.com/course/unreal-engine-5-cpp-developer/) (платный, но качественный).
- YouTube: **Tom Looman** — много C++ контента высокого уровня.

## Путь развития

1. Неделя 1–2: базовый C++ (learncpp.com).
2. Неделя 3: первый Actor в UE C++.
3. Неделя 4: Character, Component, GameMode на C++.
4. Неделя 5–8: перепиши одну из своих систем (например, Inventory) с BP на C++.
5. Дальше: Gameplay Ability System, Subsystems, Replication.

## Важный совет

**Не переписывай всё на C++ из-за моды.** Определи конкретное узкое место, которое BP не тянет, — и переписывай только его.

Игра на чистых Blueprints, которую доделали и выпустили, **лучше** игры на C++, которую пишут 3 года.

## Следующий шаг

Твоя задача закончена — у тебя есть все инструменты. Теперь:
- Делай [Capstone](../projects/capstone.md).
- Релизь.
- Продолжай изучать по интересам.
