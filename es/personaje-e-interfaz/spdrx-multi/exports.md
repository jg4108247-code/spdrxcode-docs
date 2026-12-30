---
description: "Archivos de configuración, ítems iniciales, callbacks y eventos de spdrx_multi."
icon: code
---

# Configuración y eventos de `spdrx_multi`

## Archivos clave de configuración

| Archivo | Contenido |
| :--- | :--- |
| `config/main.lua` | `lang='es'`, `defaultSlot=3`, `onlyLastLocationNoSpawnMenu=true`, `randomCoords=true`, `deleteButtonForEveryone=false`, `relog` (`cooldownSeconds=30`) |
| `config/coords.lua` | 5 escenas/cámaras preset |
| `config/extraslot.lua` *(solo servidor)* | `slots.list`, `slots.discordRoles`, `slots.deleteCharacterAccess` |
| `config/register.lua` | Reglas de `name`, `dob` (`1950–2007`), `height`, `backstory` y nacionalidades |
| `config/starteritems.lua` *(solo servidor)* | Ítems iniciales (`{ item = 'water', amount = 1 }` por defecto; soporta `customExport` para `um-idcard`/`bl_idcard`) |
| `config/tablelist.lua` | 15 tablas limpiadas al borrar un personaje |
| `config/webhooks.lua` *(solo servidor)* | `playgame`, `logout`, `exploit`, `createcharacter`, `deletecharacter`, `tebex` |
| `loading/js/config.js` | Tema, texto de bienvenida, música, fondo, `discordCode` |

## Exports

* No declara `exports(...)` propios.

## Callbacks `lib.callback` y eventos

* **Servidor `lib.callback`:** `spdrx_multi:server:GetCharacters`, `getServerTenure`, `loadUserData`, `spdrx_multi:register`, `deleteCharacter`, `getSkin`, `getAllSkins`, `spdrx_multi:callback:CustomDeleteCharacterAccess`.
* **Cliente eventos:** `spdrx_multi:client:chooseChar`, `qb-multicharacter:client:chooseChar`, `qbx_multicharacter:client:chooseChar`, `logout`, `setNuiClose`, `open`, `close`, `cleanupShowcaseVehicle`.
