<p align="center">
  <img src="https://raw.githubusercontent.com/IsaiahAnson/RotDurability/main/assets/banner.svg" width="100%" alt="RotDurability, a Grain Rot mod by Mentalize. Durability as uses left, not a percentage. Client-side, Cosmetic only, UE4SS." />
</p>

<h1 align="center">RotDurability</h1>

<p align="center">
  <strong>Shows weapon durability as uses remaining instead of a percentage, plus live DPS on the damage row.</strong>
</p>

<p align="center">
  <img alt="Game" src="https://img.shields.io/badge/Game-Grain%20Rot%20(UE%205.7)-0f766e?style=flat-square" />
  <img alt="Framework" src="https://img.shields.io/badge/Framework-UE4SS%20Lua-1e3a5f?style=flat-square" />
  <img alt="Scope" src="https://img.shields.io/badge/Scope-Client--Side%20Cosmetic-10b981?style=flat-square" />
  <a href="https://thunderstore.io/c/grain-rot/p/Mentalize/RotDurability/"><img alt="Thunderstore" src="https://img.shields.io/thunderstore/v/Mentalize/RotDurability?style=flat-square&label=Thunderstore&color=0f766e" /></a>
  <a href="https://github.com/IsaiahAnson/RotDurability/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/License-All%20Rights%20Reserved-d97706?style=flat-square" /></a>
  <br />
  <img alt="Lua" src="https://img.shields.io/badge/lua-%232C2D72.svg?style=flat-square&logo=lua&logoColor=white" />
  <img alt="Unreal Engine" src="https://img.shields.io/badge/unrealengine-%23313131.svg?style=flat-square&logo=unrealengine&logoColor=white" />
  <img alt="Steam" src="https://img.shields.io/badge/steam-%23000000.svg?style=flat-square&logo=steam&logoColor=white" />
  <a href="https://github.com/IsaiahAnson/RotDurability"><img alt="GitHub" src="https://img.shields.io/badge/github-%23121011.svg?style=flat-square&logo=github&logoColor=white" /></a>
</p>

<p align="center">
  <a href="https://thunderstore.io/c/grain-rot/p/Mentalize/RotDurability/"><img src="https://raw.githubusercontent.com/IsaiahAnson/RotDurability/stats/downloads.svg" width="100%" alt="Download count and latest version on Thunderstore. Get it on Thunderstore." /></a>
</p>

---

**RotDurability** displays durability as **uses remaining** instead of a percentage, plus a **DPS** figure on the damage row — a UE4SS mod for [Grain Rot](https://store.steampowered.com/app/4450620/).

The inspect panel shows durability as a percentage, so every weapon on a shop shelf reads **100%** and there is no way to tell which one lasts longer. A knife at 100% and a club at 100% are not remotely the same purchase.

```text
Durability:   47 / 60 uses          instead of   Durability:   100%
Damage:       12-28  (30 dps)       instead of   Damage:       12-28
```

Now the comparison is obvious: 60 swings out of a club versus 15 out of a knife, and the damage numbers tell you which one kills faster rather than just which one hits harder.

---

## What It Does

- **Uses Remaining:** Durability is stored as points, and every weapon spends a different number of points per swing. A club with 300 points spending 5 a hit gets 60 swings; a knife with 75 points also spending 5 gets 15. The panel shows the number that actually matters.
- **DPS:** Damage per second from the weapon's real attack cadence, not just its damage range. A hard, slow club and a weak, fast blade land in very different places once speed is accounted for.
- **Enchantment Aware:** Both update live and account for **enchantments** — bonus damage is read off that specific item, so Blazing, Infested, and Reinforced variants each show their own DPS with no setup and no lookup tables.
- **No Demolition Inflation:** **Demolition Power is deliberately excluded from DPS.** It only applies to breakable scenery, so folding it in would flatter crowbars and mallets and make the number useless for comparing weapons against enemies.

---

## How It Knows

Per-use costs and attack speeds for the base game's weapons ship with the mod, so the numbers are right the first time you look — on a fresh save, in a shop, before buying anything.

Anything not covered is learned as you play:

| Source | Covers |
| --- | --- |
| Browsing a weapon in a **shop** | Exact per-use cost from the game's own item data |
| **Using** a weapon | Cost inferred from durability falling — catches dungeon loot shops never sell |
| **Swinging** a melee weapon | Attack cadence timed from real swings |

What it learns persists between sessions in two plain-text files under `%LOCALAPPDATA%\Helden\Saved\`, both safe to delete; they refill on their own.

If a weapon's cost genuinely is not known yet, it shows honest durability **points** rather than inventing a use count. A wrong number is worse than a plain one.

---

## Notes

- **Client-Side and Cosmetic:** Only text in your own inspect panel is rewritten. No gameplay values change, nothing is sent to other players, and it is safe in multiplayer whether or not anyone else runs it.
- **Untouched Panels:** Furniture, character, and treasure inspect panels are left untouched.
- **Sustained-Fire Weapons:** Weapons like the Rot Burner drain durability continuously rather than per shot, so they keep showing points — "uses" would be a fabricated unit for them.

---

## Install

- **Mod Manager (Recommended):** Install from [Thunderstore](https://thunderstore.io/c/grain-rot/p/Mentalize/RotDurability/). It pulls in UE4SS for you.
- **Manual:** Requires [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) experimental in `Helden/Binaries/Win64/`. Copy into that folder:
  ```text
  Mods/RotDurability/Scripts/main.lua
  Mods/RotDurability/enabled.txt
  UE4SS_Signatures/*.lua
  ```

The signatures are **required** on Grain Rot's UE 5.7 build — without them UE4SS fails its scan on startup. A game update may invalidate them.

---

## Configuration

Optional — the `CFG` table at the top of `main.lua` holds every knob. The ones worth knowing:

| Setting | Default | Effect |
| --- | --- | --- |
| `SHOW_DPS` | `true` | Set `false` to leave the damage row alone and keep only the durability change |
| `SHOW_PERCENT` | `false` | Set `true` to keep the original percentage alongside the count: `47 / 60 uses  78%` |
| `COST_BY_USE` | `true` | Set `false` to stop inferring costs from use, leaving only shop data and the bundled table |
| `PROBE_SHOP` | `true` | Set `false` to stop reading costs while browsing shops |

---

## Documentation

- **[Changelog](https://github.com/IsaiahAnson/RotDurability/blob/main/CHANGELOG.md):** Release notes and behavior details.

---

## License

All rights reserved — see [`LICENSE`](https://github.com/IsaiahAnson/RotDurability/blob/main/LICENSE).

- **Permitted:** View the source code, and download, install, and use the released software for your own personal, non-commercial use.
- **Not Permitted:** Copying, modifying, merging, publishing, redistributing, re-uploading, sublicensing, or selling this software or any portion of it (in source or compiled form, including as part of another project, mod pack, or service) without prior written permission from the copyright holder.

For permission requests, contact Isaiah Anson through GitHub (`@IsaiahAnson`).

`Copyright (c) 2026 Isaiah Anson. All rights reserved.`
