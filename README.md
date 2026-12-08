# LEDSpicer Plugin for Attract-Mode

The LEDSpicer Plugin for Attract-Mode works with LEDSpicer to change your lighting configuration and joystick restrictors based on the selected game or collection.

## Requirements

- [LEDSpicer](https://github.com/meduzapat/LEDSpicer) 0.7.6+
- Attract-Mode or Attract-Mode Plus (tested with Attract-Mode Plus 3.2.3)

## Installation

1. Make sure LEDSpicer is installed and configured
2. Copy the `LEDSpicer` folder to your Attract-Mode plugins directory (`~/.attract/plugins/` by default)
3. Ensure correct permissions are set so Attract-Mode can access the plugin
4. Restart Attract-Mode and enable the plugin. Attract-Mode reads `plugin.nut` only at startup, so restart it after every update of the file.

## How It Works

The plugin calls the LEDSpicer `emitter` and `rotator`:

| When | Command |
|------|---------|
| Browsing (Rom mode) | `emitter LoadProfileByEmulator <rom> <emulator> -f "NO_TRANSITIONS\|NO_INPUTS\|NO_ROTATOR\|REPLACE"` (plus `NO_ANIMATIONS` unless animations are allowed) |
| Collection (Emulator mode) | `emitter LoadProfile system_<display> -f "NO_TRANSITIONS\|REPLACE"` |
| Launching a game | `emitter LoadProfileByEmulator <rom> <emulator>` |
| Screen saver | `emitter LoadProfile <screen saver profile> -f "NO_INPUTS"` |
| Leaving a game or the screen saver | `emitter FinishLastProfile -f "NO_TRANSITIONS"` |
| Exiting Attract-Mode | `emitter FinishAllProfiles` |
| Restrictors | `rotator -r <position>` |

`REPLACE` swaps the profile on top of the stack in a single call, so browsing stays instantaneous.

**Important:** The emulator name passed to LEDSpicer is the *configured emulator name* in Attract-Mode, converted to lowercase: an emulator named "Bob" is passed as "bob". ROM names keep their case. LEDSpicer tries `profiles/<emulator>/<rom>.xml` first and falls back to `profiles/<emulator>.xml`, so a per-ROM profile lives in `profiles/nintendo 64/Star Fox 64.xml` and one `profiles/nintendo 64.xml` covers every other game of that emulator.

### Arcade Detection

The plugin automatically detects arcade-type systems by matching emulator names containing: `arcade`, `mame`, `neo geo`, `neogeo`, `fba`, `final burn`, or `daphne`. These are passed to LEDSpicer as `arcade`, and their profiles are crafted from `profile_arcade` and the game data.

### Profile Stack

The plugin takes over LEDSpicer's profile stack while Attract-Mode runs:

- A profile that was running before Attract-Mode starts is replaced (Rom and Emulator modes) or terminated (None mode). It is not restored on exit: Attract-Mode ends all profiles and LEDSpicer returns to its default profile.
- Launching a game loads its profile on top of the wheel or collection profile, and exiting the game terminates it. For every emulator you launch games from, make sure LEDSpicer can find a profile: `profiles/<emulator>/<rom>.xml` or the fallback `profiles/<emulator>.xml` (arcade profiles are crafted from `profile_arcade`). If neither exists, nothing is loaded for the game, and exiting it terminates the wheel or collection profile instead, so the default profile shows until the next selection.

### Behavior

Flags: NI no inputs, NA no animations, NR no restrictors, NT no transitions. Change loads on top of the stack, Replace swaps the top, Terminate removes the top.

| Event | None | Rom | Emulator | Restrictor |
|-------|------|-----|----------|------------|
| Attract-Mode starts | Terminate top (if any) | Replace with the title (NI NR NT, NA¹) | Replace with the collection (NR NT) | Default position |
| Browse the wheel | - | Replace with the title (NI NR NT, NA¹) | - | - |
| Switch collection or filter | Terminate top (if any) | Replace with the title | Replace with the collection | - |
| Launch a game | Change to the game | same | same | Game's ways (arcade) |
| Exit a game | Terminate | same | same | Default position |
| Screen saver starts² | Change to the saver (NI) | same | same | - |
| Input ends the screen saver | Terminate, then as Switch collection | same | same | - |
| Change mode or options | as Switch collection, for the new mode | same | same | Default position, if it changed |
| Attract-Mode exits | End all profiles | same | same | System position |

¹ Unless *Allow animations on navigation* is enabled.
² Only with a Screen Saver Profile set. Replace never applies to it: the screen saver's own navigation is ignored. Without one, in Rom mode the lights follow the games the screen saver shows.

A Replace on an empty stack loads the profile as a Change: the default profile is never replaced.

## Options

![Plugin Options Menu](https://github.com/meduzapat/LEDSpicer-AttractMode/assets/15333057/0ea00bb1-a8c2-47f8-87a0-91a38c1bde10)

### Joystick Default Position

Sets the restrictor mode while navigating Attract-Mode. It is applied at startup, after every game and when the plugin options change.

Options: `4-way`, `8-way`, `Analog`, `None`, `Vertical 2-way`

`None` is meant for cabinets without restrictors: the plugin never resets them, so with restrictors installed they stay in the last game's mode.

### Joystick System Position

Sets the restrictor mode when exiting Attract-Mode (returning to the system).

Options: `4-way`, `8-way`, `Analog`, `None`, `Vertical 2-way`

`None` is meant for cabinets without restrictors.

### Interaction Type

Determines how LED profiles change during navigation:

| Setting | Behavior |
|---------|----------|
| None | No profile changes occur during navigation |
| Rom | Loads the profile of the selected game |
| Emulator | Loads `system_` followed by the lowercased display name, for example display "Favorites" loads `system_favorites`. Inputs of this profile stay active. |

### Allow Animations on Navigation

Rom mode only. When enabled, profile animations will play while browsing games. Disable for static lighting during navigation.

### Screen Saver Profile

The profile to load on top of the current one when the screen saver activates. Its animations and transitions play, its inputs are ignored, and it is terminated when the screen saver ends. Leave empty to disable screen saver integration.

![ledspicerTag1](https://github.com/meduzapat/LEDSpicer-AttractMode/assets/15333057/080214ca-8c37-4716-a178-bd18c95b3eab)

## Debugging

To enable debug output, edit `plugin.nut` and set:
```squirrel
debug = true
```

This prints every command the plugin sends to Attract-Mode's console output (start Attract-Mode from a terminal to see it).

To see what LEDSpicer does with them, set `logLevel="Debug"` in `/etc/ledspicer.conf`, restart the daemon and follow `journalctl -fu ledspicerd`. The output of `emitter` and `rotator` themselves is discarded by the plugin.
