# LoreSmith Player - Story Author's Guide

Version 0.1.0. The custom adventure format is a deliberately small, data-only JSON schema. It is not the desktop LoreSmith format. No executable code or external assets are accepted.

## Story structure

| Field | Required value |
|---|---|
| title | 1-28 printable ASCII characters |
| start | Existing room identifier |
| goal | Two strings: goal room and required item |
| rooms | Object containing 1-16 rooms, keyed by identifiers |

Each room has exactly three fields: text (1-400 printable ASCII characters), exits (object with up to six direction keys), and items (list of up to eight unique item identifiers). Room and item identifiers are lowercase ASCII letters, digits and underscores, 1-16 characters. At most 16 items total, each found in only one room.

An exit value is a pair [destination, required item]. Use an empty string for no requirement. Direction keys are north, south, east, west, up and down. Both destination and required item (if any) must exist. A goal is achieved by using the goal item in its designated room. Other USE commands have no effect. Items are never dropped or consumed. Keep puzzles solvable; the validator checks reachability given all discoverable items but cannot guarantee the story is well written.

## Complete example

Save this exact text as picoware/loresmith-story.json:

```json
{
  "title": "The Signal",
  "start": "hut",
  "goal": ["hill", "battery"],
  "rooms": {
    "hut": {
      "text": "A battery lies here. A path leads north.",
      "exits": {"north": ["hill", "battery"]},
      "items": ["battery"]
    },
    "hill": {
      "text": "An old radio waits for power.",
      "exits": {"south": ["hut", ""]},
      "items": []
    }
  }
}
```

Playtest: TAKE BATTERY, N, USE BATTERY. The final command must display Adventure complete!

## Validation and installation

Use standard JSON with double quotes and no comments, trailing commas or duplicate keys. Keep the complete file at or below 8192 characters. Check that all identifiers and directions are correct. Copy to the exact path, then choose Custom adventure in LoreSmith Player. If the menu reports invalid, check the above constraints and verify the goal is reachable.

## Save compatibility

Custom saves are bound to a checksum of the parsed story. Back up picoware/lore2-a.txt and picoware/lore2-b.txt before changing the story. Old saves may no longer match edited content. If the game reports read-only, preserve and remove obsolete save files manually only after backup.

## Author checklist

- Test every exit in both directions when intended.
- Make every necessary item discoverable before an item-gated exit.
- Ensure descriptions name the goal and available actions.
- Test winning, invalid commands, scroll, save and relaunch.
- Use only original or appropriately licensed story text.
