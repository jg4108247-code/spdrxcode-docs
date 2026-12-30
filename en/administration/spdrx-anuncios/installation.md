---
description: "Requirements, server.cfg order, and installation for spdrx_anuncios."
icon: download
---

# Installation — `spdrx_anuncios`

## Dependencies

* **Required:** `oxmysql`, `ox_lib`
* **Optional:** `spdrx_adminmenu`

## `server.cfg` Order

```cfg
ensure oxmysql
ensure ox_lib
ensure spdrx_anuncios

add_ace group.admin anuncios.admin allow
```

## Database

Import `sql/spdrx_anuncios.sql` (also auto-creates with KVP→SQL migration). Table: `spdrx_anuncios`.

{% hint style="danger" %}
Replace the pre-populated Discord webhook URL in `config/sv_config.lua` before going live.
{% endhint %}
