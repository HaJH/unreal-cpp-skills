---
name: ue-guide
description: >
  Unreal Engine C++ pattern guide. Reference UE API patterns and usage
  when writing or modifying UE C++ code. Covers: delegate, interface, cast,
  smart-pointer, UPROPERTY, UFUNCTION, GameplayTag, timer, subsystem,
  component, lifecycle, constructor, asset reference, DataTable, logging,
  enum, container, string types.
  For coding standards (naming, formatting, error handling, RAII), use /unreal-cpp:coding-standards.
  Use /unreal-cpp:ue-guide <topic> to look up a specific topic.
---

# UE C++ Pattern Guide

Reference for Unreal Engine C++ API patterns and usage. For coding standards, use `/unreal-cpp:coding-standards`.

## Usage

`/unreal-cpp:ue-guide <topic>` — look up a specific topic with rules and project source examples.
`/unreal-cpp:ue-guide` — show available topics.

## Topics

If `$ARGUMENTS` is empty, display this topic list and stop:

```
== Patterns ==
  delegate     - Delegate declaration & binding (single/multi/dynamic)
  interface    - UE interface definition & casting
  cast         - Cast, CastChecked, GetInterface
  smart-pointer- TSharedPtr, TWeakPtr, TUniquePtr, TWeakObjectPtr
  string       - FString, FName, FText conversion & usage
  container    - TArray, TMap, TSet patterns
  enum         - UENUM, enum class, bit flags

== Gameplay ==
  tag          - GameplayTag definition, matching, containers
  timer        - FTimerHandle, SetTimer, ClearTimer
  subsystem    - GameInstanceSubsystem, WorldSubsystem
  component    - ActorComponent creation & registration
  anim-notify  - AnimNotify vs AnimNotifyState montage delegates (branching-point pitfall)

== Class Design ==
  uproperty    - UPROPERTY specifiers (Edit/Visible, Blueprint, Category, meta)
  ufunction    - UFUNCTION specifiers (BlueprintCallable, Pure, Events)
  lifecycle    - Actor/Component lifecycle (BeginPlay, EndPlay, Tick)
  constructor  - CDO, CreateDefaultSubobject
  pure-virtual - Abstract UCLASS: PURE_VIRTUAL vs `= 0`, CDO constraint

== Resources ==
  asset-ref    - Hard/soft references, TSoftObjectPtr, async loading
  datatable    - DataTable definition & lookup
  logging      - UE_LOG, custom log categories

== See Also ==
  /unreal-cpp:coding-standards naming    - Naming conventions
  /unreal-cpp:coding-standards format    - Formatting rules
  /unreal-cpp:coding-standards error     - Error handling (check/ensure/verify)
  /unreal-cpp:coding-standards resource  - RAII, smart pointers
```

## Execution

When `$ARGUMENTS` is provided:

### 1. Normalize topic

Map aliases: `delegates`→`delegate`, `smartpointer`/`shared-ptr`→`smart-pointer`, `log`→`logging`, `property`→`uproperty`, `function`→`ufunction`, `abstract`/`purevirtual`/`pure_virtual`→`pure-virtual`, `notify`/`animnotify`/`notifystate`/`montage`→`anim-notify`

Redirect to `/unreal-cpp:coding-standards`: `naming`/`name`, `format`/`brace`/`style`, `error`/`check`/`ensure`, `resource`/`raii`

### 2. Load reference

Read the matching reference file:

| Topics | File |
|--------|------|
| delegate, interface, cast, smart-pointer, container, enum | [references/patterns.md](references/patterns.md) |
| tag, timer, subsystem, component, anim-notify | [references/gameplay.md](references/gameplay.md) |
| uproperty, ufunction, lifecycle, constructor, pure-virtual | [references/class-design.md](references/class-design.md) |
| asset-ref, datatable, logging, string | [references/resources.md](references/resources.md) |

### 3. Search project source for examples

Use Grep to find real usage in the current project's `Source/` directory. Show 2-3 representative examples with surrounding context.

**Search patterns by topic:**

| Topic | Pattern | Scope |
|-------|---------|-------|
| delegate | `DECLARE_.*DELEGATE` | `Source/**/*.h` |
| interface | `UINTERFACE\|I[A-Z].*Interface\|GetInterface` | `Source/**/*.h` |
| cast | `Cast<\|CastChecked<\|GetInterface<` | `Source/**/*.cpp` |
| smart-pointer | `TSharedPtr\|TWeakPtr\|TUniquePtr\|TWeakObjectPtr\|MakeShared\|MakeUnique` | `Source/**/*.h` |
| string | `FName\|FText::` | selective |
| container | `TArray\|TMap\|TSet` | selective |
| enum | `UENUM\|UMETA` | `Source/**/*.h` |
| tag | `FGameplayTag\|FGameplayTagContainer\|UE_DEFINE_GAMEPLAY_TAG` | `Source/**/*.h` |
| timer | `FTimerHandle\|SetTimer\|ClearTimer` | `Source/**/*.cpp` |
| subsystem | `Subsystem` | `Source/**/*.h` |
| component | `CreateDefaultSubobject\|UActorComponent` | `Source/**/*.h` |
| uproperty | `UPROPERTY\(` | selective |
| ufunction | `UFUNCTION\(` | selective |
| lifecycle | `BeginPlay\|EndPlay\|::Tick\|InitializeComponent` | `Source/**/*.h` |
| constructor | `CreateDefaultSubobject\|ObjectInitializer` | `Source/**/*.cpp` |
| pure-virtual | `PURE_VIRTUAL\|UCLASS\(Abstract` | `Source/**/*.h` |
| asset-ref | `TSoftObjectPtr\|TSoftClassPtr\|LoadSynchronous\|RequestAsyncLoad` | `Source/**/*.h` |
| datatable | `FTableRowBase\|UDataTable\|FindRow` | `Source/**/*.h` |
| logging | `UE_LOG\|DECLARE_LOG_CATEGORY\|DEFINE_LOG_CATEGORY` | `Source/**/*.h` + `*.cpp` |

### 4. Output format

```
## <Topic> — UE C++ Pattern Guide

### Rules
- [Extracted rules from reference file relevant to this topic]

### Pattern
[Standard UE pattern with code example from reference]

### Project Examples
**<file:line>**
[Actual project code excerpt with context]

### Pitfalls
- [Common mistakes for this topic]

### Related
- <related-topic-1> (`/unreal-cpp:ue-guide topic1`)
- <related-topic-2> (`/unreal-cpp:ue-guide topic2`)
```
