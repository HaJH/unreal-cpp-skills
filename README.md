# Unreal C++ Skills

Unreal Engine C++ reference skills: coding standards (C++ core + UE conventions) and UE API pattern guide.

## Skills

| Skill | Use when |
|---|---|
| `/unreal-cpp:coding-standards` | C++ and Unreal Engine coding standards reference. Use when writing, modifying, or reviewing C++ code in UE projects. Covers naming conventions, formatting, class design, functions, resource management, error handling, const/expressions, performance, concurrency, and UE-specific patterns. Use /unreal-cpp:coding-standards <topic> to look up a specific topic. |
| `/unreal-cpp:ue-guide` | Unreal Engine C++ pattern guide. Reference UE API patterns and usage when writing or modifying UE C++ code. Covers: delegate, interface, cast, smart-pointer, UPROPERTY, UFUNCTION, GameplayTag, timer, subsystem, component, lifecycle, constructor, asset reference, DataTable, logging, enum, container, string types. For coding standards (naming, formatting, error handling, RAII), use /unreal-cpp:coding-standards. Use /unreal-cpp:ue-guide <topic> to look up a specific topic. |

## Install

Clone into your skills directory and the plugin loads on the next session:

```
git clone https://github.com/HaJH/unreal-cpp-skills.git ~/.claude/skills/unreal-cpp
```

To try it without installing: `claude --plugin-dir ./unreal-cpp-skills`.
