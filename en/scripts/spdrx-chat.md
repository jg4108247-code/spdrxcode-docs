---
description: RP chat replacement with 3D head bubbles, typing FX, /org channel, and automatic ox_inventory /me hooks.
---

# `spdrx_chat`

**Author:** Spdrx Group · **Version:** `1.0.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `ESX`, `QBCore`, `Qbox`, `ox_core`, `standalone` · **Replaces:** `chat` (`provide 'chat'`)

## Core Features

* **Routing-bucket-aware RP channels:** `ic`, `ooc`, `me`, `do`, and `org` (alias `/gchat`, powered by `op-crime`).
* **3D Head Bubbles:** projects `/me` (`ACCIÓN`) and `/do` (`ENTORNO`) anchored to `SKEL_Head` (`31086`) with LOS checks, up to 5 queued bubbles, and adaptive loop (`Wait(300)` idle).
* **3D Typing Indicator:** replicated statebag `codeChatTyping` renders an animated overlay above typing players' heads (`18m` radius).
* **Automatic `ox_inventory` `/me`:** `swapItems` hook emits `/me` + 3D bubble when dropping or giving items (optionally for the receiver too).
* **Customizable NUI (`localStorage` `code_chat_settings_v4`):** dark/light theme, draggable free positioning, scale/opacity/bubble size, background modes (`clean`/`glass`/`veil`), unread badges, search, `/` command palette, `@mention` autocomplete (`25m`), input history, and UI audio.
* **Standard FiveM compat:** handles `chat:addMessage`, `chat:clear`, `chat:addSuggestion(s)`, `chat:removeSuggestion`, and forwards unknown `/commands` via `ExecuteCommand`.
* **External auto-hide:** hides when `hopoutsMatch`, `hopoutsLobby`, or `codeChatBlocked` statebags are `true`.

{% hint style="warning" %}
**Factual note:** `/dice` appears in the manifest description and has card rendering code in `ui/script.js`, **but there is currently no `/dice` command handler** in `server/main.lua` or `Config.Commands`.
{% endhint %}

## Dependencies & Installation

* **No required dependencies.** Optional: `op-crime` (`/org`), `ox_inventory` (automatic `/me`).
* Stop or remove the default `chat` resource:

```cfg
# stop chat (or remove from server.cfg)
ensure spdrx_chat
```

## Configuration (`config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qb'`, `'standalone'` (also detects `ox_core`) |
| `Config.OpenKey` | `string` | `'T'` | Default `RegisterKeyMapping` key |
| `Config.DefaultChannel` | `string` | `'ic'` | Initial channel (`'ic'`, `'ooc'`, `'me'`, `'do'`) |
| `Config.UseCharacterName` | `bool` | `true` | `true` = IC name, `false` = Steam/FiveM name |
| `Config.Distances.ic / me / do / ooc / typing` | `float` | `20 / 20 / 20 / 35 / 18` | Radius in meters (`ooc = 0.0` = entire bucket) |
| `Config.BubbleDuration` | `int` | `6500` | Bubble display time (ms) |
| `Config.ShowOwnBubble` / `ShowOwnTypingEffect` | `bool` | `true` | Render own bubble / typing FX |
| `Config.OrgChat.Enabled` / `Resource` | `bool` / `str` | `true` / `'op-crime'` | Organization chat settings |
| `Config.OxInventoryMe.Enabled` / `CooldownMs` | `bool` / `int` | `true` / `400` | Auto `/me` on drop/give |

## Commands & Exports

* **Keybind / Commands:** `T` (`codechat_open`), `/me`, `/do`, `/org` (`/gchat`), `/ic`, `/ooc`, `/clear`.
* **Client exports:** `ShowHeadBubble(typeName, author, text)`, `CloseChat(keepFocus)`, `IsOpen()`.
* **Server export:** `SendSystemMessage(target, text, tag)`.
