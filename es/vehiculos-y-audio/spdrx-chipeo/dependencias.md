---
description: "Paquete de assets obligatorio spdrx_chipeo_assets: 25 modelos 3D (.ydr/.ytd) y 9 animaciones hidráulicas (.ycd) para spdrx_chipeo."
icon: puzzle-piece
---

# Dependencias — `spdrx_chipeo_assets`

Este recurso es la **dependencia obligatoria de modelos y animaciones** de [`spdrx_chipeo`](README.md). No contiene scripts Lua, SQL ni configuración — solo archivos stream.

* **Versión:** `2.5.3` · **Autor:** Spdrx Group · **Tamaño total:** ~**89.61 MB** (60 archivos)

## Orden en `server.cfg`

```cfg
ensure spdrx_chipeo_assets   # SIEMPRE antes de spdrx_chipeo
ensure spdrx_chipeo
```

## Inventario de archivos (`stream/`)

* **1 manifiesto `.ytyp`:** `spdrx_chipeo_assets.ytyp` (`DLC_ITYP_REQUEST`).
* **25 modelos `.ydr` + 25 texturas `.ytd` externas:**
  * **Accesorios y muebles (4):** `spdrx_botellas_anim`, `spdrx_nevera_chipeo`, `spdrx_rack_tripode`, `spdrx_tabla`.
  * **Cajas, paredes, columnas y Medusas (11):** `spdrx_caja_bocinarec_1`, `spdrx_caja_bocinarec_2`, `spdrx_cajon_ada`, `spdrx_cajon_doble`, `spdrx_columna_forro`, `spdrx_la_chukiada`, `spdrx_medusa_1`, `spdrx_medusa_2`, `spdrx_medusa_3`, `spdrx_pared_18`, `spdrx_pared_medias`.
  * **Muros Mona / MonaA (10):** `spdrx_monaa`, `spdrx_monaa2`, `spdrx_monaa3`, `spdrx_monaa4`, `spdrx_mona_azul`, `spdrx_mona_negra`, `spdrx_mona_plata`, `spdrx_mona_roja`, `spdrx_mona_titanio`, `spdrx_mona_verde`.
* **9 diccionarios de animación `.ycd`:**
  * **Botellas (2):** `spdrx_botellas_down`, `spdrx_botellas_up`.
  * **Hidráulicos (7):** `spdrx_monaa2_hyd`, `spdrx_monaa3_hyd`, `spdrx_monaa4_hyd`, `spdrx_mona_azul_hyd`, `spdrx_mona_plata_hyd`, `spdrx_mona_roja_hyd`, `spdrx_mona_verde_hyd`.
