---
description: "Configuration files, starter items, callbacks, and events for spdrx_multi."
icon: code
---

# `spdrx_multi` Config & Events

## Key Configuration Files

| File | Contents |
| :--- | :--- |
| `config/main.lua` | `lang='es'`, `defaultSlot=3`, `onlyLastLocationNoSpawnMenu=true`, `randomCoords=true`, `deleteButtonForEveryone=false`, `relog` (`cooldownSeconds=30`) |
| `config/coords.lua` | 5 preset scene/camera locations |
| `config/extraslot.lua` *(server-only)* | `slots.list`, `slots.discordRoles`, `slots.deleteCharacterAccess` |
| `config/register.lua` | Rules for `name`, `dob` (`1950–2007`), `height`, `backstory`, and nationalities |
| `config/starteritems.lua` *(server-only)* | Starter items (`{ item = 'water', amount = 1 }` default; supports `customExport` for `um-idcard`/`bl_idcard`) |
| `config/tablelist.lua` | 15 tables wiped on character deletion |
| `config/webhooks.lua` *(server-only)* | `playgame`, `logout`, `exploit`, `createcharacter`, `deletecharacter`, `tebex` |
| `loading/js/config.js` | Theme, welcome text, music, background, `discordCode` |

## Exports

* None declared via `exports(...)`.

## `lib.callback` & Events

* **Server `lib.callback`:** `spdrx_multi:server:GetCharacters`, `getServerTenure`, `loadUserData`, `spdrx_multi:register`, `deleteCharacter`, `getSkin`, `getAllSkins`, `spdrx_multi:callback:CustomDeleteCharacterAccess`.
* **Client events:** `spdrx_multi:client:chooseChar`, `qb-multicharacter:client:chooseChar`, `qbx_multicharacter:client:chooseChar`, `logout`, `setNuiClose`, `open`, `close`, `cleanupShowcaseVehicle`.
