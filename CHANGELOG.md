# Changelog

## 1.3.2 · 2026-12-16

### Fixed

- Weapon prices read at the wrong weapon. The game's weapon table starts with 18 empty entries (the Half-Life 2
  weapons of `hl2/scripts/weapon_manifest.txt`); Mani skipped them to find the CS:S weapons but read the prices at
  its own index, 18 places too early. Fixed in both places:
  - the refund of a restricted weapon taken away at spawn (`mani_weapon_restrict_refund_on_spawn 1`, the default)
    paid a wrong amount, from nothing up to the $16000 cap;
  - the money check before a purchase let restricted weapons through.
- `ma_listweapons` lists the 29 weapons with their prices, instead of the 18 empty entries and the first 11 weapons.

### Changed

- Version `Mani Admin Plugin 2026 V1.3.2` (`mani_admin_plugin_version` = `1.3.2 VSP`).

## 1.3.1 · 2026-12-16

Rebuild for the Counter-Strike: Source update of 2026-12-15 (`11345315`). No change to the code or the configuration.

### Fixed

- 32-bit: the top-left messages (adverts, `ma_say` / `ma_chat`, the answers to `thetime`, `ff` and `nextmap`), the
  escape menus, the text entry boxes, the statistics windows and the reserved slot redirect reached the players empty
  on CS:S `11345315`. The 32-bit engine changed the memory layout of `KeyValues`, the objects that plugins hand to it
  for these dialogs (`IServerPluginHelpers::CreateMessage`), and it copies them with its own code, which found no
  content in the objects built with the old layout. The plugin is rebuilt with the current hl2sdk, which has the new
  layout: the 1.3.1 32-bit package needs CS:S `11345315` or newer. AMX-style menus (the default) were not affected.

### Changed

- Version `Mani Admin Plugin 2026 V1.3.1` (`mani_admin_plugin_version` = `1.3.1 VSP`).
- 64-bit: rebuilt with the same SDK, no functional change (the 64-bit `KeyValues` layout did not change).
- Built with hl2sdk `css` `286b555` and Metamod:Source `1.12-dev` `a78d029`.

### Known issue

- Not new, 1.3.0 does the same: the refund of a restricted weapon taken away at spawn, and the money check before a
  restricted purchase, read the price at the wrong place in the game's weapon table. Fixed in 1.3.2.

## 1.3.0 · 2026-10-29

First release of the remaster, built from Mani Admin Plugin 1.2.23 (2014 sources) for Counter-Strike: Source
`11003710` (2025 engine), Linux.

### Added

- 64-bit server plugin (`mani_admin_plugin_x64.so`, for `srcds_run_64`), next to the 32-bit one.
- `gametypes.txt` accepts `linux64_*` keys and a `vfuncs_linux64` section, read first by the 64-bit plugin (optional:
  none is needed today, the offsets are the same in 32 and 64 bits).
- `cfg/mani_skins.cfg` and `cfg/mani_quake_sounds.cfg` (Mani's own files from the skins and quake sounds packs), which
  `mani_server.cfg` executes but the plugin package did not contain.
- Reproducible build: `Makefile`, `build.sh` (AlliedModders' build container), `tools/package.sh`.
- `tools/vtable.py` (reads a game vtable, 32 or 64-bit) and `tools/mani_verify.sp` (test plugin).

### Fixed

- Loading: `.vdf` files give the full file name of the plugin (the engine no longer adds `_i486`).
- `gametypes.txt`: 19 virtual function offsets updated for today's `CCSPlayer` and weapons, `spawn_point_control`
  (`LevelInit`) 2 → 3, game rules read from the `g_pGameRules` symbol.
- Empty map lists in the admin menus and votes: `custom/mani_maplist/` filled with the stock maps, and map names are
  checked as `maps/<name>.bsp` (`IVEngineServer::IsMapValid` of the current SDK).
- Crash of `ma_restrict` (and of the other weapon commands) when a weapon is missing from the game's weapon list.
- 64-bit: ELF64 symbol tables, member function pointers with a zeroed `this` adjustment, vtables read as pointers in
  `ma_vfuncs` / `ma_autovfunc`, weapon info offsets (name and price), address sorting without truncation.
- Builds with a current compiler and the current SDK (C++11 `make_pair`, `ISERVERPLUGINCALLBACKS004`, no modified SDK).

### Changed

- Version `Mani Admin Plugin 2026 V1.3.0` (`mani_admin_plugin_version` = `1.3.0 VSP`).
- Out-of-date warnings for `gametypes.txt` and `english.cfg` point to this repository (mani-admin-plugin.com is gone).
- `language/english.cfg` of 1.2.23 (adds texts of the 1.2.23 code).
- Console output always uses `Msg()`: the engine's `ConMsg` was found by decoding machine code that changed.
- The `name Flower` examples of `cexeclist_*.txt` are commented out: clients ignore `name` sent by a server.

### Removed

- Windows binaries and project files, Metamod variant (the server plugin does the same and loads next to Metamod).
- Reserved slots "fill slot" detours (their engine functions no longer exist): built out with `MANI_NO_DETOURS`.

## 1.2.22.15 · 2013

Last release of Mani Admin Plugin for CS:S, by Mani.
