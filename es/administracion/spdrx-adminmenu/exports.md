---
description: "Exports de servidor y arquitectura RPC de spdrx_adminmenu."
icon: code
---

# Exports y RPC de `spdrx_adminmenu`

## Export de servidor

```lua
-- Devuelve true si el jugador tiene rango >= minLevel (1=helper, 2=mod, 3=admin, 4=superadmin)
local isStaff = exports['spdrx_adminmenu']:IsAdmin(source, 3)
```

*(Usado automáticamente por `spdrx_anuncios` y `spdrx_safezones` cuando están activos.)*

## Canal RPC y eventos

Todas las acciones cliente→servidor pasan por un único canal con rate limit (**40 req / 2s**):

* **Cliente → Servidor:** `adminpanel:rpc` → respuesta por `adminpanel:rpcResult`
* **Servidor → Cliente:** `adminpanel:do`, `adminpanel:toast`, `adminpanel:announce`, `adminpanel:myReport`, `adminpanel:chat`, `adminpanel:report`, `adminpanel:duty`, `adminpanel:permissions`, `adminpanel:warn`, `adminpanel:feed`, `adminpanel:clock`, `adminpanel:silentCapReq`
* **Auxiliares:** `adminpanel:playerDied`, `adminpanel:keepAmmo`, `adminpanel:mediaBegin`, `adminpanel:mediaChunk`, `adminpanel:mediaPull`
