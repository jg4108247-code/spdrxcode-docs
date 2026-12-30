---
description: "Requirements, server.cfg order, and installation for sleepless_interact."
icon: download
---

# Installation — `sleepless_interact`

{% hint style="success" %}
**Official Direct Links:**
* **GitHub:** [https://github.com/Sleepless-Development/sleepless_interact](https://github.com/Sleepless-Development/sleepless_interact)
* **Latest ZIP:** [https://github.com/Sleepless-Development/sleepless_interact/releases/latest/download/sleepless_interact.zip](https://github.com/Sleepless-Development/sleepless_interact/releases/latest/download/sleepless_interact.zip)
* **Official Docs:** [https://sleeplessdevelopment.dev/docs/interact](https://sleeplessdevelopment.dev/docs/interact)
{% endhint %}

## `server.cfg` Order

```cfg
ensure ox_lib
ensure sleepless_interact   # Do NOT run ox_target or qtarget alongside it

setr sleepless:ui:primary "#31a4fc"
setr sleepless_interact:ui:primary "#ad1113"
```
