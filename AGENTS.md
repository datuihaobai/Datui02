# AGENTS.md

## Project Overview

Unity 2017.1.0f3 dragon breeding and terrain management game ("Datui02"). C#/Lua tech stack using ToLua# for Lua scripting, with vendored plugins (DOTween, BehaviorDesigner, FingerGestures, PoolManager, LunarConsole).

### Key Directories

- `Assets/Scripts/` — Game C# scripts (45 files): terrain, buildings, eggs, UI, config data
- `Assets/Lua/` — Game Lua entry point (`Main.lua`)
- `Assets/ToLua/` — ToLua# framework (C# bindings + Lua libraries)
- `Assets/Editor/` — Unity Editor tools (AssetBundle browser, config generators, ToLua menu)
- `Assets/PATileTerrain/` — Custom tile-based terrain system
- `Assets/Scenes/` — Game scenes: `start.unity` (entry), `datui01-04.unity`
- `Assets/WorkAssets/ConfigText/` — CSV configuration files
- `Assets/StreamingAssets/` — AssetBundles (Android target)
- `Assets/Plugins/` — Native plugins (tolua DLLs, CString, Debugger)
- `Assets/Addin/` — Third-party Unity plugins (DOTween, BehaviorDesigner, LunarConsole, etc.)
- `ProjectSettings/` — Unity project settings

## Cursor Cloud specific instructions

### Environment Limitations

This is a **Unity 2017.1.0f3 project** — Unity Editor is required for building, running, and testing the game. Unity 2017.1.0f3 does **not** have a Linux editor build (only Windows/Mac), so the Unity Editor cannot be installed in the cloud VM.

### Available Tooling

- **Mono C# compiler (`mcs` v6.8)**: Installed for basic C# syntax work. Cannot compile project C# files without Unity assemblies (`UnityEngine.dll`, `UnityEditor.dll`), but useful for standalone C# utilities.
- **LuaJIT 2.1**: Installed for Lua script validation. Run `luajit -bl <file> /dev/null` to syntax-check any `.lua` file.
- **Lua 5.3**: Also available as `lua5.3`.

### What You Can Do

- **Edit C# and Lua scripts** — all source files are plain text
- **Validate Lua syntax**: `find Assets -name "*.lua" -exec luajit -bl {} /dev/null \;`
- **Read/modify CSV configs** in `Assets/WorkAssets/ConfigText/`
- **Review Unity scene/prefab YAML** — scenes and prefabs are text-serialized (YAML format)

### What You Cannot Do

- Compile C# against Unity APIs (no `UnityEngine.dll` available)
- Build the game (requires Unity Editor)
- Run the game (requires Unity Editor or a pre-built executable)
- Run Unity tests (requires Unity test runner)

### Key Dependencies (All Vendored)

No package manager is used. All third-party libraries are committed directly:
- ToLua# (LuaJIT 2.1 binding) — `Assets/ToLua/`
- DOTween/DOTween Pro — `Assets/Addin/Demigiant/`
- Behavior Designer — `Assets/Addin/Behavior Designer/`
- FingerGestures — `Assets/Addin/FingerGestures/`
- PoolManager — `Assets/Addin/PathologicalGames/`
- LunarConsole — `Assets/Addin/LunarConsole/`
- SimpleJSON — `Assets/Scripts/Common/SimpleJSON.cs`
- LitJson — `Assets/ToLua/Plugins/LitJson/`
