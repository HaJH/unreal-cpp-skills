# UE Coding Standards

## Naming Conventions (NC)

### Type Prefixes (required — enforced by UnrealHeaderTool)

| Prefix | Type | Example |
|--------|------|---------|
| `A` | AActor subclass | `AMyCharacter` |
| `U` | UObject subclass (non-Actor) | `UHealthComponent` |
| `F` | Plain class/struct | `FVector`, `FPlayerData` |
| `I` | Interface | `IInteractable` |
| `E` | Enum | `EGameState` |
| `T` | Template | `TArray<T>` |
| `S` | Slate widget | `SButton` |
| `C` | Concept (C++20) | `CMovable` |

### Variable/Function Naming

- **PascalCase** for everything. No underscores.
- **Boolean**: `b` prefix — `bIsAlive`, `bCanJump`. Avoid negated names.
- **Functions**: Start with verb — `SpawnEnemy()`, `GetHealth()`, `IsAlive()`.
- **Out params**: `Out` prefix — `GetBounds(FVector& OutMin, FVector& OutMax)`.
- **Boolean Out**: `bOut` — `TryGetValue(bool& bOutFound, int32& OutValue)`.
- **Template params**: `In` prefix — `template<typename InElementType>`.
- **Macros**: `UE_` prefix, ALL_CAPS — `UE_MY_MACRO`.
- **File names**: No prefix — `Scene.h`, not `UScene.h`.
- **US English**: `Color`, `Armor`, `Optimize`.

## Formatting (SF)

```cpp
// Braces: Allman style (new line)
void MyFunction()
{
    if (Condition)
    {
        DoSomething();
    }
    else
    {
        DoOther();
    }
}
```

- **Indentation**: Tabs (size 4). Spaces only for alignment.
- **`#pragma once`** in every header (no include guards).
- **Braces on ALL** if/else blocks, even single-line.
- **One variable** declaration per line.
- **Own header first** in .cpp: `#include "MyClass.h"`.
- **No `using namespace`** in headers (Unity build).
- **Prefer forward declarations** over includes in headers.
- **auto**: `auto*` for pointers; explicit type when ambiguous.
- **switch fall-through**: comment `// falls through`.

## Error Handling (no exceptions)

```cpp
// check — crash in dev builds. "Must never happen."
check(Actor != nullptr);
checkf(Health > 0.f, TEXT("Health: %f"), Health);
checkSlow(IsValidIndex(Index)); // debug builds only

// ensure — log + continue. "Shouldn't happen but recoverable."
if (!ensure(Component != nullptr))
{
    return;
}
ensureMsgf(Value > 0, TEXT("Value was %d"), Value);
ensureAlways(Condition); // logs every time

// verify — expression always evaluated, assertion only in dev.
verify(Array.Remove(Item) > 0);
```

| Macro | Crashes | Evaluated in Shipping | When to Use |
|-------|---------|----------------------|-------------|
| `check` | Yes (dev) | No | Invariants, must-never-fail |
| `ensure` | No | No | Recoverable unexpected state |
| `verify` | No | Yes (expr only) | Side-effect expressions |

## UE Types Quick Reference (UE)

### Containers
```cpp
TArray<T>    // dynamic array
TMap<K,V>    // hash map
TSet<T>      // set
```

### Strings
```cpp
FString  // mutable, TEXT() required
FName    // immutable, fast comparison (tags/IDs)
FText    // localizable (UI)
```

### Delegates
```cpp
DECLARE_MULTICAST_DELEGATE_OneParam(FOnEvent, float);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnEventBP, float, Value);  // Blueprint
```

### Blueprint Exposure
```cpp
UFUNCTION(BlueprintCallable)           // callable
UFUNCTION(BlueprintPure)               // pure function
UFUNCTION(BlueprintImplementableEvent) // BP impl
UFUNCTION(BlueprintNativeEvent)        // C++ + BP impl

UPROPERTY(EditAnywhere, BlueprintReadWrite)
UPROPERTY(VisibleAnywhere, BlueprintReadOnly)
```

### Asset References
```cpp
UTexture2D* Texture;              // hard ref (always loaded)
TSoftObjectPtr<UTexture2D> Soft;  // soft ref (deferred)
```

### Logging
```cpp
UE_LOG(LogTemp, Log, TEXT("Message"));
UE_LOG(LogTemp, Warning, TEXT("Value: %f"), Value);
UE_LOG(LogTemp, Error, TEXT("Failed: %s"), *Name);
```

### Timers
```cpp
FTimerHandle Handle;
GetWorld()->GetTimerManager().SetTimer(Handle, this, &AClass::Func, 1.0f, true);
GetWorld()->GetTimerManager().ClearTimer(Handle);
```
