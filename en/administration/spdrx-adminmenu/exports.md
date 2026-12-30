---
description: "Server export and RPC architecture for spdrx_adminmenu."
icon: code
---

# `spdrx_adminmenu` Exports & RPC

## Server Export

```lua
-- Returns true if player rank >= minLevel (1=helper, 2=mod, 3=admin, 4=superadmin)
local isStaff = exports['spdrx_adminmenu']:IsAdmin(source, 3)
```

*(Used automatically by `spdrx_anuncios` and `spdrx_safezones` when started.)*

## RPC Channel & Events

All client→server actions route through a single rate-limited (**40 req / 2s**) event:

* **Client → Server:** `adminpanel:rpc` → replies via `adminpanel:rpcResult`
* **Server → Client:** `adminpanel:do`, `adminpanel:toast`, `adminpanel:announce`, `adminpanel:myReport`, `adminpanel:chat`, `adminpanel:report`, `adminpanel:duty`, `adminpanel:permissions`, `adminpanel:warn`, `adminpanel:feed`, `adminpanel:clock`, `adminpanel:silentCapReq`
* **Auxiliary:** `adminpanel:playerDied`, `adminpanel:keepAmmo`, `adminpanel:mediaBegin`, `adminpanel:mediaChunk`, `adminpanel:mediaPull`
