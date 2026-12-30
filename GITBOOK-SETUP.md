---
description: Guía rápida para conectar esta documentación a GitBook (Git Sync y variantes de idioma ES/EN).
---

# Configurar GitBook / GitBook Setup

Esta carpeta está lista para conectarse directamente a **GitBook** sin editar ni una línea. Puedes usarla de **dos formas**:

{% tabs %}
{% tab title="Opción 1: Selector ES / EN (Recomendada)" %}
Ideal para tener un **desplegable oficial de idioma** (`Español` / `English`) en la cabecera de tu GitBook:

1. Sube el contenido de `gitbook-docs/` a un repositorio de GitHub (por ejemplo `spdrx-docs`).
2. En GitBook, crea **2 Spaces** dentro de tu Docs Site:
   * Space 1: **Spdrx Docs (ES)**
   * Space 2: **Spdrx Docs (EN)**
3. Activa **Git Sync** en cada Space apuntando al mismo repositorio:
   * Para **ES**: `Project Directory` = `es` (lee `es/.gitbook.yaml` y `es/SUMMARY.md`).
   * Para **EN**: `Project Directory` = `en` (lee `en/.gitbook.yaml` y `en/SUMMARY.md`).
4. En tu Docs Site → **Structure / Variants**, añade ambos Spaces como variantes (`Español` / `English`) con `Español` como predeterminado (o `English` si vendes principalmente en inglés).
{% endtab %}

{% tab title="Opción 2: Un solo Space" %}
Más rápida si solo quieres un único espacio con ambos idiomas en la barra lateral:

1. Sube el contenido de `gitbook-docs/` a un repositorio de GitHub.
2. En GitBook, abre tu Space → **Settings → Git Sync → GitHub**.
3. Conecta el repositorio dejando `Project Directory` vacío (`/`) — leerá el `.gitbook.yaml` y el `SUMMARY.md` de la raíz con las secciones **Español** y **English**.
{% endtab %}
{% endtabs %}

{% hint style="success" %}
Cada vez que hagas `git push` a la rama conectada (ej. `main`), GitBook sincronizará y publicará los cambios automáticamente en segundos.
{% endhint %}

## Subir a GitHub (rápido)

```bash
cd "C:\Users\jg410\OneDrive\Desktop\Spdrx\gitbook-docs"
git init
git add .
git commit -m "docs: initial bilingual GitBook documentation for Spdrx resources"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/spdrx-docs.git
git push -u origin main
```

{% hint style="warning" %}
Antes de publicar el repositorio, recuerda que esta documentación **no contiene webhooks ni tokens reales**. Sin embargo, revisa los avisos de la página de **Seguridad y producción** (`es/inicio-rapido/seguridad-y-produccion.md`) respecto a tus scripts en `unlocked/`.
{% endhint %}
