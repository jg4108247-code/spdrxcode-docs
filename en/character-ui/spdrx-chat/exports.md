---
description: "Client/server exports and events for spdrx_chat."
icon: code
---

# `spdrx_chat` Exports & Events

## Client Exports

```lua
exports['spdrx_chat']:ShowHeadBubble('me', 'John Doe', 'pulls out his keys')
exports['spdrx_chat']:CloseChat(false)
local isOpen = exports['spdrx_chat']:IsOpen()
```

## Server Export

```lua
-- target: serverId or -1/nil for global broadcast
exports['spdrx_chat']:SendSystemMessage(-1, 'Server restart in 5 minutes.', 'SYS')
```

## Events

* **Standard FiveM compat:** `chat:addMessage`, `chat:clear`, `chat:addSuggestion`, `chat:addSuggestions`, `chat:removeSuggestion`.
* **Internal:** `code-chat:client:receiveMessage`, `forceClose`, `addHeadBubble`, `code-chat:server:setTyping`, `sendMessage`.
