---
description: "Client/server exports and events for spdrx_anuncios."
icon: code
---

# `spdrx_anuncios` Exports & Events

## Client Export

```lua
exports['spdrx_anuncios']:AbrirGestor()
```

## Server Export

```lua
-- job: string ('' = global template), message: string, overrides?: table
local ok = exports['spdrx_anuncios']:Anunciar('police', 'Traffic checkpoint active at Legion.', {
    duracion = 10
})
```

## Events

* **Client → Server:** `anuncios:abrir(vista)`, `anuncios:guardar(entrada)`, `anuncios:borrar(id)`, `anuncios:publicar(id, mensaje)`
* **Server → Client:** `anuncios:aviso`, `anuncios:panel`, `anuncios:resultado`, `anuncios:mostrar`, `anuncios:cooldown`
