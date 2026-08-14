# Darkest Dungeon 1 Accessibility Mod for Blind Players — Progress and Roadmap

繁體中文版說明請見 [README.zh-TW.md](README.zh-TW.md)

## What this is

An accessibility mod for Darkest Dungeon (the first game, Steam AppID 262060) that makes the game playable for blind players using only a keyboard and a screen reader. No mouse, no sighted assistance.

With this mod, a blind player can play the entire main game loop end to end: create a campaign from the main menu, manage heroes in every town building, recruit from the stage coach, build a party, buy provisions, embark, navigate dungeons, interact with curios, traps and obstacles, fight full battles, collect loot, retreat or complete quests, and hear the full expedition results — everything is spoken, and everything is operable by keyboard.

## Why this repository exists

This repository currently contains documentation only. The purpose is to let the game accessibility community know that this project exists and is actively developed, so nobody else spends months building the same thing from scratch.

The source code and a public release are not available yet. The mod is under heavy daily development and iteration with real-play testing. If you are working on Darkest Dungeon accessibility, are a blind player interested in testing, or want to coordinate instead of duplicating work, please open an issue here.

## Status

As of August 2026: 123 tracked work items completed, 223 still open (item numbering has reached 347). Development is active, with new real-play verification and fixes landing almost daily.

## Technical approach in one paragraph

The mod is a native plugin loaded into the game process. It reads real game state from memory (never OCR), speaks through the screen reader, and lets the game's own controller-focus system do the navigation via a virtual gamepad, so what you hear is what the game actually knows. Screen reader commands always take priority: any combination held with Ctrl, Alt, Shift, Windows, Insert, Caps Lock or numpad 0 passes straight through to the system and is never swallowed.

## Supported screen readers

NVDA is the documented and tested screen reader. During text input (naming your estate, etc.) all mod hotkeys automatically disable themselves, with speech feedback, and re-enable afterwards.

## What already works

Everything listed below is implemented and has passed real-play verification. Features that exist in code but have not yet been verified in game are deliberately not listed.

### Main menu and save files

- Browse save slots with arrow keys; each slot speaks its name, location, week and slot number, including empty slots.
- Load with Enter; create a new campaign and pick difficulty with arrow keys.
- Delete a save with a single short press of Delete; the mod waits for the real confirmation dialog before telling you to confirm, so you cannot accidentally load instead.
- The estate naming screen warns you in advance that Escape there is not cancel, and tells you the recovery path.

### Town, buildings and roster

- Moving building focus speaks the building name; Enter to enter, Escape to leave.
- Guild, Blacksmith and Sanitarium: press H for a line-by-line list of skills, equipment or quirks, with Home and End to jump.
- Blacksmith: switch heroes with Q and E, walk upgrade trees cell by cell, hear level, owned state, cost and what is missing.
- Abbey and Tavern: every activity slot speaks the activity, occupant, slot number, side-effect odds; a guided three-step assignment flow with success confirmation; F6 rereads the whole building.
- X opens a hero info panel anywhere (town and dungeon): up and down to switch heroes, left and right through twelve info pages (HP, stress, resolve, affliction or virtue, stats, resistances, combat and camping skills, quirks and diseases, weapon, armor, trinkets).
- V speaks a whole-party Crimson Curse overview; the graveyard and the weekly town report are fully spoken.

### Recruiting

- Browse stage coach candidates with arrow keys, with full candidate info and edge announcements.
- Press Enter on a candidate and the mod completes the entire recruiting flow by itself; success is announced as name plus roster count. Verified from an empty roster all the way to nine of nine.

### Provisioning and embark

- Tab starts the embark flow; the quest select page speaks region, type, length and difficulty for the focused quest.
- F opens roster browsing to build the party: hear name, class, HP, stress; Enter adds to the first empty slot; H places into a chosen slot; O reads the four-slot party overview.
- The provisioning shop is one flat list walked with up and down: one key press per item, instant speech, position N of M at the end of each line; shop entries speak name, unit price, stock, already-bought count and description.
- Enter buys one, Enter on a bought entry refunds the whole stack; success and failure always speak, failures state the concrete reason (not enough gold, bag full), and money is never deducted when the mod blocks a doomed purchase.
- Low bag space warnings, refund guidance when full, Shift plus Escape to cancel the whole order with refund.
- Embark confirmation, loading screen (press Space to continue) and arrival are all announced.

### Dungeon movement and navigation

- Corridors: press left or right once and the party auto-walks to the next point of interest; progress is announced every two seconds and every stop states its reason; press the same direction again to stop mid-way with position N of M.
- Rooms connect with Ctrl plus arrows; entering announces room number and whether you have been there.
- Query keys: C for coordinates, P for which directions work here, U for movement status, B for a full dungeon briefing (where you are, each exit with destination and obstacles, nearest unexplored room and which key leads there, total rooms and objective rooms).
- F11 map browsing mode: walk the whole dungeon room by room by ear, no spoilers for unvisited rooms, Home and End to jump, Escape to exit.
- Dead ends and passable corridor ends are distinguished and the right action is spoken; overshooting a door auto-corrects back to it.
- F3 torch level, F4 all supply counts, Y lights a torch (announces the new brightness, repeated presses will not burn extra torches).

### Curios, traps, obstacles and event dialogs

- Auto-walk stops in front of interactable curios, names them, and teaches three keys that all work with a single short press: W, Up arrow, or Enter. Press the direction again to skip and walk on.
- While an event dialog is open, up and down replay its content instead of dropping you into the inventory; Enter investigates or confirms, Escape ignores.
- Results are distinguished and spoken: investigated, ignored, triggered a fight, plus the outcome category (loot, quirk, disease and so on).
- No-choice curios (crates, sacks) honestly say there is nothing to choose and the result comes immediately, instead of teaching keys that do not exist.
- Obstacle dialogs first speak the decision data: the hand-clearing cost (torch minus 20, five percent max HP from every hero, stress) and how many shovels you carry; Enter clears by hand, Escape skips (that tile stays blocked forever), and the outcome is confirmed afterwards.
- Using supplies on a curio: press I for the inventory, pick the item, Enter to use.
- Traps have no options by design; the game resolves them and the mod does not pretend otherwise.

### Combat

- Turn start speaks the actor with HP and a status digest (guarded, bleeding, blighted, stunned, marked, stealthed, riposte, at death's door); afflicted heroes are called out when the battle begins.
- Left and right (or A and D) browse the skill bar; rank mismatches are explained; E reads full skill details.
- Enter picks a skill and enters target selection: target N of M with name, rank and HP, edge announcements, and a reminder when a skill cannot reach the current target.
- A skip-turn entry sits at the right end of the skill bar as the way out when ranks are scrambled.
- Query keys: J for the acting hero's full state, L for your four ranks, semicolon and quote to walk your side, brackets to walk the enemy side, F7 for currently attackable positions.
- Automatic narration with no key presses: damage, healing, stress changes, guards, kills, battle end, resolve tests with affliction or virtue results.

### Loot and inventory

- Loot panels announce the full contents on open (N items, what and how many), including anything auto-collected; F5 replays.
- Left and right walk items one by one; Enter takes one and speaks what you got, what remains, and bag space; G takes everything with a pre-announcement of bag space versus loot count.
- When the bag cannot fit, the mod blocks the take, explains exactly how to free space, and nothing is lost.
- Down switches to the travel inventory, up returns to the loot row, single presses, with a reminder of where you left off.
- Escape closes in two stages: the first press only warns how many items would be lost forever, the second press closes, with no time pressure.
- The dungeon inventory (I) speaks all sixteen slots with names, counts and slot numbers; Enter uses, Delete discards with full confirmation; Q and E pick which hero an item applies to; F2 gives an inventory overview.

### Quest completion, retreat and results

- Quest completion is announced immediately with both options and their keys (return to town or keep exploring).
- Both result pages are fully walkable: rewards with trinket rarity and effects, then per-hero resolve level, experience and stress, including deaths and afflictions.
- Tab opens the retreat confirmation anywhere in the dungeon; the dialog text is spoken in full, a short Enter sends it, Escape backs out; retreat costs are stated honestly, and dialogs that cost heroes (plot dungeons, captors) are read straight from the game's own confirmation text.
- If Tab does nothing, the mod tells you the real reason instead of leaving you guessing.
- F10 (hold about one second) opens the pause menu with per-item speech and explicit warnings on the dangerous entries; in a dungeon, the campaign-exit entry also teaches the real mid-dungeon exit path.

### Assistive features

- F1 speaks the complete hotkey guide; F5 is a global replay key for whatever is on top right now.
- PageUp and PageDown review the last 128 spoken lines with position N of M; Shift jumps to oldest or newest.
- Two keyboard layouts switchable with F8 and remembered; all keys are rebindable in a config file, and the mod then speaks your bindings, not the defaults.
- Arrow keys move one step per short press and only auto-repeat after half a second of holding, so long lists stay controllable.
- Camping is fully narrated: setup, meals, skills with costs and remaining uses, night ambushes; F9 camps in one key when you carry firewood.

## Known limitations (honest list)

1. The game itself has a crash bug (not the mod): within a single game session, do not go from the provisioning screen back to the main menu, load a save, and enter provisioning again — the game hard-locks. The mod detects the dangerous path and warns loudly, but cannot prevent it. Restart the game fully to switch saves.
2. Death and death's door announcements do not yet have enough real-play samples to be guaranteed; verify party health with the query keys rather than relying on hearing a death line.
3. A few event dialog options (use-item inside the curio dialog, shovel inside the obstacle dialog) still lack a large body of verified samples; if one does not respond, the documented fallback paths work.
4. The hunger dialog still has a known wording defect and its confirm key sometimes needs to be held longer; under investigation.
5. Mid-corridor "interactable ahead" hints can still be false positives (three of nine in the last measurement); walking on resolves it.
6. Party slot reordering is not implemented; the mod blocks the action with an explanation instead of failing silently.
7. Abbey and Sanitarium focus behavior is only partially mapped; some sub-flows are guarded rather than fully navigable.
8. A handful of screens are intentionally not covered (hero renaming, search boxes); equipment changes go through the Guild and Blacksmith instead of the native hero panel.
9. Occasional spurious "that key did nothing" reports after a successful press; fix in progress.
10. Speech rate and volume are controlled by your screen reader, not by the mod.

## Roadmap

The open items are tracked in a numbered internal list (223 open as of August 2026). The big remaining buckets:

- Wording and feedback polish across event dialogs and safety-net messages.
- Remaining sampling and verification passes (rare dialogs, death-related announcements).
- New announcements for ambushes, scouting results and secret doors.
- Town building edge cases and the remaining panel-state defects.
- A pass of end-to-end blind-player acceptance runs before any public release.

## Audio demo with subtitles

Hear what playing this game blind actually sounds like: an 11-minute recording of the prologue played start to finish with NVDA — creating a campaign, walking the Old Road, fighting two battles including carcass clearing, investigating a curio, looting, completing the quest, returning to town, and browsing the town and the pause menu.

Note for non-Chinese speakers: the speech in the recording is Chinese (the player's screen reader language). A full English translation of everything spoken is provided as a timestamped subtitle file below — open prologue-demo.en.srt next to the audio and you can follow exactly what is happening at every moment, or load the audio plus that SRT in any media player that supports subtitles.

- Play in the browser: open [demo/prologue-demo.mp4](demo/prologue-demo.mp4) — GitHub shows a player right on that page (the video is a black frame; it is an audio recording).
- Download the audio file: [prologue-demo.mp3 (direct download)](https://github.com/c469591/darkest-dungeon-accessibility/raw/master/demo/prologue-demo.mp3)
- Timestamped subtitles (SRT): [English translation](demo/prologue-demo.en.srt) | [Traditional Chinese](demo/prologue-demo.zh-TW.srt)

About the subtitles: they transcribe what NVDA speaks in the recording, then were hand-corrected against the mod's actual phrases and hand-translated. Lines that were audibly cut off mid-sentence are kept and end with an ellipsis — screen reader users routinely interrupt speech, that is normal fast play. Fragments too short to carry any meaning were removed. Narrator quotes from the game itself are marked with (Narrator).

## Contact

Open an issue in this repository. Coordination beats duplication.

This project is not affiliated with Red Hook Studios. It contains no game assets and requires a legal copy of Darkest Dungeon.
