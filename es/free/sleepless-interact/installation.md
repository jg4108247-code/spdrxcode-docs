---
description: "Requisitos, orden en server.cfg e instalación de sleepless_interact."
icon: download
---

# Instalación — `sleepless_interact`

{% hint style="success" %}
**Enlaces oficiales directos:**
* **GitHub:** [https://github.com/Sleepless-Development/sleepless_interact](https://github.com/Sleepless-Development/sleepless_interact)
* **Descarga ZIP:** [https://github.com/Sleepless-Development/sleepless_interact/releases/latest/download/sleepless_interact.zip](https://github.com/Sleepless-Development/sleepless_interact/releases/latest/download/sleepless_interact.zip)
* **Docs oficiales:** [https://sleeplessdevelopment.dev/docs/interact](https://sleeplessdevelopment.dev/docs/interact)
{% endhint %}

## Orden en `server.cfg`

```cfg
ensure ox_lib
ensure sleepless_interact   # NO ejecutes ox_target ni qtarget a la vez

setr sleepless:ui:primary "#31a4fc"
setr sleepless_interact:ui:primary "#ad1113"
```
