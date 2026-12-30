---
description: General FAQ, documentation conventions, and support ticket guidelines.
icon: circle-question
---

# Support & FAQ

## Documentation Conventions

* Every command, configuration key, export, event, and SQL table documented here was extracted directly from the actual source code.
* Where an included `README.md` was outdated compared to the real code (e.g. `spdrx_safezones`, `spdrx_adminmenu`, `spdrx_appearance`), **these pages always reflect the real source behavior** and call out the difference.
* No real Discord webhooks, bot tokens, or private keys appear in this documentation; placeholders such as `YOUR_WEBHOOK_URL` or `YOUR_BOT_TOKEN` are always used.

## Frequently Asked Questions

### What if I already use `ox_target` and want to switch to `sleepless_interact`?
Remove or comment out `ensure ox_target` (and `ensure qtarget`) in `server.cfg`. `sleepless_interact` declares `provides 'ox_target'` and `provides 'qtarget'`, intercepting their exports automatically.

### Do I need to manually import every `.sql` file?
Almost all Spdrx scripts (`spdrx_adminmenu`, `spdrx_anuncios`, `spdrx_appearance`, `spdrx_banking`, `spdrx_chipeo`, `spdrx_medico`, `spdrx_org`, `spdrx_safezones`) **auto-create and auto-migrate their tables** on startup when `oxmysql` is running. Manual `.sql` import is still recommended on fresh databases to confirm privileges.

### Why don't edits to `spdrx_medico/config/config.lua` take effect?
`spdrx_medico` includes **Admin Studio** (`/medicoadmin`), which persists live settings in MySQL (`spdrx_medico_settings`), server KVP, and `data/medicoadmin.json` — overriding `config/config.lua`. Edit live settings inside `/medicoadmin`.

### How do I switch script languages?
* Built-in `es` & `en`: `spdrx_anuncios`, `spdrx_banking`, `spdrx_chipeo`, `spdrx_medico`, `spdrx_org`.
* Multi-language: `spdrx_multi` (7 locales), `spdrx_appearance` (9 locales).
* Currently hardcoded in Spanish: `spdrx_adminmenu`, `spdrx_chat`, `spdrx_hud`, `spdrx_radio`, `spdrx_safezones`.

### What should I include when opening a support ticket?
1. Exact resource name and version.
2. Framework & inventory (`qbx_core` / `qb-core` / `es_extended`, `ox_inventory`, etc.).
3. Full error output from **F8 (client)** and **server console**.
4. Relevant `server.cfg` snippet (with tokens/webhooks removed).
5. Exact steps to reproduce the issue.
