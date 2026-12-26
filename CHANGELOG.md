# Changelog

## 2026-12-26 — Greater Blessing missing for a level 50-59 player

### Fixed
- Lua error (`bad argument #1 to 'pairs'`) with a level 50-59 player in the group and a blessing that has no Greater version. The missing Greater Blessing is now ignored.

## 2026-12-26 — Freeze, leader detection and buff timers

### Fixed
- Freeze of several seconds when many PallyPower messages arrived at once in a raid: the bar is now redrawn once per burst instead of once per message.
- Paladins stayed red in the assignment window although you were raid leader.
- Buff timers showing 0:00 when the client gives no end time for another player's buff: the remembered countdown is used, or the timer is left blank.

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
