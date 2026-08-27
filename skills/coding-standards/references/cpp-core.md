# C++ Core Standards

## Class Design (C)

```cpp
// struct: pure data (no invariants)
struct FPlayerStats
{
    float Health;
    float MaxHealth;
};

// class: behavior + invariants
class UHealthComponent
{
private:
    float Health;
    float MaxHealth;

public:
    void SetHealth(float Value) { Health = FMath::Clamp(Value, 0, MaxHealth); }
};

// Rule of Five: define one → define all
class FResource
{
public:
    FResource(const FResource&) = delete;
    FResource& operator=(const FResource&) = delete;
    FResource(FResource&&) noexcept;
    FResource& operator=(FResource&&) noexcept;
    ~FResource();
};

// Default member initialization
class FMyClass
{
    int32 Value = 0;
    FString Name = TEXT("");
public:
    FMyClass() = default;
};

// Single-argument constructors: explicit
explicit FDamageAmount(float Amount);

// Virtual destructor (polymorphic) or protected
class IInterface { public: virtual ~IInterface() = default; };
class Base { protected: ~Base() = default; };

// override keyword: required
void Update() override;
```

## Functions (F)

```cpp
// Parameter passing
void SetValue(float Value);                      // cheap type: by value
void SetName(const FString& Name);               // expensive type: const&
void UpdateHealth(float& Health);                 // in-out: non-const&
void TakeOwnership(TArray<int>&& Data);           // move: &&

// Return
FVector GetPosition() const;                     // value return
FHitResult PerformTrace(const FVector& Start);   // struct return

// Never return reference to local
// FString GetName() const;  // return by value

// Functions: short, single responsibility (one screen max)
```

## Const & Immutability (Con)

```cpp
// Default to const
const FVector Position = GetPosition();

// Member functions const
float GetHealth() const { return Health; }

// Parameters const
void Process(const AActor* Actor);
void Calculate(const FData& Data);

// constexpr: compile-time constants
constexpr float Pi = 3.14159265359f;
```

## Expressions & Statements (ES)

```cpp
// Always initialize
int32 Value = 0;
FVector Position = FVector::ZeroVector;

// Prefer {} initialization
FVector Pos{0.0f, 0.0f, 0.0f};

// nullptr (not NULL or 0)
AActor* Actor = nullptr;

// No const_cast

// No magic constants
constexpr float MinHealth = 0.0f;
if (Health <= MinHealth) { }

// Avoid narrowing conversions
int32 Value = static_cast<int32>(FloatValue);

// Prefer range-for
for (AActor* Actor : Actors) { }

// No goto
```

## Resource Management (R)

```cpp
// RAII
{
    FScopeLock Lock(&Mutex);
    // auto-release at scope exit
}

// Smart pointers (non-UObject)
TUniquePtr<FData> Data = MakeUnique<FData>();        // exclusive
TSharedPtr<FData> Shared = MakeShared<FData>();      // shared
TWeakPtr<FData> Weak = Shared;                       // weak

// UObject: UPROPERTY + GC
UPROPERTY()
UMyObject* Object;

// Prohibitions: no new/delete, no malloc/free
// Use TArray, TUniquePtr, NewObject
```

## Performance (Per)

```cpp
// Profile first, optimize later
// Focus on per-frame code
// Algorithm improvement > micro-optimization
// Consider data locality, cache-friendly access

// Contiguous memory
TArray<FVector> Positions;  // good
// vs TArray<FParticle*> Particles;  // pointer chasing
```

## Concurrency (CP)

```cpp
// Avoid data races
TAtomic<int32> Counter;
FCriticalSection Mutex;
FScopeLock Lock(&Mutex);

// Task-based
AsyncTask(ENamedThreads::GameThread, []() { });

// Parallel
ParallelFor(Num, [](int32 Index) { });

// No busy waiting
// No calling unknown code while holding locks (deadlock risk)
```
