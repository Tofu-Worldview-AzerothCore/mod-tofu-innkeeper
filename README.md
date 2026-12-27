# mod-tofu-innkeeper

An innkeeper, Kreemo, whose menu lives in a YAML file you can edit and reload while the server runs.

<!-- screenshot: Kreemo's menu with pages, teleports, and a vendor button (docs/mod-tofu-innkeeper.png) -->

- Each menu entry is a page of text, a teleport, or a vendor list.
- `.reload config` applies edits live, and players never need to clear their client cache.
- Keeps the stock innkeeper buttons: set hearthstone, shop, and Hallow's End.
- The menu format follows mod-pocket-portal's, plus a long form.

## Install

Clone into `modules/` of your AzerothCore source, re-run CMake, and rebuild. Copy `conf/tofu_innkeeper.conf.dist` to `tofu_innkeeper.conf` and `conf/tofu_innkeeper_menu.yml.dist` to `tofu_innkeeper_menu.yml`. Spawn him with `.npc add 900003`.

MIT License. Part of [Tofu Worldview](https://github.com/Tofu-Worldview-AzerothCore).
