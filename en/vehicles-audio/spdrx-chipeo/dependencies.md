---
description: "Required asset pack spdrx_chipeo_assets: 25 3D models (.ydr/.ytd) and 9 hydraulic animation dicts (.ycd) for spdrx_chipeo."
icon: puzzle-piece
---

# Dependencies — `spdrx_chipeo_assets`

This resource is the **required streaming models & animations dependency** for [`spdrx_chipeo`](README.md). No Lua scripts, SQL, or config — pure streamed assets.

* **Version:** `2.5.3` · **Author:** Spdrx Group · **Total size:** ~**89.61 MB** (60 files)

## `server.cfg` Order

```cfg
ensure spdrx_chipeo_assets   # ALWAYS before spdrx_chipeo
ensure spdrx_chipeo
```

## Asset Inventory (`stream/`)

* **1 `.ytyp` manifest:** `spdrx_chipeo_assets.ytyp` (`DLC_ITYP_REQUEST`).
* **25 `.ydr` models + 25 paired `.ytd` external texture dicts:**
  * **Accessories & stands (4):** `spdrx_botellas_anim`, `spdrx_nevera_chipeo`, `spdrx_rack_tripode`, `spdrx_tabla`.
  * **Boxes, walls, columns & Medusas (11):** `spdrx_caja_bocinarec_1`, `spdrx_caja_bocinarec_2`, `spdrx_cajon_ada`, `spdrx_cajon_doble`, `spdrx_columna_forro`, `spdrx_la_chukiada`, `spdrx_medusa_1`, `spdrx_medusa_2`, `spdrx_medusa_3`, `spdrx_pared_18`, `spdrx_pared_medias`.
  * **Mona / MonaA walls (10):** `spdrx_monaa`, `spdrx_monaa2`, `spdrx_monaa3`, `spdrx_monaa4`, `spdrx_mona_azul`, `spdrx_mona_negra`, `spdrx_mona_plata`, `spdrx_mona_roja`, `spdrx_mona_titanio`, `spdrx_mona_verde`.
* **9 `.ycd` animation dicts:**
  * **Bottles (2):** `spdrx_botellas_down`, `spdrx_botellas_up`.
  * **Hydraulics (7):** `spdrx_monaa2_hyd`, `spdrx_monaa3_hyd`, `spdrx_monaa4_hyd`, `spdrx_mona_azul_hyd`, `spdrx_mona_plata_hyd`, `spdrx_mona_roja_hyd`, `spdrx_mona_verde_hyd`.
