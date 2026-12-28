# LemonDrop

A Windows macro app for Roblox. Each game has its own settings, stats and macro, and the app updates itself when a new version is posted.

## Start it

1. Extract the whole zip to a normal folder. Do not run it from inside the zip.
2. Double-click `LemonDrop.bat`. The first time, it installs Python and anything else it needs.
3. Pick your game on the **Games** tab, set it up on **Settings**, then press **Start**.

`Build_EXE.bat` makes `LemonDrop.exe`. Keep it next to the `app` and `games` folders. It updates itself like the .bat does; you only need to build it once.

## Everything LemonDrop does

### The app
- **Games tab:** switch between Toilet Tower Defence and Jujutsu Zero. The settings change to match.
- **Hotkeys:** F5 start, F6 stop, F8 record. You can change them, and they must all be different.
- **Docking:** dock Roblox into the LemonDrop window (automatic, button, or hover over it), dock another window, or undock.
- **Loops:** run a set number of times, or 0 for forever.
- **Screen info:** grab your resolution and game window size.
- **Stats per game:** wins, losses and time. Every 1000 wins becomes 1 KWin, and every 1000 losses 1 KLoss.
- **Log:** shows what the macro is doing. It clears itself at 500 lines and keeps going.
- **Updates:** a popup when a new version is out, with **Update now** or **Not now**, plus **Check for updates** under Settings.

### Toilet Tower Defence
- **Record Gameplay:** press F8, play a round, press F8 again. Records mouse movement, clicks, drags, scrolls and keys to the millisecond.
- **Saved recordings:** name, save, pick, delete and open the folder. **Start** replays the one picked.
- **Recorder log:** shows each key and click while recording: PRESS or HOLD (over 200 ms), how long, release time and x/y position.
- **Win / loss detection:** watches for "You won!" and "You lost!" after Start, counts it and starts the recording again. **Match needed** adjusts how strict it is.
- **Rewards per win:** enter Coins, Season Pass EXP, Clan EXP, Clan Coins, Clan Strength and Level EXP for one win, and LemonDrop totals them. **Reset TTD stats** clears them.
- **Loadout slots 1-7:** searchable unit list, as a note of what to equip. It does not equip units for you.

- **Edit** a saved recording: change how long to wait or hold, delete a misclick, undo, then save. The version from before is kept as a `.json.bak` file.

### Jujutsu Zero (Hein-Sukuna raid)
- **Runs the raid for you:** menus, teleport, portal, attacks, then round again.
- **Loadout and attack keys:** cursed technique, weapon, slot and which keys to attack with.
- **Portal fallback:** tries Portal 1, then 2, then 3 if no boss bar appears within 10 seconds.
- **Win counting:** a win when the boss bar disappears, and a reset if it stays gone for 5 seconds.
- **Stuck boss bar:** presses ESC, R, Enter if the bar stays too long (2 seconds by default).
- **Move back:** optional extra step back before the portal.
- **Boss bar snip and test scan:** capture your own boss bar image and check it is detected.

Set up: snip the boss bar, then grab TP, RAID, Teleport, Difficulty, Create and Portal 1. The teleport route is Cursed Prodigy, Hein Sukuna, then Teleport.

### Glint (built-in Roblox launcher)
- Save accounts and launch the ticked ones.
- Join by game link, private server link or place ID, or search games by name.
- Multiple Roblox instances, and **Auto-close singleton event** (asks for admin).
- FPS boost (low graphics) and a max FPS setting.
- **Open full Glint** for the rest.

## Deleting it
**Settings -> Delete LemonDrop**, then confirm. It closes and removes its own files, settings, stats, recordings and logs. The ticked box also removes saved Roblox logins and Glint data. Anything else in the folder is left alone. Python and its libraries stay installed.

## Good to know
- **Roblox closing by itself:** quit Roblox completely (tray icon too) before opening LemonDrop, and keep LemonDrop open while you play.
- **Your data** is kept in `%APPDATA%\HeinSukuna`, including recordings, so updates do not delete it. Files you edit inside the LemonDrop folder are replaced by updates.
- **Updates** are only installed if the owner signed them. Replaced files are copied to `%APPDATA%\HeinSukuna\backup`.

## For developers

`app/` holds the shared program. Each game lives in `games/<name>/` with `game.py`, `settings.html`, `ui.js`, optional `stats.html` and `panel.html`, and its images. Give each game a unique ID and prefix its methods with the game name. A game that fails to load is skipped and reported in the log.

---

# Update history

Newest first. Records start at 2.1.11; earlier versions are not listed.

## 4.5.0
- **Recording editor:** pick a saved recording and press **Edit** to change the wait or hold time of any action, or delete it. Nothing changes until **Save changes**.
- The delete box is no longer hidden behind a docked game.

## 4.4.0
- **LemonDrop.exe now updates itself.** Run `Build_EXE.bat` once more; after that, updates install from inside the exe.

## 4.3.0
- **Delete LemonDrop** button (Settings tab) with an ARE YOU SURE box: removes the app and its data for good.

## 4.2.0
- Auto updater: update popup, **Check for updates** button and signed updates from the owner.

## 4.1.2
- Recorder log only writes while recording, not during playback.

## 4.1.1
- Holds Roblox's singleton lock so a background Roblox copy cannot close your game.

## 4.1
- Recorder rebuilt on LemonTask: full mouse movement and more accurate timing.
- Added the recorder log and rewards per win.
- Banner detection only runs after Start, must stay on screen for 0.3 seconds, and has a **Match needed** setting.
- Removed duplicate and unused code.

## 4.0
- Each game moved into its own folder.

## 3.x
- Renamed to **LemonDrop**, with a Games tab.
- Added Toilet Tower Defence: recording inside the app, saved recordings, loadout slots and win/loss banners.
- Added Portal 3, stuck boss bar reset and separate start, stop and record keys.
- Stats kept separately for each game.

## 2.1.26
- Auto-close singleton event. Glint 1.6.2.

## 2.1.25
- Boss bar detection at multiple sizes, test scan button and the move back option.

## 2.1.24
- Images moved to AppData.

## 2.1.23
- FPS boost and max FPS settings.

## 2.1.22
- Glint got its own tab.

## 2.1.21
- Glint launcher built in, with Roblox docking.

## 2.1.20
- KWins and KLosses at 1000.

## 2.1.18
- Waits 0.2 seconds after pressing Create.

## 2.1.17
- Added a pause after Create so the next movement is not cut off.

## 2.1.15 - 2.1.16
- A disappearing boss bar counts as a win, with a reset only after 5 seconds.

## 2.1.13 - 2.1.14
- Tuned Portal 2 timing and skipped the reset keys on first start.

## 2.1.12
- New portal movements, E press removed, and a second portal is tried if no boss bar appears.

## 2.1.11
- Oldest recorded version: the Hein-Sukuna raid macro.
