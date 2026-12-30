---
description: "Requirements, server.cfg order, and installation for spdrx_radio."
icon: download
---

# Installation — `spdrx_radio`

## Dependencies

* `qb-core` (`Qbox` compat), `ox_lib`, `pma-voice`

## `server.cfg` Order

```cfg
ensure qb-core
ensure ox_lib
ensure pma-voice
ensure spdrx_radio
```
