---
description: "Los 28 ítems de spdrx_chipeo (4 base, 5 portátiles y 19 equipos vehiculares) listos para ox_inventory y ESX SQL."
icon: box-open
---

# Ítems de `spdrx_chipeo` (28)

Copia las **28 imágenes PNG** desde `spdrx_chipeo/install/images/` hacia `ox_inventory/web/images/`.

{% hint style="info" %}
`spdrx_chipeo` requiere `ox_inventory` en `bridge/server.lua`. La pestaña ESX SQL se incluye solo como referencia de base de datos.
{% endhint %}

{% tabs %}
{% tab title="ox_inventory (Recomendado)" %}
```lua
-- Base (4)
['spdrx_chipeo'] = { label = 'Radio Spdrx Chipeo', weight = 1200, stack = false, close = true, consume = 0, server = { export = 'spdrx_chipeo.useRadio' }, client = { image = 'spdrx_chipeo.png' } },
['spdrx_usb_128'] = { label = 'USB Spdrx 128 GB', weight = 100, stack = false, close = true, server = { export = 'spdrx_chipeo.useUsb' }, client = { image = 'spdrx_usb_128.png' } },
['spdrx_usb_512'] = { label = 'USB Spdrx 512 GB', weight = 100, stack = false, close = true, server = { export = 'spdrx_chipeo.useUsb' }, client = { image = 'spdrx_usb_512.png' } },
['spdrx_usb_1tb'] = { label = 'USB Spdrx 1 TB', weight = 100, stack = false, close = true, server = { export = 'spdrx_chipeo.useUsb' }, client = { image = 'spdrx_usb_1tb.png' } },

-- Portátiles (5)
['spdrx_nevera_chipeo'] = { label = 'Nevera de Chipeo Blue', weight = 3000, stack = false, close = true, consume = 0, server = { export = 'spdrx_chipeo.useNevera' }, client = { image = 'spdrx_nevera_chipeo.png' } },
['spdrx_la_chukiada'] = { label = 'La Chukiada', weight = 2500, stack = false, close = true, consume = 0, server = { export = 'spdrx_chipeo.useMedusa' }, client = { image = 'spdrx_la_chukiada.png' } },
['spdrx_medusa_1'] = { label = 'Medusa Carmesí', weight = 2000, stack = false, close = true, consume = 0, server = { export = 'spdrx_chipeo.useMedusa' }, client = { image = 'spdrx_medusa_1.png' } },
['spdrx_medusa_2'] = { label = 'Medusa Cobalto', weight = 2000, stack = false, close = true, consume = 0, server = { export = 'spdrx_chipeo.useMedusa' }, client = { image = 'spdrx_medusa_2.png' } },
['spdrx_medusa_3'] = { label = 'Medusa Morada Spider', weight = 2000, stack = false, close = true, consume = 0, server = { export = 'spdrx_chipeo.useMedusa' }, client = { image = 'spdrx_medusa_3.png' } },

-- Equipo vehicular (19) — usar archivo completo install/items/ox_inventory.lua
['spdrx_monaa4'] = { label = 'Spdrx Titan X (Retráctil 15KW)', weight = 6000, stack = true, close = true, client = { image = 'spdrx_monaa4.png' } },
['spdrx_monaa3'] = { label = 'Code X Spdrx (Pro Hidráulica)', weight = 5500, stack = true, close = true, client = { image = 'spdrx_monaa3.png' } },
['spdrx_monaa2'] = { label = 'La Mona 2 (Hidráulica)', weight = 5000, stack = true, close = true, client = { image = 'spdrx_monaa2.png' } },
['spdrx_mona_verde'] = { label = 'Mona Sombra Verde (Hidráulica)', weight = 5200, stack = true, close = true, client = { image = 'spdrx_mona_verde.png' } },
['spdrx_mona_roja'] = { label = 'Mona Roja Turbo (Hidráulica)', weight = 5200, stack = true, close = true, client = { image = 'spdrx_mona_roja.png' } },
['spdrx_mona_plata'] = { label = 'Mona Plata Edición (Hidráulica)', weight = 5400, stack = true, close = true, client = { image = 'spdrx_mona_plata.png' } },
['spdrx_mona_azul'] = { label = 'Mona Coder Azul (Hidráulica)', weight = 5100, stack = true, close = true, client = { image = 'spdrx_mona_azul.png' } },
['spdrx_monaa'] = { label = 'La Mona (Pared)', weight = 4500, stack = true, close = true, client = { image = 'spdrx_monaa.png' } },
['spdrx_mona_negra'] = { label = 'Mona Negra Stealth (Estática)', weight = 4600, stack = true, close = true, client = { image = 'spdrx_mona_negra.png' } },
['spdrx_mona_titanio'] = { label = 'Mona Titanio (Estática)', weight = 4700, stack = true, close = true, client = { image = 'spdrx_mona_titanio.png' } },
['spdrx_pared_18'] = { label = 'Pared 18"', weight = 4500, stack = true, close = true, client = { image = 'spdrx_pared_18.png' } },
['spdrx_cajon_doble'] = { label = 'Cajón Doble', weight = 3000, stack = true, close = true, client = { image = 'spdrx_cajon_doble.png' } },
['spdrx_pared_medias'] = { label = 'Pared Medias', weight = 3000, stack = true, close = true, client = { image = 'spdrx_pared_medias.png' } },
['spdrx_cajon_ada'] = { label = 'Cajón Ada', weight = 3000, stack = true, close = true, client = { image = 'spdrx_cajon_ada.png' } },
['spdrx_caja_bocinarec_1'] = { label = 'Caja Bocina Rec 1', weight = 2000, stack = true, close = true, client = { image = 'spdrx_caja_bocinarec_1.png' } },
['spdrx_caja_bocinarec_2'] = { label = 'Caja Bocina Rec 2', weight = 2000, stack = true, close = true, client = { image = 'spdrx_caja_bocinarec_2.png' } },
['spdrx_columna_forro'] = { label = 'Columna Forro', weight = 2000, stack = true, close = true, client = { image = 'spdrx_columna_forro.png' } },
['spdrx_rack_tripode'] = { label = 'Rack Trípode Original', weight = 2000, stack = true, close = true, client = { image = 'spdrx_rack_tripode.png' } },
['spdrx_tabla'] = { label = 'Tabla Base', weight = 1200, stack = true, close = true, client = { image = 'spdrx_tabla.png' } },
```
{% endtab %}

{% tab title="ESX (SQL)" %}
```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
  ('spdrx_chipeo', 'Radio Spdrx Chipeo', 1, 0, 1),
  ('spdrx_usb_128', 'USB Spdrx 128 GB', 1, 0, 1),
  ('spdrx_usb_512', 'USB Spdrx 512 GB', 1, 0, 1),
  ('spdrx_usb_1tb', 'USB Spdrx 1 TB', 1, 0, 1),
  ('spdrx_nevera_chipeo', 'Nevera de Chipeo Blue', 3, 0, 1),
  ('spdrx_la_chukiada', 'La Chukiada', 2, 0, 1),
  ('spdrx_medusa_1', 'Medusa Carmesí', 2, 0, 1),
  ('spdrx_medusa_2', 'Medusa Cobalto', 2, 0, 1),
  ('spdrx_medusa_3', 'Medusa Morada Spider', 2, 0, 1),
  ('spdrx_mona_verde', 'Mona Sombra Verde (Hidráulica)', 5, 0, 1),
  ('spdrx_mona_roja', 'Mona Roja Turbo (Hidráulica)', 5, 0, 1),
  ('spdrx_mona_plata', 'Mona Plata Edición (Hidráulica)', 5, 0, 1),
  ('spdrx_mona_azul', 'Mona Coder Azul (Hidráulica)', 5, 0, 1),
  ('spdrx_monaa4', 'Spdrx Titan X (Retráctil 15KW)', 6, 0, 1),
  ('spdrx_monaa3', 'Code X Spdrx (Pro Hidráulica)', 5, 0, 1),
  ('spdrx_monaa2', 'La Mona 2 (Hidráulica)', 5, 0, 1),
  ('spdrx_monaa', 'La Mona (Pared)', 5, 0, 1),
  ('spdrx_mona_negra', 'Mona Negra Stealth (Estática)', 5, 0, 1),
  ('spdrx_mona_titanio', 'Mona Titanio (Estática)', 5, 0, 1),
  ('spdrx_pared_18', 'Pared 18"', 5, 0, 1),
  ('spdrx_cajon_doble', 'Cajón Doble', 3, 0, 1),
  ('spdrx_pared_medias', 'Pared Medias', 3, 0, 1),
  ('spdrx_cajon_ada', 'Cajón Ada', 3, 0, 1),
  ('spdrx_caja_bocinarec_1', 'Caja Bocina Rec 1', 2, 0, 1),
  ('spdrx_caja_bocinarec_2', 'Caja Bocina Rec 2', 2, 0, 1),
  ('spdrx_columna_forro', 'Columna Forro', 2, 0, 1),
  ('spdrx_rack_tripode', 'Rack Trípode Original', 2, 0, 1),
  ('spdrx_tabla', 'Tabla Base', 1, 0, 1);
```
{% endtab %}
{% endtabs %}
