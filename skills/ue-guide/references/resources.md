# Resources: Asset Ref, DataTable, Logging, String

> **Error Handling & RAII** → Moved to `/unreal-cpp:coding-standards`. Use `/unreal-cpp:coding-standards error` or `/unreal-cpp:coding-standards resource`.

## Asset References

```cpp
// Hard reference — always loaded
UPROPERTY(EditAnywhere)
UTexture2D* Texture;

UPROPERTY(EditAnywhere)
TSubclassOf<AActor> ActorClass;

// Soft reference — loaded on demand
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UTexture2D> TextureSoft;

UPROPERTY(EditAnywhere)
TSoftClassPtr<AActor> ActorClassSoft;

// Sync load (blocks game thread — use sparingly)
UTexture2D* Loaded = TextureSoft.LoadSynchronous();

// Async load (preferred)
FStreamableManager& Streamable = UAssetManager::GetStreamableManager();
Streamable.RequestAsyncLoad(
    TextureSoft.ToSoftObjectPath(),
    [this]()
    {
        if (UTexture2D* Tex = TextureSoft.Get())
        { /* loaded */ }
    });
```

| Type | When |
|------|------|
| Hard ref | Always-needed essential assets |
| Soft ref | Conditional/deferred loading, memory control |

## DataTable

```cpp
// Row struct
USTRUCT(BlueprintType)
struct FEnemyData : public FTableRowBase
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere)
    float Health;

    UPROPERTY(EditAnywhere)
    float Damage;

    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UTexture2D> Icon;
};

// Lookup
if (UDataTable* Table = LoadObject<UDataTable>(nullptr, TEXT("/Game/Data/EnemyTable")))
{
    if (FEnemyData* Row = Table->FindRow<FEnemyData>(FName("Goblin"), TEXT("")))
    {
        float Hp = Row->Health;
    }
}

// Iterate
Table->ForeachRow<FEnemyData>(TEXT(""), [](const FName& Key, const FEnemyData& Row)
{
    // process row
});
```

## Logging

```cpp
// Declare category (header)
DECLARE_LOG_CATEGORY_EXTERN(LogMyGame, Log, All);

// Define category (cpp)
DEFINE_LOG_CATEGORY(LogMyGame);

// Usage
UE_LOG(LogMyGame, Log, TEXT("Message"));
UE_LOG(LogMyGame, Warning, TEXT("Health low: %f"), Health);
UE_LOG(LogMyGame, Error, TEXT("Failed: %s"), *Name);

// Conditional
UE_CLOG(bDebugMode, LogMyGame, Verbose, TEXT("Debug info"));

// On-screen (debug only)
if (GEngine)
{
    GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Red,
        FString::Printf(TEXT("HP: %f"), Health));
}
```

Log levels: `Fatal` > `Error` > `Warning` > `Display` > `Log` > `Verbose` > `VeryVerbose`

## String Types

```cpp
// FString — mutable, general purpose
FString Name = TEXT("Player");
Name += TEXT(" One");
Name.Contains(TEXT("Play"));

// FName — immutable, hash-based, fast comparison
FName Tag = FName(TEXT("Enemy"));
// Comparison is integer comparison (very fast)

// FText — localizable UI text
FText Msg = NSLOCTEXT("Game", "Welcome", "Welcome!");
FText Fmt = FText::Format(NSLOCTEXT("Game", "Score", "Score: {0}"),
    FText::AsNumber(100));

// Conversion
FString Str = TEXT("Test");
FName Name = FName(*Str);
FText Text = FText::FromString(Str);
FString FromName = Name.ToString();
```

| Type | Use |
|------|-----|
| `FString` | String manipulation |
| `FName` | Tags, IDs, keys (frequent comparison) |
| `FText` | UI text, localization |
| `TEXT()` | Always use for literals |
