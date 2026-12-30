---
description: Sistema táctico de audio vehicular (Chipeo) con EQ paramétrico de 6 bandas, bibliotecas USB persistentes, 19 props montables, muros hidráulicos, LEDs RGB y Medusas con cable 3D.
---

# `spdrx_chipeo`

**Autor:** Spdrx Group · **Versión:** `1.0.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `Qbox`, `QBCore`, `ESX`, `standalone` · **Inventario:** `ox_inventory` · **Locales:** `es`, `en`

## Características principales

* **Consola de audio vehicular (`spdrx_chipeo`):** se instala por vehículo (vinculada a la matrícula) con persistencia total en MySQL.
* **Fuentes de audio:** URLs de **YouTube** (iframe) y enlaces **directos** (`.mp3`, `.ogg`, `.wav`, `.m4a`, `.aac`, `.flac`, `.opus`, `.webm`). Con `Config.AudioProxyUrl` opcional puedes procesar YouTube con Web Audio DSP; los enlaces directos tienen DSP 100% en tiempo real.
* **EQ paramétrico de 6 bandas:** `60`, `170`, `350`, `1k`, `3.5k`, `10k Hz` (`-12` a `+12 dB`), 9 presets integrados + 5 slots guardables (`P1`–`P5`).
* **Motor de bajos (Bass Engine):** gain, LPF, slope (`12/24 dB`), subsonic, punch, boostFreq, warmth, fase (`0/180°`), modos (`normal`/`deep`/`punch`/`competition`), limitador, saturación analógica WaveShaper y **vibración de cámara sincronizada por FFT**.
* **Acústica espacial y de cabina:** alcance base `32.0m` (ampliable con props hasta `75.0m`), amortiguación según ventanas/puertas/maletero/techo descapotable y mezcla de reverberación/lowpass por distancia.
* **Bibliotecas USB persistentes:** memorias físicas con ID único (`SPX-<tier>-<ts>-<rand>`) en metadata: `spdrx_usb_128` (128 GB / 28 pistas), `spdrx_usb_512` (512 GB / 110 pistas), `spdrx_usb_1tb` (1 TB / 250 pistas).
* **19 props 3D montables (hasta 8 por vehículo):** editor con FreeCam, **7 muros hidráulicos animados** (`spdrx_monaa4/3/2`, `spdrx_mona_verde/roja/plata/azul`), **recoloración TXD en vivo** (`spdrx_monaa2/3/4`) y **tiras LED RGB direccionables** con 8 efectos (`solid`, `rainbow`, `rainbow_sync`, `wave`, `breath`, `strobe`, `police`, `scanner`).
* **Medusas portátiles, La Chukiada y Neverita:** consolas portátiles (`spdrx_medusa_1/2/3`, `spdrx_la_chukiada`) conectadas por **cable Speakon 3D** al vehículo (`20.0m` máx.) con modo público/privado; y `spdrx_nevera_chipeo` enlazada a una Medusa (`12.0m` máx.).
* **Panel de control del vehículo:** motor, luces, largas, interior, neón, seguros, intermitentes, puertas, ventanas y extras (0–20).

## Dependencias e instalación

* **Obligatorias:** `ox_lib`, `oxmysql`, `ox_inventory`, [`spdrx_chipeo_assets`](../dependencias/spdrx-chipeo-assets.md)
* **Orden en `server.cfg`:**

```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_chipeo_assets
ensure spdrx_chipeo

add_ace group.admin spdrx.chipeo.admin allow
```

1. **Base de datos:** las 3 tablas se auto-crean al iniciar (`sql/install.sql` opcional): `spdrx_chipeo_vehicles`, `spdrx_chipeo_usbs`, `spdrx_chipeo_tracks`.
2. **Ítems (28 ítems totales):** usa `install/items/ox_inventory.lua` (conecta los exports `useRadio`, `useUsb`, `useMedusa`, `useNevera`) y copia las 28 imágenes PNG de `install/images/` a `ox_inventory/web/images/`.
   *(También incluye plantillas para QB, QS, Codem y ESX SQL, pero `bridge/server.lua` requiere adaptación si no usas `ox_inventory`.)*

## Configuración

### `shared/config.lua`

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` o `'en'` |
| `Config.OpenKey` / `OpenCommand` | `string` | `'F4'` / `'chipeo'` | Atajo y comando de apertura |
| `Config.MaxDistanceBase` / `WithProps` | `float` | `32.0` / `75.0` | Radio base y máximo con props (m) |
| `Config.MaxPropsPerVehicle` | `int` | `8` | Máximo de props montados por vehículo |
| `Config.PropOffsetLimit` | `float` | `3.5` | Límite de desplazamiento desde el centro (m) |
| `Config.BassEffects.enabled` | `bool` | `true` | Vibración de cámara y saturación de bajos |
| `Config.MedusaMaxCableDistance` | `float` | `20.0` | Largo máximo de cable Medusa → vehículo |
| `Config.MedusaInteract` | `string` | `'auto'` | `'auto'`, `'ox_target'`, `'sleepless_interact'`, `'textui'` |
| `Config.NeveraMaxCableDistance` | `float` | `12.0` | Largo máximo de cable Neverita → Medusa |
| `Config.AllowYouTube` / `AllowDirectAudio` | `bool` | `true` / `true` | Tipos de fuente permitidos |
| `Config.AudioProxyUrl` | `string` | `''` | Proxy CORS opcional para aplicar DSP a YouTube |

### `server/sv_config.lua` (solo servidor)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `ServerConfig.Webhook` | `string` | `''` | Discord webhook opcional para logs de instalación |
| `ServerConfig.AdminAce` | `string` | `'spdrx.chipeo.admin'` | ACE para comandos de administración |
| `ServerConfig.Cooldowns` | `table` | `450–2500ms` | Rate limits por acción (`install`, `play`, `usb`, `trackAdd`, `propOp`, `settings`) |

## Comandos, teclas y exports

| Comando / Tecla | Acceso | Descripción |
| :--- | :--- | :--- |
| `/chipeo` (`F4`) | Jugadores | Abre/cierra consola dentro de un vehículo instalado |
| `/installchipeo` | Admin | Instala Chipeo gratis en el vehículo actual |

### Exports de servidor (para ítems de `ox_inventory`)

* `useRadio(event, item, inventory, slot)`
* `useUsb(event, item, inventory, slot)`
* `useMedusa(event, item, inventory, slot)`
* `useNevera(event, item, inventory, slot)`

### Integración con garajes

Para detener el audio al instante al guardar un vehículo en garaje:

```lua
TriggerServerEvent('spdrx_chipeo:server:vehicleStored', plate)
```
