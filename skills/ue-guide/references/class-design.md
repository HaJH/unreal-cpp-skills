# Class Design: UPROPERTY, UFUNCTION, Lifecycle, Constructor

## UPROPERTY Specifiers

### Access

| Specifier | Editor | Runtime |
|-----------|--------|---------|
| `EditAnywhere` | Editable on instances + defaults | — |
| `EditDefaultsOnly` | Editable on defaults only | — |
| `EditInstanceOnly` | Editable on instances only | — |
| `VisibleAnywhere` | Read-only in editor | — |
| `BlueprintReadWrite` | — | BP read + write |
| `BlueprintReadOnly` | — | BP read only |

### Common Combinations

```cpp
// Editable in editor, accessible in BP
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Stats")
float MaxHealth = 100.f;

// Read-only display, BP read
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "State")
float CurrentHealth;

// Class default only, not in BP
UPROPERTY(EditDefaultsOnly, Category = "Config")
TSubclassOf<AActor> ProjectileClass;

// Private but BP accessible
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components",
          meta = (AllowPrivateAccess = "true"))
UHealthComponent* HealthComp;
```

### Meta Specifiers

```cpp
// Clamp value range
UPROPERTY(EditAnywhere, meta = (ClampMin = "0.0", ClampMax = "100.0"))
float Speed;

// Conditional editing
UPROPERTY(EditAnywhere)
bool bUseCustomSpeed;

UPROPERTY(EditAnywhere, meta = (EditCondition = "bUseCustomSpeed"))
float CustomSpeed;

// Display name override
UPROPERTY(EditAnywhere, meta = (DisplayName = "Movement Speed"))
float Speed;
```

## UFUNCTION Specifiers

```cpp
// Callable from BP
UFUNCTION(BlueprintCallable, Category = "Combat")
void Attack();

// Pure function (no side effects, no exec pin in BP)
UFUNCTION(BlueprintPure, Category = "Stats")
float GetHealthPercent() const;

// BP can implement (no C++ body)
UFUNCTION(BlueprintImplementableEvent, Category = "Events")
void OnLevelUp();

// C++ default + BP override
UFUNCTION(BlueprintNativeEvent, Category = "Events")
void OnDamaged(float Damage);
// Implement as: void OnDamaged_Implementation(float Damage);

// Exec command (console)
UFUNCTION(Exec)
void DebugSetHealth(float Value);
```

## Abstract UCLASS: `PURE_VIRTUAL`, not `= 0`

**A UCLASS-derived UObject must never declare a C++ pure virtual (`= 0`).** UHT emits a
`__DefaultConstructor` for every UCLASS and placement-news the type in it to build the CDO. A
C++ abstract type cannot be instantiated, so the generated `.gen.cpp` fails to compile.

`UCLASS(Abstract)` does not rescue this — it blocks `NewObject`/placement in the editor, not CDO
creation. The two specifiers are unrelated: one is a UE-level spawn flag, the other is a C++
language property.

```cpp
// BAD -- .gen.cpp: "cannot instantiate abstract class"
UCLASS(Abstract)
class UMyModule : public UObject
{
    GENERATED_BODY()
public:
    virtual void Apply(const FContext& Context) const = 0;
};

// GOOD -- macro supplies a body, so the class stays concrete for the CDO
UCLASS(Abstract)
class UMyModule : public UObject
{
    GENERATED_BODY()
public:
    virtual void Apply(const FContext& Context) const
        PURE_VIRTUAL(UMyModule::Apply, );
};

// With a return value, the second argument supplies it
virtual float ExtractMetric(const IUnit* Unit) const
    PURE_VIRTUAL(UMyStrategy::ExtractMetric, return 0.f;);
```

`PURE_VIRTUAL` expands to a body that calls `LowLevelFatalError`, so a derived class that forgets
to override still fails loudly — at first call rather than at compile time.

**Interfaces are the exception.** The `I`-class of a `UINTERFACE` pair is a plain C++ class with no
CDO of its own, so `= 0` there is the normal idiom and is what you want:

```cpp
class IMyInterface
{
    GENERATED_BODY()
public:
    virtual AActor* GetTarget() const = 0;   // fine -- I-class, not a UCLASS
};
```

### Enforcing "subclass must not inherit this API"

If the goal is to stop a particular subclass from receiving a method at all, `PURE_VIRTUAL` is the
wrong tool — it is a runtime trap. Split the hierarchy instead so the method is not in that
subclass's base, and the misuse fails to compile.

### Pitfalls

- Reaching for `UCLASS(Abstract)` expecting it to permit `= 0`. It does not.
- Omitting the trailing `;` inside `PURE_VIRTUAL`'s second argument for non-void returns
  (`PURE_VIRTUAL(F, return 0.f;)` — the `;` belongs inside).
- Forgetting that the macro's first argument is only a diagnostic string; a stale name there
  survives renames silently.

## Actor Lifecycle

```
Constructor (CDO)
  → CreateDefaultSubobject, set defaults
  → NO world access, NO gameplay logic

PostInitializeComponents
  → Components initialized, can configure interactions

BeginPlay
  → World ready, gameplay starts
  → Call Super::BeginPlay() first

Tick (every frame, if enabled)
  → PrimaryActorTick.bCanEverTick = false by default

EndPlay
  → Cleanup before destroy
  → Call Super::EndPlay(EndPlayReason) last
```

### Key Rules

- **Constructor**: Only `CreateDefaultSubobject`, set default values. No `GetWorld()`, no `SpawnActor`.
- **BeginPlay**: Safe for gameplay init. Always call `Super::BeginPlay()`.
- **Tick**: Disable by default. Enable only when needed.
- **EndPlay**: Clear timers, unbind delegates, release resources.

## Component Lifecycle

```
Constructor
  → Set defaults, PrimaryComponentTick settings

InitializeComponent (if bWantsInitializeComponent = true)
  → After all components registered

BeginPlay
  → After owning Actor's BeginPlay

TickComponent (if enabled)

EndPlay / DestroyComponent
```

## Constructor Patterns

### Actor Constructor

```cpp
AMyActor::AMyActor()
{
    PrimaryActorTick.bCanEverTick = false; // disable tick by default

    SceneRoot = CreateDefaultSubobject<USceneComponent>(TEXT("Root"));
    RootComponent = SceneRoot;

    MeshComp = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("Mesh"));
    MeshComp->SetupAttachment(RootComponent);
}
```

### Default Member Initialization

```cpp
class AMyActor : public AActor
{
    float Health = 100.f;        // prefer in-class defaults
    int32 Level = 1;
    bool bIsAlive = true;
    FString Name = TEXT("");
    TArray<int32> Inventory;     // default-constructed (empty)
};
```

### Initializer List Order

```cpp
// Must match declaration order
FMyClass::FMyClass(int32 InA, int32 InB)
    : First(InA)    // declared first
    , Second(InB)   // declared second
{
}
```

### Rule of Zero / Five

- **Rule of Zero**: If default copy/move/destructor work, don't define any.
- **Rule of Five**: If you define one of {destructor, copy ctor, copy assign, move ctor, move assign}, define or `=delete` all five.

```cpp
// Rule of Zero — preferred
struct FSimpleData
{
    int32 Value;
    FString Name;
};

// Rule of Five — when needed
class FResourceHolder
{
public:
    FResourceHolder();
    ~FResourceHolder();
    FResourceHolder(const FResourceHolder&) = delete;
    FResourceHolder& operator=(const FResourceHolder&) = delete;
    FResourceHolder(FResourceHolder&&) noexcept;
    FResourceHolder& operator=(FResourceHolder&&) noexcept;
};
```

### explicit Constructors

Single-argument constructors must be `explicit` to prevent implicit conversion:

```cpp
class FDamageAmount
{
    float Amount;
public:
    explicit FDamageAmount(float InAmount) : Amount(InAmount) {}
};
```
