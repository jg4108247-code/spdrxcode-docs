---
description: "Comandos, teclas y permisos de spdrx_adminmenu."
icon: terminal
---

# Comandos y permisos — `spdrx_adminmenu`

## Comandos y atajos

| Comando | Tecla | Permiso / Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `/admin` | `F9` | Staff (`adminpanel.*`) | Abre el panel de administración |
| `/report` (alias `/reporte`) | — | Todos | Abre la UI de reportes |
| — | `F2` / `F3` / `F4` / `F6` | Staff en duty | Noclip / God / Invisible / Blips |
| — | `F9` / `Esc` (en spectate) | Staff en duty | Captura silenciosa / Salir |
| — | `Ctrl + K` | Staff (panel abierto) | Búsqueda rápida |

## Jerarquía de permisos ACE

* `adminpanel.superadmin` (nivel 4) · `adminpanel.admin` (3) · `adminpanel.mod` (2) · `adminpanel.helper` (1)
* También acepta `groups` del framework y IDs en `discords = {}`.
