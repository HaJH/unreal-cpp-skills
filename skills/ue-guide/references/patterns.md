# Patterns: Delegate, Interface, Cast, Smart Pointer, Container, Enum

## Delegate

### Declaration

```cpp
// Single-cast
DECLARE_DELEGATE(FOnSimple);
DECLARE_DELEGATE_OneParam(FOnDamage, float);
DECLARE_DELEGATE_RetVal(bool, FCanActivate);

// Multi-cast
DECLARE_MULTICAST_DELEGATE(FOnGameStarted);
DECLARE_MULTICAST_DELEGATE_OneParam(FOnHealthChanged, float);
DECLARE_MULTICAST_DELEGATE_TwoParams(FOnScoreChanged, int32, const FString&);

// Dynamic (Blueprint-exposed)
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnHealthChangedDynamic, float, NewHealth);
```

### Binding

```cpp
// UObject (auto-cleanup on destroy)
Delegate.AddUObject(this, &UMyClass::HandleEvent);

// Lambda
Delegate.AddLambda([this](float Value) { Update(Value); });

// Raw (manual unbind required!)
FDelegateHandle Handle = Delegate.AddRaw(this, &FMyClass::OnEvent);

// Blueprint-exposed
UPROPERTY(BlueprintAssignable, Category = "Events")
FOnHealthChangedDynamic OnHealthChanged;
```

### Unbinding

```cpp
Delegate.Remove(Handle);
Delegate.RemoveAll(this);
```

## Interface

### Definition

```cpp
// UE interface (supports Cast, Blueprint)
UINTERFACE(MinimalAPI)
class UDamageable : public UInterface
{
    GENERATED_BODY()
};

class IDamageable
{
    GENERATED_BODY()
public:
    virtual float TakeDamage(float Amount) = 0;
    virtual bool IsAlive() const { return true; } // default impl OK
};
```

### Checking & Calling

```cpp
// Preferred: TryGetInterface / Implements
if (Actor->Implements<UDamageable>())
{
    IDamageable::Execute_TakeDamage(Actor, 10.f);
}

// Cast-based
if (IDamageable* Damageable = Cast<IDamageable>(Actor))
{
    Damageable->TakeDamage(10.f);
}
```

**Never store interface raw pointers as members** — store the Actor/UObject instead:
```cpp
// Bad
IDamageable* Target; // GC can't track this

// Good
UPROPERTY()
TWeakObjectPtr<AActor> TargetActor;
```

## Cast

```cpp
// Safe cast (returns nullptr on failure)
AMyCharacter* Character = Cast<AMyCharacter>(Actor);

// Checked cast (crashes on failure in dev builds)
AMyCharacter* Character = CastChecked<AMyCharacter>(Actor);

// Interface cast
IDamageable* Damageable = Cast<IDamageable>(Actor);

// Class check
if (Actor->IsA<AMyCharacter>()) { }
if (Actor->IsA(AMyCharacter::StaticClass())) { }
```

Prefer interface-based access over concrete class casts.

## Smart Pointer

### For non-UObject types only (UObject uses GC via UPROPERTY)

```cpp
// Shared ownership
TSharedPtr<FMyData> Shared = MakeShared<FMyData>();
TSharedRef<FMyData> Ref = MakeShared<FMyData>(); // never null

// Weak reference (break cycles)
TWeakPtr<FMyData> Weak = Shared;
if (TSharedPtr<FMyData> Pinned = Weak.Pin()) { /* valid */ }

// Exclusive ownership
TUniquePtr<FResource> Unique = MakeUnique<FResource>();
TUniquePtr<FResource> Moved = MoveTemp(Unique); // transfer

// For UObject weak references
UPROPERTY()
TWeakObjectPtr<AActor> WeakActor;
```

| Type | Use Case |
|------|----------|
| `TSharedPtr/Ref` | Non-UObject shared ownership |
| `TWeakPtr` | Break cycles, caches, observers |
| `TUniquePtr` | Non-UObject exclusive ownership |
| `UPROPERTY()` | UObject — always use GC |
| `TWeakObjectPtr` | UObject weak reference |

## Container

```cpp
// TArray
TArray<AActor*> Actors;
Actors.Add(Actor);
Actors.AddUnique(Actor);
Actors.Reserve(100);
Actors.RemoveAtSwap(i); // fast unordered removal

// Reverse removal pattern
for (int32 i = Actors.Num() - 1; i >= 0; --i)
{
    if (ShouldRemove(Actors[i]))
        Actors.RemoveAtSwap(i);
}

// TMap
TMap<FString, int32> Scores;
Scores.Add(TEXT("Player1"), 100);
if (int32* Score = Scores.Find(TEXT("Player1")))
    *Score += 10;

// TSet
TSet<AActor*> UniqueActors;
UniqueActors.Add(Actor);

// Range-for (preferred)
for (AActor* Actor : Actors) { }
for (const auto& [Key, Value] : Scores) { }
```

## Enum

```cpp
UENUM(BlueprintType)
enum class EGameState : uint8
{
    MainMenu,
    Playing,
    Paused,
    GameOver
};

// Bit flags
UENUM(BlueprintType, Meta = (Bitflags, UseEnumValuesAsMaskValuesInEditor = "true"))
enum class EAbilityFlags : uint8
{
    None      = 0,
    CanDash   = 1 << 0,
    CanJump   = 1 << 1,
    CanFly    = 1 << 2
};
ENUM_CLASS_FLAGS(EAbilityFlags);
```

Always use `enum class` (not plain `enum`). Always specify underlying type (`:uint8`).
