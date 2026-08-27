# Gameplay: Tag, Timer, Subsystem, Component

## GameplayTag

### Definition

```ini
; Config/Tags/GameTags.ini
[/Script/GameplayTags.GameplayTagsSettings]
+GameplayTagList=(Tag="Status.Burning",DevComment="")
+GameplayTagList=(Tag="Ability.Fireball",DevComment="")
```

```cpp
// Native macro (header)
UE_DECLARE_GAMEPLAY_TAG_EXTERN(TAG_Status_Burning);

// Native macro (cpp)
UE_DEFINE_GAMEPLAY_TAG(TAG_Status_Burning, "Status.Burning");
```

### Usage

```cpp
// Matching
FGameplayTag MyTag = FGameplayTag::RequestGameplayTag(FName("Status.Burning"));
bool bExact = TagA.MatchesTagExact(TagB);
bool bPartial = TagA.MatchesTag(TagB); // includes parent tags

// Container
FGameplayTagContainer Tags;
Tags.AddTag(MyTag);
Tags.HasTag(MyTag);
Tags.HasAny(OtherContainer);
Tags.HasAll(RequiredTags);

// Query
FGameplayTagQuery Query = FGameplayTagQuery::MakeQuery_MatchAllTags(RequiredTags);
bool bMatch = Query.Matches(Tags);
```

## Timer

```cpp
FTimerHandle TimerHandle;

// One-shot (1 second delay)
GetWorld()->GetTimerManager().SetTimer(
    TimerHandle, this, &AMyActor::OnTimer, 1.0f, false);

// Repeating (every 1 second)
GetWorld()->GetTimerManager().SetTimer(
    TimerHandle, this, &AMyActor::OnTick, 1.0f, true);

// Lambda
GetWorld()->GetTimerManager().SetTimer(
    TimerHandle,
    [this]() { UE_LOG(LogTemp, Log, TEXT("Fired!")); },
    2.0f, false);

// Delayed start (repeat every 1s, start after 5s)
GetWorld()->GetTimerManager().SetTimer(
    TimerHandle, this, &AMyActor::OnTick, 1.0f, true, 5.0f);

// Control
GetWorld()->GetTimerManager().ClearTimer(TimerHandle);
GetWorld()->GetTimerManager().PauseTimer(TimerHandle);
GetWorld()->GetTimerManager().UnPauseTimer(TimerHandle);
bool bActive = GetWorld()->GetTimerManager().IsTimerActive(TimerHandle);
float Remaining = GetWorld()->GetTimerManager().GetTimerRemaining(TimerHandle);
```

Timers auto-cleanup on Actor destroy, but explicit clear is safer.

## Subsystem

```cpp
// Game Instance Subsystem — one per game instance
UCLASS()
class UMyGameSubsystem : public UGameInstanceSubsystem
{
    GENERATED_BODY()
public:
    virtual void Initialize(FSubsystemCollectionBase& Collection) override;
    virtual void Deinitialize() override;

    void DoSomething();
};

// Access
UMyGameSubsystem* Sub = GetGameInstance()->GetSubsystem<UMyGameSubsystem>();

// World Subsystem — one per world
UCLASS()
class UMyWorldSubsystem : public UWorldSubsystem
{
    GENERATED_BODY()
public:
    virtual void Initialize(FSubsystemCollectionBase& Collection) override;
};

// Access
UMyWorldSubsystem* Sub = GetWorld()->GetSubsystem<UMyWorldSubsystem>();

// Local Player Subsystem
UMyLocalPlayerSubsystem* Sub = LocalPlayer->GetSubsystem<UMyLocalPlayerSubsystem>();
```

Subsystems are auto-created and destroyed with their outer object. No manual lifecycle management needed.

### Pitfall: module LoadingPhase for Blueprint-referenced subsystems

A custom subsystem's UCLASS must be registered **before** any content (Blueprint / widget) that references it loads. If the subsystem lives in its own Runtime module set to `LoadingPhase: "Default"` — the same phase game content loads in — editor startup can load the referencing Blueprint before the module registers the class. The BP's references then null out:

- `K2Node_GetSubsystem`: *"Invalid Subsystem Type must have a class specified."* (class reference cleared)
- `K2Node_CallFunction`: `FunctionReference` loses its `MemberParent`, so the call resolves against `self` and fails (*"Could not find a function named ... "*); pins become orphaned.

Tell-tale sign: nodes break on **every editor restart**, but re-wiring works mid-session (the module is loaded by then) — i.e. a load-order race, not a missing build.

**Fix:** set the module's `.uproject` `LoadingPhase` to `PreDefault` (or earlier) so its classes register before content loads, matching content-facing modules (e.g. `ArenaUserInterface`, `ArenaAudio`). Requires a full editor rebuild + project regeneration to take effect (Live Coding cannot add modules/classes). (HB-2548)

## Component

### Creating in Constructor (CDO)

```cpp
AMyActor::AMyActor()
{
    MeshComponent = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("Mesh"));
    RootComponent = MeshComponent;

    HealthComponent = CreateDefaultSubobject<UHealthComponent>(TEXT("Health"));
    HealthComponent->SetupAttachment(RootComponent);
}
```

### Runtime Creation

```cpp
void AMyActor::BeginPlay()
{
    Super::BeginPlay();

    UBoxComponent* Box = NewObject<UBoxComponent>(this);
    Box->SetupAttachment(RootComponent);
    Box->RegisterComponent();
}
```

### Custom Component

```cpp
UCLASS(ClassGroup=(Custom), meta=(BlueprintSpawnableComponent))
class UMyComponent : public UActorComponent
{
    GENERATED_BODY()
public:
    UMyComponent();
    virtual void BeginPlay() override;
    virtual void TickComponent(float DeltaTime, ELevelTick TickType,
        FActorComponentTickFunction* ThisTickFunction) override;
};
```

Disable tick by default: `PrimaryComponentTick.bCanEverTick = false;` in constructor.

## AnimNotify vs AnimNotifyState (montage branching-point pitfall)

`UAnimInstance::OnPlayMontageNotifyBegin/End` fire **only for single `UAnimNotify` (named/point) branching points**, keyed by `NotifyName`. They are **NOT broadcast for `UAnimNotifyState`** — a NotifyState branching point routes to `NotifyStateClass->BranchingPointNotifyBegin/End`, whose base impl forwards to `NotifyBegin/NotifyEnd`. So binding `OnPlayMontageNotify*` to receive a montage **NotifyState** silently never fires.

- Receive a montage **NotifyState**: override `NotifyBegin`/`NotifyEnd` (they fire even for branching points, exactly once — branching points are filtered out of the regular notify queue, `FilterOutNotifyBranchingPoints`), then signal gameplay code (e.g. `UAbilitySystemBlueprintLibrary::SendGameplayEventToActor` → ASC `GenericGameplayEventCallbacks`).
- Receive a montage single **Notify** in an ability/task: bind `OnPlayMontageNotifyBegin/End` and match `NotifyName`.
