---
description: "Requirements, server.cfg order, and installation for code_bridge."
icon: download
---

# Installation — `code_bridge`

{% hint style="success" %}
**Direct download:** [Download `code_bridge.zip` (`v1.2.9`)](https://github.com/jg4108247-code/spdrxcode-docs/releases/latest/download/code_bridge.zip) — extract the `code_bridge/` folder directly into your `resources/` directory.
{% endhint %}

## `server.cfg` Order

```cfg
ensure ox_lib
ensure qbx_core          # or qb-core / es_extended
ensure ox_inventory
ensure sleepless_interact
ensure code_bridge       # ALWAYS before spdrx_appearance & spdrx_medico
```

Includes `@code_bridge/import.lua` and `imports/ox_inventory/{shared,client,server}.lua`.
