---
description: "Exports de cliente/servidor y eventos de spdrx_chat."
icon: code
---

# Exports y eventos de `spdrx_chat`

## Exports de cliente

```lua
exports['spdrx_chat']:ShowHeadBubble('me', 'Juan Pérez', 'saca las llaves')
exports['spdrx_chat']:CloseChat(false)
local abierto = exports['spdrx_chat']:IsOpen()
```

## Export de servidor

```lua
-- target: serverId o -1/nil para broadcast global
exports['spdrx_chat']:SendSystemMessage(-1, 'Reinicio en 5 minutos.', 'SYS')
```

## Eventos

* **Compatibilidad estándar:** `chat:addMessage`, `chat:clear`, `chat:addSuggestion`, `chat:addSuggestions`, `chat:removeSuggestion`.
* **Internos:** `code-chat:client:receiveMessage`, `forceClose`, `addHeadBubble`, `code-chat:server:setTyping`, `sendMessage`.
