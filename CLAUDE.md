# RotDurability

RotDurability is a UE4SS Lua mod for Grain Rot (UE 5.7) by Mentalize. It shows durability in the inspect
panel as uses remaining instead of a percentage, and adds DPS to the damage row. It is client-side and
cosmetic. `README.md` and `CHANGELOG.md` are the promise to users; the header of the script records the game
fields and the traps already found.

## Parts

- `Mods/RotDurability/Scripts/main.lua`: the whole mod. Settings are in the `CFG` table at the top;
  `DEFAULT_COSTS` and `DEFAULT_SPEEDS` hold measured base-game values.
- `Mods/RotDurability/enabled.txt` loads the mod. `UE4SS_Signatures/`: the UE 5.7 AOB signatures UE4SS needs.

## Commands

- Draw the card offline: `python tools/make_downloads_card.py --out card.svg --downloads 1234 --version 1.0.0`
- There are no tests. A change is checked in game, with the result in `UE4SS.log`.

## Rules for every change

1. **Cosmetic only.** Only text in this player's inspect panel changes. No gameplay value, nothing sent.
2. **Never invent a use count.** An item whose per-use cost is unknown shows points, not uses, and
   `ASSUME_ONE_USE_PER_POINT` stays `false`. Sustained-fire weapons such as the Rot Burner keep showing points.
3. **Demolition Power stays out of DPS.** It only hits breakable scenery.
4. **Write the value, not the label.** The number lives in `Health_Text`; `Durability_label` is the caption.
   The panel is found by matching the percentage on screen, never by property name.
5. **Only the item panel changes.** Furniture, character and treasure panels are left alone, and no code may
   assume a fixed set of panel classes.
6. **Learned files stay data.** `RotDurability.uses.lua` and `RotDurability.speed.lua` in the game's Saved
   folder hold learned entries only and stay safe to delete. They load with `load(raw, name, "t", {})`: text
   mode, empty environment. Never `dofile`, `require` or give them a real environment. Learned beats bundled.
7. **Config defaults are promises.** `SHOW_DPS`, `SHOW_PERCENT`, `COST_BY_USE` and `PROBE_SHOP` keep the
   defaults in the README table, or the table changes with them.
8. **Known crash shapes stay out.** No `LoopAsync` or `ExecuteWithDelay` timers, no key APIs or hotkeys,
   `FindAllOf` only at warmup and in the slow sweep. Hooks register lazily inside `pcall` under the error cap.
   Time-based work is gated on `os.clock()`, not frame counts.
9. **Version in three places.** The listing version is the one the mod logs. Bump the header comment, the
   `loaded v...` log line and `CHANGELOG.md` together.

## Working rules

- Never commit to `main`. One topic per branch and pull request.
- Don't edit `UE4SS_Signatures/` in a feature change. No personal values in code, logs or commit text.

## Reviewing a pull request

- Check the change against the rules above first, then look for bugs.
- Say which rule a finding breaks and name the file and line.
- Flag a learned-file format change that would stop a file written by an older version from loading.
- Skip style and naming, and problems that were there before the pull request.
