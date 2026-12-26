# Changelog

## 2026-12-26 — Incomplete cooldown message

### Fixed
- Lua error (`arithmetic on local 'duration1'`) when another paladin's addon sent cooldown data without the expected values. Incomplete cooldown data is now ignored.

## 2026-12-25 — Diagnostic code removed

- Removed `ForeverProbe.lua` and its commands `/ppforever`, `/ppaura` and `/ppcasts`.
- Removed the recording of your last spell casts and two helper functions used only by those commands.
- Removed the leftover backup `PallyPower.lua.bk` from the repository.

## 2026-12-25 — OctoWoW adjustments and import

### Fixed
- Range of Greater Blessings is taken from the matching normal blessing, as the client gives none.
- Spells your character does not know are no longer listed.
- Clicking a class button always casts the Greater Blessing (when known) on a valid member.
- Greater Blessing: the player is really targeted, then your previous target is restored.
