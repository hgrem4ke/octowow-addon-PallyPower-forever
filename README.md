<!-- export-addons-octowow -->
# PallyPower — OctoWoW Forever

PallyPower organises paladin blessings: who casts which blessing on which class, what is missing, and one-click buttons to cast them. This is the Forever port, with adjustments for OctoWoW.

Target client: OctoWoW Forever (interface 16001).

## How it works

### Assignments
- Open the assignment window to choose, for each paladin, the blessing given to each class, and per-player exceptions. Auras can be assigned too, and presets saved.
- Paladins running the addon share their spells and assignments through addon messages. This works in both directions with paladins using PallyPower on the 1.12 client.

### Buff bar
- **Class buttons** show which classes are buffed, partially buffed or missing, with timers. Hovering opens **player buttons** for individuals.
- A click on a class button casts the **Greater Blessing** once you know it. While you have not learned the Greater version of that blessing, it casts the normal one instead, one player per click. The player is really targeted for the cast, then your previous target is restored.
- When players of that class have their own single blessing, the class button casts the Greater Blessing only if the others need it (missing or under 10 minutes), then puts the single ones back, one per click, then casts nothing. Left-click on the name of a player with a single blessing casts theirs.
- **Auto Buff** button (and two bindable hotkeys) casts the next needed blessing.
- **Seal** button tracks your seal and Righteous Fury; **Aura** button tracks your aura.

### Combat
The client hides aura information in combat. The addon remembers the last values it could read so bars and timers keep counting instead of turning red. Blessings you cast during a fight start their own timer. A buff removed during combat may therefore only be noticed afterwards.

### Settings
Scale, layout, textures, borders, status colours, which buttons are shown, main tank / main assist blessings, and more.

## Commands

`/pp` or `/pallypower`: options. Key bindings for the auto buff are in the game's Key Bindings window.

Details of the port are in `PallyPower/FOREVER_PORT.md`.

## Installation

1. On GitHub, use **Code → Download ZIP** and unzip it.
2. Copy `PallyPower` into `_forever_\Interface\AddOns` inside your game folder.
3. Restart the game completely (a `/reload` is not enough for new files).

## Credits

Aznamir, Dyaxler, Es, gallantron — Forever port by Pallyblaze and Laxativum — version v1.6.15-classic.

## Licence

All Rights Reserved (see `PallyPower/LICENSE.txt`): hosting and modification require the author's permission.

See [CHANGELOG.md](CHANGELOG.md) for the history of this repository.
