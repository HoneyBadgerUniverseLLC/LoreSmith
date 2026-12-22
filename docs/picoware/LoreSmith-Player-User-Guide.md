# LoreSmith Player

A small independent interactive-fiction player for the 320 x 320 PicoCalc under PicoWare, version 0.1.0. Explore two original short adventures entirely offline, or make your own with the documented story format. MIT licensed.

## Install and launch

Copy LoreSmith_Player.py to picoware/apps on the PicoWare SD card. Safely eject and reinsert the card, then open Library > Applications > Custom. Choose an adventure with Up/Down and Enter. No firmware modification or network required; minimum display 240 x 240. If upgrading from LoreSmith Micro, back up and remove the old LoreSmith_Micro.py application to avoid a duplicate launcher entry. Existing story and save files remain compatible.

## Playing

The Beacon: restore the lighthouse beacon after a storm. The Quiet Archive: recover a scientific observation from an isolated research station. Read the room description, explore listed directions, collect objects, and use the needed item at the goal. Some exits require carrying an item. The story tells you when you have won.

| Command | Action |
|---|---|
| LOOK or L | Describe the current room, items and exits |
| GO EAST | Move east (other listed directions work) |
| N, S, E, W, U, D | Direction shortcuts |
| TAKE KEY | Collect an available item |
| USE LENS | Use a carried item |
| INVENTORY or I | List carried items |
| SAVE / LOAD | Save or restore progress |
| RESTART | Restart this adventure, without deleting the saved game |
| HELP | Command reference |

Type letters and spaces on PicoCalc, then Enter to execute; Backspace erases the last letter. Up/Down scrolls longer output, Back/Esc returns to the menu, and Q exits from the menu. Commands are case-insensitive, limited to 40 characters. The current input is displayed at the bottom.

## Save and recover

Each adventure has two alternating checksummed save slots named picoware/lore0-a.txt and -b.txt for the first, lore1 for the second, and lore2 for custom. New launches auto-load the latest valid matching save; use RESTART to start over. If both slots are invalid, saving is disabled and original files are preserved. Back them up and remove them manually only if you want to start fresh. A failed write is reported; the other slot remains intact.

## Custom adventure

This is a player, not an on-device adventure editor. Author stories externally using the companion guide.

Put one ASCII JSON story in picoware/loresmith-story.json, at most 8192 characters. Choose Custom adventure from the menu. See the companion Story Author's Guide for schema and a complete example. A saved custom adventure is tied to the exact parsed story; changing it can invalidate the old save. Back up its slots before changing the story.

## Keyboard note

In the desktop simulator, Delete erases characters and Backspace acts as Back. On PicoCalc use its character-delete key; verify the physical key mapping during testing.

## Troubleshooting and hardware testing

- If a command is unknown, type HELP.
- If an exit requires a key or other item, explore the other rooms.
- If the custom story is missing or invalid, check file name, syntax and identifiers.
- On hardware play both adventures, type and edit commands, scroll, test inventory, save and relaunch, test custom story import and return to launcher.
- Check offline use and display legibility; report hardware results before submission.

## License and support

Honey Badger Universe LLC. MIT; complete notice in source. james@honeybadgeruniverse.com. This is a small standalone engine, not full compatibility with the desktop LoreSmith language.
