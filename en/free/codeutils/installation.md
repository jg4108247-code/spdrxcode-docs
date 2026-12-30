---
description: "Requirements, server.cfg order, and installation for codeutils."
icon: download
---

# Installation — `Codeutils`

{% hint style="success" %}
**Direct download:** [Download `Codeutils.zip` (`v1.1.0`)](https://github.com/jg4108247-code/spdrxcode-docs/releases/latest/download/Codeutils.zip) — extract the `Codeutils/` folder directly into your `resources/` directory.
{% endhint %}

## `server.cfg` Order

```cfg
ensure ox_lib
ensure oxmysql      # required only for /giveveh on QBCore
ensure Codeutils    # ALWAYS before spdrx_hud
```

Optional webhooks in `server/discord-token.lua` (empty by default).
