---
description: "Sistema completo de organizaciones, bandas, territorios, tablet, graffitis DUI 3D, taller ilegal, contratos, diplomacia, cámaras CCTV y airdrops."
---

# `spdrx_org`

**Categoría:** Ilegal y Organizaciones · **Versión:** `2.2.0` · **Autor:** Spdrx  
**Frameworks:** `Qbox` `QBCore` `ESX` · **Locales:** `es`, `en` (por defecto `"en"` en `config/main.lua`)

{% hint style="success" %}
**Apartados de este script:** [Ítems (7)](items.md) · [Exports y eventos](exports.md)
{% endhint %}

## Módulos incluidos (21)

* **Panel Admin (`/orgadmin`):** asistente de 3 pasos (identidad/jefe/color/graffiti, puertas/garaje/helipuerto, interior instanciado o real). Minimizar con `RSHIFT`.
* **Boss Menu:** dashboard (nivel, EXP, dinero limpio/sucio, gráficas), miembros, hasta `5` rangos con permisos granulares (`bossmenu_access`, `garage_access`, `storage_access`, `blackmedic_access`, `moneylaundry_access`, `stash_<id>`), tienda de vehículos y mejoras.
* **Tablet (`org_tablet` / `/orgtablet`):** misiones cooperativas, DarkChat, Season Pass, Ranking, Mapa táctico y Criminal Ops.
* **Zonas PVP y Turf Zones (`config/turf.lua`):** captura con lealtad (drogas, extorsión, graffitis) y rivalidades comerciales (1h, `$5,000` sucio, `+50%` bono drogas, `+250 EXP`).
* **Graffiti DUI 3D (`config/graffiti.lua`):** proyecta emblema con `spray_can`, borra con `spray_remover` (autolimpieza `24h`).
* **Redadas policiales (`/startraid [gangId]`):** policía grado ≥ 2, `30 min`, aprobación admin opcional (`/approveraid`).
* **Racketeering y Lavado:** extorsión cada `30 min` y furgoneta `boxville4` (`$20,000` sucio/parada, `15%` comisión).
* **Taller ilegal y desguace (`config/criminal_ops.lua`):** 2 bahías (`La Mesa`, `Sandy Shores`), reserva desde tablet: **matrículas falsas** (`$15,000` sucio, `60 min`) y **Chop Shop** paso a paso vía [`sleepless_interact`](../../free/sleepless-interact/README.md) (`$8,500–$18,500` sucio + `45 EXP`).
* **Contratos y Diplomacia:** contratos anónimos en escrow (`$5,000–$500,000`, `5%` fee), alianzas (máx. 2) y guerras con apuesta (`$25,000–$2,000,000`).
* **Seguridad CCTV y Alarma:** hasta `4` cámaras FreeCam (`cctv_camera`, `$75,000`) con visión nocturna/zoom en vivo y alarma perimetral (`bunker_alarm`, `$60,000`).
* **Airdrops, Stashes extras (`10` máx.), Garajes SQL, Helipuerto, Vestuario, Médico ilegal, Esposas (`F6`) y Ping táctico (`/orgping`).**

## Requisitos e instalación

* **Obligatorias:** `ox_lib`, `oxmysql`, `PolyZone`
* **Adaptadores:** `ox_inventory`, `qb-inventory`, `qs-inventory`, `origen_inventory`, `codem-inventory`, `tgiann_inventory`, `illenium-appearance`, `rcore_clothing`, `jg-advancedgarages`, `drugs_creator`, `envi-trap-phone`, `sleepless_interact`.

{% code title="server.cfg" %}
```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure spdrx_org
```
{% endcode %}

1. **Base de datos:** `server/database.lua` **crea y migra automáticamente las 27 tablas** al iniciar (importación manual opcional: `install/spdrx_org.sql`).
2. **Ítems e iconos:** sigue el apartado **[Ítems](items.md)** (7 ítems con tabs para `ox_inventory`, `QBCore/Qbox` y `ESX`).
3. **Staff y secretos:** reemplaza los identificadores en `Config.AdminPanelPlayers` / `Config.AdminCommandsPlayers` (`config/main.lua`) y configura `config/server.lua`.

{% hint style="warning" %}
**Checklist pre-producción:** cambia `Config.Debug = true` → `false`, revisa `Config.Locale`, sustituye los identificadores admin de muestra y sube los cooldowns de `config/raids.lua` (`0.0167` h es valor de prueba → usa `2` y `24` horas).
{% endhint %}

## Comandos y teclas

| Comando / Tecla | Acceso | Descripción |
| :--- | :--- | :--- |
| `/orgadmin` (`RSHIFT` minimiza) | `AdminPanelPlayers` | Panel de administración |
| `/setorgjob [id] [orgId] [rango]` | `AdminCommandsPlayers` | Asigna miembro/jefe |
| `/addorgcar [model] [orgId]` | `AdminCommandsPlayers` | Añade vehículo a una org |
| `/firemember [id]`, `/resetgangstats` | `AdminCommandsPlayers` | Expulsa miembro / reinicia stats |
| `/startAirDrop` | Admin / Consola | Lanza un airdrop manual |
| `/approveraid [job] [gangId]` | Admin | Aprueba redada (`adminMode`) |
| `transferVehicles` | Consola (`source == 0`) | Migración de vehículos |
| `/orgtablet` | Miembros | Abre tablet (si `tabletASItem = false`) |
| `/interaccion` / `/rope` (`F6`) | Miembros | Menú de esposas/acciones |
| `/orgping` | Miembros | Envía ping táctico (`85m`, `45s`) |
| `/startraid [gangId]` | Policía (grado ≥ 2) | Inicia redada |
| `GRAVE` | Todos | Levantar manos (`handsup`) |
