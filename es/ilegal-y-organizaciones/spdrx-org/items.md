---
description: "Los 7 ítems de spdrx_org listos para ox_inventory, QBCore/Qbox y ESX SQL."
icon: box-open
---

# Ítems de `spdrx_org`

Copia los **7 iconos PNG** desde `spdrx_org/install/icons/` (`org_tablet.png`, `rope.png`, `spray_can.png`, `spray_remover.png`, `dirty_money.png`, `cctv_camera.png`, `bunker_alarm.png`) a la carpeta de imágenes de tu inventario.

{% tabs %}
{% tab title="ox_inventory" %}
```lua
-- ox_inventory/data/items.lua
['org_tablet'] = {
    label = 'Tablet Táctica',
    weight = 350,
    stack = false,
    close = true,
    description = 'Tablet cifrada para gestionar territorios, contratos y diplomacia.',
    client = {
        export = 'spdrx_org.openCrimeTablet',
    },
},
['rope'] = {
    label = 'Kit de Ataduras',
    weight = 250,
    stack = true,
    close = true,
    description = 'Bridas y cuerdas tácticas para inmovilizar sujetos.',
},
['spray_can'] = {
    label = 'Spray de Graffiti',
    weight = 200,
    stack = true,
    close = true,
    description = 'Pintura en aerosol para marcar territorio de la organización.',
},
['spray_remover'] = {
    label = 'Disolvente de Graffiti',
    weight = 250,
    stack = true,
    close = true,
    description = 'Removedor químico para limpiar graffitis enemigos.',
},
['dirty_money'] = {
    label = 'Dinero Sucio',
    weight = 0,
    stack = true,
    close = false,
    description = 'Efectivo sin lavar proveniente de operaciones ilícitas.',
},
['cctv_camera'] = {
    label = 'Cámara CCTV Táctica',
    weight = 650,
    stack = true,
    close = true,
    description = 'Cámara de vigilancia instalable mediante Freecam para tu organización.',
},
['bunker_alarm'] = {
    label = 'Alarma Silenciosa de Búnker',
    weight = 500,
    stack = true,
    close = true,
    description = 'Sensor perimetral anti-intrusión (requiere al menos 1 CCTV instalada).',
},
```
{% endtab %}

{% tab title="QBCore / Qbox" %}
```lua
-- qb-core/shared/items.lua
['org_tablet']    = { name = 'org_tablet',    label = 'Tablet Táctica',         weight = 350, type = 'item', image = 'org_tablet.png',    unique = true,  useable = true,  shouldClose = true,  description = 'Tablet cifrada para organizaciones' },
['rope']          = { name = 'rope',          label = 'Kit de Ataduras',        weight = 250, type = 'item', image = 'rope.png',          unique = false, useable = true,  shouldClose = true,  description = 'Bridas tácticas para interacciones' },
['spray_can']     = { name = 'spray_can',     label = 'Spray de Graffiti',      weight = 200, type = 'item', image = 'spray_can.png',     unique = false, useable = true,  shouldClose = true,  description = 'Pintura en aerosol para territorio' },
['spray_remover'] = { name = 'spray_remover', label = 'Disolvente de Graffiti', weight = 250, type = 'item', image = 'spray_remover.png', unique = false, useable = true,  shouldClose = true,  description = 'Quita graffitis rivales' },
['dirty_money']   = { name = 'dirty_money',   label = 'Dinero Sucio',           weight = 0,   type = 'item', image = 'dirty_money.png',   unique = false, useable = false, shouldClose = false, description = 'Efectivo sin lavar' },
['cctv_camera']   = { name = 'cctv_camera',   label = 'Cámara CCTV Táctica',    weight = 650, type = 'item', image = 'cctv_camera.png',   unique = false, useable = true,  shouldClose = true,  description = 'Colocable con Freecam' },
['bunker_alarm']  = { name = 'bunker_alarm',  label = 'Alarma Silenciosa',      weight = 500, type = 'item', image = 'bunker_alarm.png',  unique = false, useable = true,  shouldClose = true,  description = 'Sensor anti-intrusión (requiere CCTV)' },
```
{% endtab %}

{% tab title="ESX (SQL)" %}
```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
    ('org_tablet', 'Tablet Táctica', 1, 0, 1),
    ('rope', 'Kit de Ataduras', 1, 0, 1),
    ('spray_can', 'Spray de Graffiti', 1, 0, 1),
    ('spray_remover', 'Disolvente de Graffiti', 1, 0, 1),
    ('cctv_camera', 'Cámara CCTV Táctica', 1, 0, 1),
    ('bunker_alarm', 'Alarma Silenciosa de Búnker', 1, 0, 1);
```
{% endtab %}
{% endtabs %}
