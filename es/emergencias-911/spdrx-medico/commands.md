---
description: "Comandos, teclas y permisos de spdrx_medico."
icon: terminal
---

# Comandos y permisos — `spdrx_medico`

## Comandos

| Comando | Tecla | Permiso / Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `/medicoadmin` / `/adminmedico` | — | Admin (`isMedicoAdmin`) | Abre el Admin Studio en vivo |
| `/bossmedico` / `/jefemedico` | — | Jefe EMS | Abre Boss Menu y expedientes clínicos |
| `/seguromedico` | — | Todos | Abre la interfaz de seguro médico |
| `/monitormedico` | — | EMS / Todos | Muestra/oculta monitor ECG |
| `/emsJobMenu` | `F6` | Trabajos en `Config.EmsJobs` | Abre menú rápido EMS |
| `/revive [id]` | — | Admin | Revive a un jugador (`server/customize.lua`) |
| `/reviveall`, `/revivearea` | — | Admin (ESX) | Revive a todos o en área |
| `/kill [id]` | — | Admin (QB/Qbox) | Abate al jugador indicado |
| `/viewdeathcount`, `/resetdeathcount` | — | User / Admin (ESX) | Contador si `CompleteDeath.enabled = true` |

## Permisos aceptados para `/medicoadmin`

ACEs: `command.medicoadmin`, `god`, `qbcore.god`, `qbx.god`, `admin`, `superadmin`, `owner`, `group.god`, `group.admin`, `group.superadmin`, `adminpanel.superadmin`, `adminpanel.admin`, `adminpanel.mod`, `command` — o permisos `HasPermission` QB/Qbox / tabla `adminpanel_members`.
