---
description: "RP chat replacement with 3D head bubbles, typing FX, /org channel, and automatic ox_inventory /me hooks."
---

# `spdrx_chat`

**Category:** Character, UI & Comms · **Version:** `1.0.0` · **Author:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` `OX` `Standalone` · **Replaces:** `chat` (`provide 'chat'`)

{% hint style="success" %}
**Sections for this script:** [Exports & Events](exports.md)
{% endhint %}

## Core Features

* **Routing-bucket-aware RP channels:** `ic`, `ooc`, `me`, `do`, `org` (`/gchat` via `op-crime`).
* **3D Head Bubbles & Typing FX:** anchored to `SKEL_Head` (`31086`), LOS checks, up to 5 queued bubbles, and `codeChatTyping` statebag.
* **Automatic `ox_inventory` `/me`:** `swapItems` hook on drop/give.
* **Customizable NUI (`localStorage`):** dark/light theme, draggable position, scale/opacity, `@mention` autocomplete, `/` command palette, and history.
* **Note:** `/dice` card rendering exists in `ui/script.js`, but no server command handler is registered.

## Installation & Commands

```cfg
# Stop or remove default `chat`
ensure spdrx_chat
```

* **Keybind:** `T` (`codechat_open`)
* **Commands:** `/me`, `/do`, `/org` (`/gchat`), `/ic`, `/ooc`, `/clear`
