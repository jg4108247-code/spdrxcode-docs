---
description: "Requirements, server.cfg order, and installation for codeutils."
icon: download
---

# Installation — `codeutils`

## `server.cfg` Order

```cfg
ensure ox_lib
ensure oxmysql      # required only for /giveveh on QBCore
ensure Codeutils    # ALWAYS before spdrx_hud
```

Optional webhooks in `server/discord-token.lua` (empty by default).
