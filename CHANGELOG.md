# Changelog

## 2026-12-31 — Left-click for paladins still missing a Greater Blessing

### Fixed
- When the normal version of a blessing was known but not its Greater version, left-click on a class button cast nothing. It now casts the normal blessing on the players who miss it, one per click, then nothing. The same goes for the Auto Buff button and for left-click on a player name.
- This is decided for each blessing separately, and left-click goes back to the Greater Blessing as soon as it is learned.

### Known limits
- In combat, the class button is not prepared for a Greater Blessing that is not learned: use the player names.
- Greater Blessings checked in game on 2026-12-31 with a paladin who knows them. A paladin missing one is only checked in simulation so far.

## 2026-12-31 — Single blessings kept next to Greater Blessings

### Changed
- Left-click on a class button, when players of that class have their own single blessing: the Greater Blessing is cast only if the others need it (missing or under 10 minutes), then the single ones are put back, one per click (missing or under 4 minutes), then nothing is cast. It used to cast the Greater Blessing every time, which replaced the single ones. Classes without single blessings are unchanged.
- Left-click on the name of a player with a single blessing casts that blessing instead of the Greater one, in combat too.
- Left-click on the Auto Buff button no longer repeats a running Greater Blessing on classes with single blessings.

### Fixed
- Right-click on a class button or on Auto Buff gave a normal blessing to players who already had the Greater one, replacing it. It now goes to the player who misses theirs.
- A player out of sight or offline was shown as missing the blessing and lost the timer. The remembered timer now keeps counting.

### Known limits
- The game allows one blessing per paladin on a player: when the Greater Blessing has to be renewed, it still replaces the single ones, which are then put back click by click.
- Left-click on the name of a player without a single blessing still casts the Greater Blessing on the whole class. So does the class button in combat in a raid.
- The "Buff Duration" option of the class and player buttons has to stay checked, otherwise every click casts the Greater Blessing.
- A blessing lost by a player out of sight is only noticed when they are back.
- Class buttons checked in game on 2026-12-31. The left-click on player names is only checked in simulation so far, in combat included.

## 2026-12-26 — Blessing timers in combat

### Fixed
- No timer for blessings cast during a fight: the client hides the target of the cast in combat, so nobody was remembered. The target is now taken from what was clicked (PallyPower buttons, action bars, click-casting on unit frames), else from the current target, the player under the cursor, or yourself.
- A Greater Blessing was remembered only for the targeted player. It now counts for every visible, living member of the class.
- Remembered blessings started at 60 minutes. They now use the OctoWoW lengths: 30 minutes for a Greater Blessing, 10 for a normal one, or the length last measured.
- A hunter using Feign Death lost the remembered timers.

### Added
- Remembered timers survive a `/reload`.

### Known limits
- A player out of sight when the blessing is cast gets a timer only once the fight is over.
- Checked in game in combat on a single player on 2026-12-26. A class with several members and a cast during a boss encounter are only checked in simulation so far.

## 2026-12-26 — Synchronisation with 1.12 paladins

### Fixed
- Assignments were wrong in both directions between this version and the PallyPower of the 1.12 client. Both share the same message channel but number blessings and classes differently: Light was shown as Kings, Kings as Salvation, Might as Wisdom. Both formats are now understood.
- 1.12 paladins never received our answers sent by whisper, which their version ignores. Answers now go to the group channel.
- They now also receive our Symbol of Kings count.

### Changed
- As soon as a 1.12 paladin is in the group, messages are sent in the 1.12 format. A group with only Forever paladins keeps the Forever format.

### Known limits
- In a mixed group, every Forever paladin needs this version: older ones misread the 1.12 format.
- Aura numbering is deduced from what 1.12 clients send, not checked against their code.
- Synchronisation confirmed in game with 1.12 paladins on 2026-12-26; auras were not checked separately.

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
