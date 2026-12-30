---
description: Sistema de chat RP que reemplaza el chat nativo de FiveM con burbujas 3D, efecto de escritura sobre la cabeza, /org y /me automático en ox_inventory.
---

# `spdrx_chat`

**Autor:** Spdrx Group · **Versión:** `1.0.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `ESX`, `QBCore`, `Qbox`, `ox_core`, `standalone` · **Reemplaza:** `chat` (`provide 'chat'`)

## Características principales

* **Canales RP con filtro por routing bucket:** `ic`, `ooc`, `me`, `do` y `org` (alias `/gchat`, integrado con `op-crime`).
* **Burbujas 3D sobre la cabeza:** proyecta `/me` (`ACCIÓN`) y `/do` (`ENTORNO`) sobre el hueso `SKEL_Head` (`31086`), con comprobación de línea de visión (LOS), cola de hasta 5 burbujas y loop adaptativo (`Wait(300)` idle).
* **Indicador 3D al escribir:** statebag replicado `codeChatTyping` con animación geométrica sobre la cabeza de quien escribe (radio `18m`).
* **`/me` automático en `ox_inventory`:** hook `swapItems` que genera `/me` y burbuja 3D al tirar al suelo o entregar ítems a otro jugador (opcionalmente también para el receptor).
* **Interfaz personalizable (`localStorage` `code_chat_settings_v4`):** tema claro/oscuro, posición libre arrastrable o en esquina, escala/opacidad/tamaño de burbuja, modos de fondo (`clean`/`glass`/`veil`), pestañas de canal, buscador, paleta de comandos (`/`), menciones `@jugador` (`25m`), historial con flechas y sonidos UI.
* **Compatibilidad estándar:** escucha `chat:addMessage`, `chat:clear`, `chat:addSuggestion(s)`, `chat:removeSuggestion` y reenvía comandos desconocidos vía `ExecuteCommand`.
* **Auto-ocultado en duelos/eventos:** se oculta automáticamente si los statebags `hopoutsMatch`, `hopoutsLobby` o `codeChatBlocked` están en `true`.

{% hint style="warning" %}
**Nota factual:** la descripción del manifest y la UI incluyen renderizado para `/dice`, pero actualmente **no existe un comando `/dice` registrado** en `server/main.lua` ni en `Config.Commands`.
{% endhint %}

## Dependencias e instalación

* **Sin dependencias obligatorias.** Opcionales: `op-crime` (para `/org`), `ox_inventory` (para `/me` automático).
* Detén o elimina el recurso nativo `chat` antes de activar `spdrx_chat`:

```cfg
# stop chat (o quítalo del server.cfg)
ensure spdrx_chat
```

* **Base de datos / Ítems:** ninguno requerido.

## Configuración (`config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qb'`, `'standalone'` (también detecta `ox_core`) |
| `Config.OpenKey` | `string` | `'T'` | Tecla por defecto (`RegisterKeyMapping`) |
| `Config.DefaultChannel` | `string` | `'ic'` | Canal inicial (`'ic'`, `'ooc'`, `'me'`, `'do'`) |
| `Config.UseCharacterName` | `bool` | `true` | `true` = nombre IC, `false` = nombre Steam/FiveM |
| `Config.Distances.ic / me / do / ooc / typing` | `float` | `20 / 20 / 20 / 35 / 18` | Radios de alcance en metros (`ooc = 0.0` = todo el bucket) |
| `Config.BubbleDuration` | `int` | `6500` | Duración de burbuja 3D (ms) |
| `Config.ShowOwnBubble` | `bool` | `true` | Muestra la propia burbuja 3D |
| `Config.ShowOwnTypingEffect` | `bool` | `true` | Muestra el propio efecto de escritura |
| `Config.OrgChat.Enabled` | `bool` | `true` | Activa `/org` y `/gchat` |
| `Config.OrgChat.Resource` | `string` | `'op-crime'` | Nombre del recurso de organizaciones |
| `Config.OxInventoryMe.Enabled` | `bool` | `true` | Activa `/me` automático al soltar o dar ítems |
| `Config.OxInventoryMe.CooldownMs` | `int` | `400` | Cooldown por jugador (ms) |

## Comandos y teclas

| Comando / Tecla | Descripción |
| :--- | :--- |
| `T` (`codechat_open`) | Abrir / cerrar chat |
| `/me <texto>` | Acción RP con burbuja 3D |
| `/do <texto>` | Entorno RP con burbuja 3D |
| `/org <texto>` (alias `/gchat`) | Chat privado de organización (`op-crime`) |
| `/ic`, `/ooc` (dentro del chat) | Enviar mensaje por canal específico |
| `/clear` (dentro del chat) | Limpiar historial local |
| `Tab` / `Flechas` / `Shift+Enter` / `Esc` | Cambiar canal / historial / mantener abierto / cerrar |

## Exports

### Cliente

```lua
exports['spdrx_chat']:ShowHeadBubble('me', 'Juan Pérez', 'saca las llaves')
exports['spdrx_chat']:CloseChat(false)
local abierto = exports['spdrx_chat']:IsOpen()
```

### Servidor

```lua
-- target: serverId o -1/nil para broadcast global
exports['spdrx_chat']:SendSystemMessage(-1, 'Reinicio en 5 minutos.', 'SYS')
```
