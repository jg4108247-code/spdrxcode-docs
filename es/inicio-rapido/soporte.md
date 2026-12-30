---
description: Preguntas frecuentes generales, convenciones de documentación y recomendaciones para soporte técnico.
icon: circle-question
---

# Soporte y FAQ

## Convenciones de esta documentación

* Todos los comandos, configuraciones, exports, eventos y tablas SQL están extraídos directamente del código fuente actual.
* Cuando un `README.md` incluido en una carpeta estaba desactualizado frente al código real (por ejemplo `spdrx_safezones`, `spdrx_adminmenu` o `spdrx_appearance`), **esta documentación refleja siempre el comportamiento real del código** e incluye una nota aclaratoria.
* Ningún webhook, token o clave privada real aparece en estas páginas; siempre verás placeholders como `YOUR_WEBHOOK_URL` o `YOUR_BOT_TOKEN`.

## Preguntas frecuentes

### ¿Qué pasa si tengo `ox_target` y quiero usar `sleepless_interact`?
Elimina o comenta `ensure ox_target` (y `ensure qtarget`) de tu `server.cfg`. `sleepless_interact` declara `provides 'ox_target'` y `provides 'qtarget'`, e intercepta automáticamente sus exports.

### ¿Debo importar manualmente todos los archivos `.sql`?
Casi todos los scripts de Spdrx (`spdrx_adminmenu`, `spdrx_anuncios`, `spdrx_appearance`, `spdrx_banking`, `spdrx_chipeo`, `spdrx_medico`, `spdrx_org`, `spdrx_safezones`) **crean y migran sus tablas automáticamente** al iniciar si `oxmysql` está activo. Aun así, se recomienda importar el `.sql` manualmente en instalaciones nuevas para verificar permisos de la base de datos.

### ¿Por qué los cambios en `config.lua` de `spdrx_medico` no se ven?
Porque `spdrx_medico` incluye **Admin Studio** (`/medicoadmin`), que guarda la configuración en vivo en MySQL (`spdrx_medico_settings`), KVP y `data/medicoadmin.json`, y **sobrescribe** los valores de `config/config.lua`. Edita esos valores directamente desde `/medicoadmin`.

### ¿Cómo cambio el idioma de los scripts?
* Scripts con `es` y `en` integrados: `spdrx_anuncios`, `spdrx_banking`, `spdrx_chipeo`, `spdrx_medico`, `spdrx_org`.
* Scripts con múltiples idiomas: `spdrx_multi` (7 idiomas), `spdrx_appearance` (9 idiomas).
* Scripts actualmente en español (UI/mensajes fijos): `spdrx_adminmenu`, `spdrx_chat`, `spdrx_hud`, `spdrx_radio`, `spdrx_safezones`.

### ¿Qué información incluir al abrir un ticket de soporte?
1. Nombre exacto y versión del recurso.
2. Framework e inventario (`qbx_core` / `qb-core` / `es_extended`, `ox_inventory`, etc.).
3. Captura o texto completo del error en **F8 (cliente)** y **consola del servidor**.
4. Extracto de tu `server.cfg` (sin mostrar tokens ni webhooks).
5. Pasos exactos para reproducir el problema.
