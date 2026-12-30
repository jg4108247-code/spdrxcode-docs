---
description: "Sistema de chat RP que reemplaza chat nativo con burbujas 3D, efecto de escritura, /org y /me automático en ox_inventory."
---

# `spdrx_chat`

**Categoría:** Personaje, Interfaz y Comunicación · **Versión:** `1.0.0` · **Autor:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` `OX` `Standalone` · **Reemplaza:** `chat` (`provide 'chat'`)

{% hint style="success" %}
**Apartados de este script:** [Exports y eventos](exports.md)
{% endhint %}

## Características principales

* **Canales RP con filtro por routing bucket:** `ic`, `ooc`, `me`, `do`, `org` (`/gchat` vía `op-crime`).
* **Burbujas 3D y efecto de escritura:** sobre `SKEL_Head` (`31086`), comprobación LOS, cola de hasta 5 burbujas y statebag `codeChatTyping`.
* **`/me` automático en `ox_inventory`:** hook `swapItems` al tirar al suelo o entregar ítems.
* **UI personalizable (`localStorage`):** temas oscuro/claro, posición arrastrable, escala/opacidad, menciones `@jugador`, paleta `/` e historial.
* **Nota:** la UI tiene renderizado de `/dice`, pero actualmente no existe un comando `/dice` registrado en servidor.

## Instalación y comandos

```cfg
# Detén o elimina `chat`
ensure spdrx_chat
```

* **Tecla:** `T` (`codechat_open`)
* **Comandos:** `/me`, `/do`, `/org` (`/gchat`), `/ic`, `/ooc`, `/clear`
