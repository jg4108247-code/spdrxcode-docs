---
description: "Complete list of all 16 spdrx_medico items ready to copy into ox_inventory."
icon: box-open
---

# `spdrx_medico` Items

Copy all **15 PNG icons** from `spdrx_medico/install/images/` into `ox_inventory/web/images/`.

{% hint style="warning" %}
`recoveredbullet` is included in `install/ox_inventory_items.lua`, but has **no PNG icon** inside `install/images/`.
{% endhint %}

## Items Overview (16)

| Item | Label | Weight | Usage |
| :--- | :--- | :--- | :--- |
| `medikit` | Botiquín Médico | `165` | General heal (`5s`, consumed) |
| `medbag` | Maletín Médico | `350` | Portable EMS bag |
| `defib` | Desfibrilador | `225` | Revive patients (`12s`, reusable) |
| `sedative` | Sedante | `15` | Controlled sedation (`8s`, consumed) |
| `tweezers` | Pinzas Quirúrgicas | `10` | Treats gunshot wounds (`shot`) |
| `suturekit` | Kit de Sutura | `25` | Treats stab wounds (`stabbed`) |
| `icepack` | Compresa Fría | `30` | Treats blunt trauma (`beat`) |
| `burncream` | Crema para Quemaduras | `20` | Treats burns (`burned`) |
| `morphine30` | Morfina 30MG | `5` | Painkiller (`120s`) |
| `morphine15` | Morfina 15MG | `5` | Painkiller (`50s`) |
| `perc30` | Percocet 30MG | `5` | Painkiller (`60s`) |
| `perc10` | Percocet 10MG | `5` | Painkiller (`45s`) |
| `perc5` | Percocet 5MG | `5` | Painkiller (`30s`) |
| `vic10` | Vicodin 10MG | `5` | Painkiller (`40s`) |
| `vic5` | Vicodin 5MG | `5` | Painkiller (`20s`) |
| `recoveredbullet` | Bala Recuperada | `1` | Extracted projectile |

## Copy-paste for `ox_inventory/data/items.lua`

{% code title="ox_inventory/data/items.lua" %}
```lua
['medikit'] = { label = 'Botiquín Médico', weight = 165, stack = true, close = true, description = 'Botiquín de primeros auxilios para tratar heridas y restaurar salud.', client = { image = 'medikit.png' } },
['medbag'] = { label = 'Maletín Médico', weight = 350, stack = false, close = true, description = 'Maletín portátil EMS con material médico de emergencia.', client = { image = 'medbag.png' } },
['defib'] = { label = 'Desfibrilador', weight = 225, stack = false, close = true, description = 'Equipo de reanimación cardiopulmonar para revivir pacientes.', client = { image = 'defib.png' } },
['sedative'] = { label = 'Sedante', weight = 15, stack = true, close = true, description = 'Jeringa sedante de uso médico controlado.', client = { image = 'sedative.png' } },
['tweezers'] = { label = 'Pinzas Quirúrgicas', weight = 10, stack = true, close = true, description = 'Pinzas estériles para extraer proyectiles o cuerpos extraños.', client = { image = 'tweezers.png' } },
['suturekit'] = { label = 'Kit de Sutura', weight = 25, stack = true, close = true, description = 'Hilo y aguja quirúrgica para cerrar heridas cortopunzantes.', client = { image = 'suturekit.png' } },
['icepack'] = { label = 'Compresa Fría', weight = 30, stack = true, close = true, description = 'Bolsa de hielo para reducir inflamación y traumas por golpes.', client = { image = 'icepack.png' } },
['burncream'] = { label = 'Crema para Quemaduras', weight = 20, stack = true, close = true, description = 'Pomada clínica para tratar quemaduras leves y graves.', client = { image = 'burncream.png' } },
['morphine30'] = { label = 'Morfina 30MG', weight = 5, stack = true, close = true, description = 'Analgésico fuerte de larga duración (120s).', client = { image = 'morphine30.png' } },
['morphine15'] = { label = 'Morfina 15MG', weight = 5, stack = true, close = true, description = 'Analgésico médico de duración media (50s).', client = { image = 'morphine15.png' } },
['perc30'] = { label = 'Percocet 30MG', weight = 5, stack = true, close = true, description = 'Analgésico para aliviar dolores severos (60s).', client = { image = 'perc30.png' } },
['perc10'] = { label = 'Percocet 10MG', weight = 5, stack = true, close = true, description = 'Analgésico moderado de uso clínico (45s).', client = { image = 'perc10.png' } },
['perc5'] = { label = 'Percocet 5MG', weight = 5, stack = true, close = true, description = 'Analgésico suave de rápida absorción (30s).', client = { image = 'perc5.png' } },
['vic10'] = { label = 'Vicodin 10MG', weight = 5, stack = true, close = true, description = 'Pastillas analgésicas para dolor moderado (40s).', client = { image = 'vic10.png' } },
['vic5'] = { label = 'Vicodin 5MG', weight = 5, stack = true, close = true, description = 'Pastillas analgésicas suaves (20s).', client = { image = 'vic5.png' } },
['recoveredbullet'] = { label = 'Bala Recuperada', weight = 1, stack = true, close = false, description = 'Proyectil extraído durante una intervención quirúrgica.' },
```
{% endcode %}
