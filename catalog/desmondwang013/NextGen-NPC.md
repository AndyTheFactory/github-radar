---
repository: "desmondwang013/NextGen-NPC"
github_id: 1512174371
url: "https://github.com/desmondwang013/NextGen-NPC"
description: "LLM-driven NPC framework for Project Zomboid Build 42. A language model plans in structured steps; an in-game Java brain handles perception, plan validation, execution and memory, driving a real IsoPlayer body. Lua jobs and UI, any OpenAI-compatible API."
starred_at: "2026-12-28T19:56:40Z"
language: "Java"
topics: []
homepage: ""
license: "NOASSERTION"
archived: false
---

# desmondwang013/NextGen-NPC

LLM-driven NPC framework for Project Zomboid Build 42. A language model plans in structured steps; an in-game Java brain handles perception, plan validation, execution and memory, driving a real IsoPlayer body. Lua jobs and UI, any OpenAI-compatible API.

**GitHub:** https://github.com/desmondwang013/NextGen-NPC

## README excerpt

> # NextGen NPC
> Companions for Project Zomboid (Build 42, single-player) that you talk to in your own words. A language model decides what they say and do, and the mod turns that into real actions in the game. Everything runs inside the game.
> - `game/LLMNPC`: the framework. Body, brain, jobs, chat bar, voice input and options.
> - `game/LLMNPC_Amy`: Amy, a character for it. Her card, faces and story. **Spoilers inside.**
> Author: [desmondwang013](https://github.com/desmondwang013).
> Both need [ZombieBuddy](https://github.com/zed-0xff/ZombieBuddy). To play, get the mods from the Steam Workshop.
> ## How it fits together
> - `game/java/src/llmnpc/NpcBody.java`: the body, a real `IsoPlayer` subclass.
> - `game/java/src/llmnpc/brain/`: the brain. What the companion perceives, the prompt, the checks on each reply (`Contract`), the plan's steps (`Executor`), memory, and the connection to the model (`Llm`).
> - `game/java/src/llmnpc/BrainLink.java`: starts the brain and passes text between it and Lua.
> - `game/LLMNPC/42/media/lua/client/`: jobs and windows. `LLMNPC_Bridge.lua` is the Lua end of the link.
> - `game/LLMNPC/42/media/lua/shared/Translate/`: the menu texts in other languages.
> ## Build
> Needs Windows, a JDK 25 and the game with ZombieBuddy.
> 1. Put your paths in `scripts\local.ps1` (see the top of `scripts\build_mod.ps1`).
> 2. `python scripts\export_minilm.py` makes the meaning model's weights (once).
> 3. `scripts\build_mod.ps1` compiles the jar.
> 4. `scripts\install_mod.ps1` copies both mods to `Zomboid\mods`. Restart the game afterwards.
> `scripts/luacheck` checks that all Lua files load.
> ## Model services
> Set in the game under Options, Mods, NextGen NPC. OpenRouter is the default.
> | Service | Endpoint | Tried with | Voice through the model |
> |---|---|---|---|
> | OpenRouter | `https://openrouter.ai/api/v1` | `google/gemini-3-flash-preview` | yes, with Gemini |
> | Google | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-3-flash-preview` | yes |
> | OpenAI | `https://api.openai.com/v1` | `gpt-6-luna` | yes |
> | DeepSeek | `https://api.deepseek.com/v1` | `deepseek-flash` | no, set a speech endpoint |
> | Anthropic | `https://api.anthropic.com/v1` | `claude-haiku-5-5` | no, set a speech endpoint |
> Other OpenAI-compatible services may work and are not tested.
> ## Setup guide
> Step by step, for players: [English](docs/setup.md), [中文](docs/setup.zh.md).
> ## Updates
> What changed in each update, with the exact fix: [CHANGELOG.md](CHANGELOG.md).
> ## Rights
> All rights reserv

## Personal notes

<!-- Optional. Manual notes are never overwritten by sync. -->


<!-- github-radar:enrichment:start -->

## AI-generated catalog summary

A Project Zomboid Build 42 mod framework in which a language model produces structured plans that a Java in-game brain validates, executes, and stores in memory, driving an IsoPlayer-based companion. It includes Lua jobs and UI and supports several OpenAI-compatible model services.

### Classification

```json
{
  "enrichment": {
    "version": 1,
    "model": "claude-haiku-5.5",
    "source_sha256": "4e656bf3bbfc649a7d58f09bf0806f82beadd0f68e515f93e16f46e4083dd95b"
  },
  "primary_domain": "applications",
  "secondary_domains": [
    "ai-ml",
    "miscellanea"
  ],
  "repository_type": "application",
  "capabilities": [
    "agent-orchestration",
    "api-integration",
    "speech-recognition",
    "workflow-orchestration"
  ],
  "technologies": [
    "Java",
    "Lua",
    "Project Zomboid",
    "ZombieBuddy",
    "OpenAI-compatible API",
    "Python",
    "PowerShell"
  ],
  "summary": "A Project Zomboid Build 42 mod framework in which a language model produces structured plans that a Java in-game brain validates, executes, and stores in memory, driving an IsoPlayer-based companion. It includes Lua jobs and UI and supports several OpenAI-compatible model services.",
  "use_cases": [
    "Playing Project Zomboid with LLM-driven companion NPCs",
    "Configuring alternative OpenAI-compatible model providers for in-game NPCs",
    "Building the mod jar and installing it into the game's mods folder"
  ],
  "limitations": [
    "Build requires Windows, JDK 25, and ZombieBuddy",
    "Only OpenRouter, Google, OpenAI, DeepSeek, and Anthropic endpoints are documented; other services are untested",
    "Voice via model is unavailable for some providers without a separate speech endpoint"
  ],
  "suggested_terms": [
    "Project Zomboid LLM NPC",
    "Project Zomboid mod",
    "ZombieBuddy",
    "IsoPlayer companion",
    "LLM game agent"
  ],
  "confidence": "high"
}
```

<!-- github-radar:enrichment:end -->
