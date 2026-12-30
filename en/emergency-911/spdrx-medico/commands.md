---
description: "Commands, keybinds, and permissions for spdrx_medico."
icon: terminal
---

# Commands & permissions — `spdrx_medico`

## Commands

| Command | Key | Permission / Access | Description |
| :--- | :--- | :--- | :--- |
| `/medicoadmin` / `/adminmedico` | — | Admin (`isMedicoAdmin`) | Open live Admin Studio |
| `/bossmedico` / `/jefemedico` | — | EMS Boss | Open Boss Menu & clinical records |
| `/seguromedico` | — | Everyone | Open medical insurance UI |
| `/monitormedico` | — | EMS / Everyone | Toggle ECG monitor |
| `/emsJobMenu` | `F6` | Jobs in `Config.EmsJobs` | Quick EMS menu |
| `/revive [id]` | — | Admin | Revive target player (`server/customize.lua`) |
| `/reviveall`, `/revivearea` | — | Admin (ESX) | Revive all or area |
| `/kill [id]` | — | Admin (QB/Qbox) | Kill target player |
| `/viewdeathcount`, `/resetdeathcount` | — | User / Admin (ESX) | Death counter if `CompleteDeath.enabled = true` |

## Accepted Permissions for `/medicoadmin`

ACEs: `command.medicoadmin`, `god`, `qbcore.god`, `qbx.god`, `admin`, `superadmin`, `owner`, `group.god`, `group.admin`, `group.superadmin`, `adminpanel.superadmin`, `adminpanel.admin`, `adminpanel.mod`, `command` — or QB/Qbox `HasPermission` / `adminpanel_members` table.
