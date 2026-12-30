---
description: "Exports de cliente/servidor y eventos de spdrx_anuncios."
icon: code
---

# Exports y eventos de `spdrx_anuncios`

## Export de cliente

```lua
exports['spdrx_anuncios']:AbrirGestor()
```

## Export de servidor

```lua
-- trabajo: string ('' = plantilla global), mensaje: string, cambios?: table
local ok = exports['spdrx_anuncios']:Anunciar('police', 'Control policial activo en Legion.', {
    duracion = 10
})
```

## Eventos

* **Cliente → Servidor:** `anuncios:abrir(vista)`, `anuncios:guardar(entrada)`, `anuncios:borrar(id)`, `anuncios:publicar(id, mensaje)`
* **Servidor → Cliente:** `anuncios:aviso`, `anuncios:panel`, `anuncios:resultado`, `anuncios:mostrar`, `anuncios:cooldown`
