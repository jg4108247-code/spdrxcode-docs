---
description: "Audio vehicular táctico (Chipeo) con EQ de 6 bandas, USBs persistentes, 19 props montables, muros hidráulicos, LEDs RGB y Medusas con cable 3D."
---

# `spdrx_chipeo`

**Categoría:** Vehículos y Audio · **Versión:** `1.0.0` · **Autor:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` `Standalone` · **Inventario:** `ox_inventory` · **Locales:** `es`, `en`

{% hint style="success" %}
**Apartados de este script:** [Dependencias (`spdrx_chipeo_assets`)](dependencias.md) · [Ítems (28)](items.md) · [Exports y eventos](exports.md)
{% endhint %}

## Características principales

* **Consola vehicular persistente (`spdrx_chipeo`):** ligada por matrícula en MySQL.
* **Audio YouTube y enlaces directos:** `.mp3`, `.ogg`, `.wav`, `.m4a`, `.aac`, `.flac`, `.opus`, `.webm` con DSP en tiempo real; `Config.AudioProxyUrl` opcional habilita Web Audio DSP también en YouTube.
* **EQ paramétrico de 6 bandas:** `60`, `170`, `350`, `1k`, `3.5k`, `10k Hz` (`-12` a `+12 dB`), 9 presets integrados + 5 slots (`P1`–`P5`).
* **Bass Engine:** gain, LPF, slope (`12/24 dB`), subsonic, punch, boostFreq, warmth, fase (`0/180°`), modos (`normal`/`deep`/`punch`/`competition`), limitador, saturación WaveShaper y vibración de cámara FFT.
* **Acústica espacial:** `32.0m` base (hasta `75.0m` con equipo), amortiguación por ventanas/puertas/maletero/techo y lowpass/reverb por distancia.
* **Bibliotecas USB físicas:** `spdrx_usb_128` (28 pistas), `spdrx_usb_512` (110 pistas), `spdrx_usb_1tb` (250 pistas).
* **19 props 3D montables (máx. 8/vehículo):** FreeCam, **7 muros hidráulicos animados**, **recoloración TXD en vivo** (`spdrx_monaa2/3/4`) y **tiras LED RGB direccionables** (8 efectos).
* **Medusas, La Chukiada y Neverita:** cable Speakon 3D al vehículo (`20m` máx.) y Neverita enlazada a una Medusa (`12m` máx.).
* **Panel del vehículo:** motor, luces, interior, neón, seguros, intermitentes, puertas, ventanas y extras (0–20).

## Requisitos e instalación

{% code title="server.cfg" %}
```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_chipeo_assets    # Ver apartado Dependencias
ensure spdrx_chipeo

add_ace group.admin spdrx.chipeo.admin allow
```
{% endcode %}

1. **Dependencia obligatoria de modelos:** revisa **[Dependencias (`spdrx_chipeo_assets`)](dependencias.md)**.
2. **Base de datos:** las 3 tablas se auto-crean al iniciar (`sql/install.sql` opcional): `spdrx_chipeo_vehicles`, `spdrx_chipeo_usbs`, `spdrx_chipeo_tracks`.
3. **Ítems (28):** consulta **[Ítems (28)](items.md)**.

## Configuración clave (`shared/config.lua` y `server/sv_config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.OpenKey` / `OpenCommand` | `string` | `'F4'` / `'chipeo'` | Tecla y comando de consola |
| `Config.MaxDistanceBase` / `WithProps` | `float` | `32.0` / `75.0` | Radio base y máximo (m) |
| `Config.MaxPropsPerVehicle` | `int` | `8` | Tope de props por vehículo |
| `Config.MedusaMaxCableDistance` | `float` | `20.0` | Cable máximo Medusa → vehículo |
| `Config.MedusaInteract` | `string` | `'auto'` | `'auto'`, `'ox_target'`, `'sleepless_interact'`, `'textui'` |
| `Config.NeveraMaxCableDistance` | `float` | `12.0` | Cable máximo Neverita → Medusa |
| `Config.AudioProxyUrl` | `string` | `''` | Proxy CORS opcional para DSP en YouTube |
| `ServerConfig.AdminAce` | `string` | `'spdrx.chipeo.admin'` | Permiso ACE para `/installchipeo` |

## Comandos y teclas

| Comando | Tecla | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `/chipeo` | `F4` | Jugadores | Abre consola dentro de un vehículo instalado |
| `/installchipeo` | — | Admin | Instala Chipeo gratis en el vehículo actual |
