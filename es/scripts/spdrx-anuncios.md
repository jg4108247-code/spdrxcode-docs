---
description: Panel táctico de anuncios con 22 plantillas personalizables, sonidos, permisos por trabajo, almacenamiento MySQL y export para otros scripts.
---

# `spdrx_anuncios`

**Autor:** Spdrx Group · **Versión:** `2.1.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `ESX`, `QBCore`, `Qbox`, `standalone` · **Locales:** `es`, `en`

## Características principales

* **Estudio visual de plantillas (`/crearanuncios`):** crea, edita, borra y previsualiza en tiempo real plantillas reutilizables para trabajos o avisos del servidor.
* **22 estilos visuales:** `clasico`, `moderno`, `lateral`, `cinta`, `compacto`, `minimal`, `neon`, `terminal`, `banner`, `tarjeta`, `contorno`, `noticia`, `ticket`, `alerta`, `cristal`, `diagonal`, `esquinas`, `degradado`, `burbuja`, `cyber`, `radio`, `movil`.
* **8 posiciones en pantalla:** `sup-izq`, `sup-centro`, `sup-der`, `centro-izq`, `centro-der`, `inf-izq`, `inf-centro`, `inf-der` (respeta `Config.AlturaMinimapa`).
* **10 animaciones de entrada:** `deslizar`, `aparecer`, `zoom`, `rebote`, `voltear`, `expandir`, `caida`, `inclinado`, `rotar`, `destello`.
* **Personalización total:** 4 animaciones de logo (`ninguna`, `flotar`, `pulso`, `giro`), 3 capas (`dentro`, `encima`, `detras`), 8 fuentes (`auto`, `archivo`, `anton`, `quicksand`, `russo`, `barlow`, `zilla`, `mono`), 7 efectos de título, 8 efectos de fondo, colores/opacidades y 15 presets de sonido (más archivos propios en `ui/sounds/`).
* **Publicador por trabajo (`/anuncio`):** filtra por `trabajo` y grado mínimo, mostrando el temporizador de cooldown en vivo.
* **Preferencia por jugador (`/veranuncios`):** permite ocultar o mostrar anuncios localmente (persistido en KVP `ocultos`).
* **Seguridad de imágenes:** solo permite URLs HTTPS de los dominios incluidos en `Config.HostsImagen` (`r2.fivemanage.com`, `fivemanage.com`) para evitar fugas de IP de jugadores.

## Dependencias

* **Obligatorias:** `oxmysql`, `ox_lib`
* **Opcional:** `spdrx_adminmenu` (delega la verificación admin mediante `IsAdmin(src, Config.AdminMinLevel)` si `Config.UsarAdminMenu = true`).

## Instalación

1. Añade el recurso en tu `server.cfg` después de `oxmysql`, `ox_lib` y tu framework:

```cfg
ensure oxmysql
ensure ox_lib
ensure spdrx_anuncios

add_ace group.admin anuncios.admin allow
```

2. **Base de datos:** importa `sql/spdrx_anuncios.sql` (también se auto-crea al iniciar con `MySQL.ready`, incluyendo auto-migración de `efecto_titulo`/`efecto_fondo` y migración única desde KVP a SQL). Tabla: `spdrx_anuncios`.
3. **Ítems:** ninguno requerido.
4. **Webhook:** abre `config/sv_config.lua` y **reemplaza la URL de webhook por la tuya** antes de abrir tu servidor.

{% hint style="danger" %}
**Seguridad:** `config/sv_config.lua` en el paquete desbloqueado contiene una URL de webhook preconfigurada. Rótala o reemplázala con `YOUR_WEBHOOK_URL` antes de usar en producción.
{% endhint %}

## Configuración

### `config/config.lua` (compartido)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` o `'en'` |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qbcore'`, `'qbox'`, `'standalone'` |
| `Config.ComandoGestor` | `string` | `'crearanuncios'` | Comando del panel admin |
| `Config.ComandoPublicar` | `string` | `'anuncio'` | Comando del publicador por trabajo |
| `Config.ComandoOcultar` | `string` | `'veranuncios'` | Comando jugador para mostrar/ocultar |
| `Config.AceAdmin` | `string` | `'anuncios.admin'` | ACE principal de administración |
| `Config.UsarAdminMenu` | `bool` | `true` | Usa `exports['spdrx_adminmenu']:IsAdmin` si está iniciado |
| `Config.AdminMinLevel` | `int` | `3` | Nivel mínimo en `spdrx_adminmenu` (`1`–`4`) |
| `Config.AdminAces` | `string[]` | 6 ACEs | `anuncios.admin`, `adminpanel.superadmin`, `adminpanel.admin`, `command`, `god`, `admin` |
| `Config.AdminGroups` | `string[]` | 4 grupos | `superadmin`, `admin`, `god`, `owner` |
| `Config.AdminDiscords` | `string[]` | `{}` | IDs de Discord con acceso admin |
| `Config.ColorPanel` | `string` | `'#ad1113'` | Color de acento del panel |
| `Config.Cooldown` | `int` | `30` | Segundos entre anuncios |
| `Config.CooldownGlobal` | `bool` | `true` | `true` = global, `false` = por trabajo |
| `Config.CooldownIgnorarAdmins` | `bool` | `false` | Permite a admins ignorar el cooldown |
| `Config.MaxMensaje` | `int` | `180` | Máximo de caracteres UTF-8 del mensaje |
| `Config.MaxTitulo` | `int` | `28` | Máximo de caracteres del título |
| `Config.DuracionMin` / `DuracionMax` | `int` | `5` / `20` | Límites de duración (segundos) |
| `Config.Sonido` | `bool` | `true` | Interruptor maestro de audio |
| `Config.AlturaMinimapa` | `int` | `22` | Margen `%` sobre el minimapa (`inf-izq`) |
| `Config.HostsImagen` | `string[]` | FiveManage | `{'r2.fivemanage.com', 'fivemanage.com'}` |
| `Config.Nuevo` | `table` | Preset Obsidian | Valores iniciales al crear una plantilla |
| `Config.Anuncios` | `table[]` | `{}` | Plantillas semilla (solo se importan si la tabla SQL está vacía) |

### `config/sv_config.lua` (solo servidor)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `ServerConfig.Logs.Activado` | `bool` | `true` | Activa/desactiva logs |
| `ServerConfig.Logs.Consola` | `bool` | `true` | Imprime logs en consola |
| `ServerConfig.Logs.Webhook` | `string` | `YOUR_WEBHOOK_URL` | URL de Discord Webhook *(reemplazar)* |
| `ServerConfig.Logs.NombreBot` | `string` | `'Spdrx Anuncios'` | Nombre del bot |
| `ServerConfig.Logs.Avatar` | `string` | URL FiveManage | Avatar/thumbnail del embed |
| `ServerConfig.Logs.Color` | `int` | `11342099` | Color del embed (`#ad1113`) |
| `ServerConfig.Logs.IncluirCambiosAdmin` | `bool` | `true` | Registra creación/edición/borrado de plantillas |

## Comandos

| Comando | Acceso | Descripción |
| :--- | :--- | :--- |
| `/crearanuncios` | Admin | Abre el gestor visual de plantillas |
| `/anuncio` | Trabajos autorizados / Admin | Abre el publicador con sus plantillas disponibles |
| `/veranuncios` | Todos | Oculta o vuelve a mostrar los anuncios |
| `anuncios_reset` | Solo consola (`src == 0`) | Vacía la tabla `spdrx_anuncios` y re-importa `Config.Anuncios` |

## Exports

### Cliente

```lua
exports['spdrx_anuncios']:AbrirGestor()
```

### Servidor

```lua
-- trabajo: string ('' para plantilla global/servidor), mensaje: string, cambios?: table
local ok = exports['spdrx_anuncios']:Anunciar('police', 'Control policial activo en Legion.', {
    duracion = 10
})
```

## Eventos principales

* **Cliente → Servidor:** `anuncios:abrir(vista)`, `anuncios:guardar(entrada)`, `anuncios:borrar(id)`, `anuncios:publicar(id, mensaje)`.
* **Servidor → Cliente:** `anuncios:aviso`, `anuncios:panel`, `anuncios:resultado`, `anuncios:mostrar`, `anuncios:cooldown`.
