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
- **Dock size:** **Default** fills the middle panel. **1920x1080** docks at the size a 1920x1080 screen would, using your Windows scale: 1116 x 816 at 100%, 732 x 608 at 125%, 477 x 468 at 150%. Grab your points again after changing it.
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

### Jujutsu Zero
Pick the raid under **Settings -> Raid**. Each raid has its own wins, losses, time and rewards.

- **Rewards per win:** enter EXP, Yen, Currency and Crate for one win and LemonDrop totals them.

#### EVENT raid
- Grab RAID, TELEPORT, DIFFICULTY and CREATE, then press Start.
- Tries Portal 1, 2, 3, 4, 5, then 6 if no boss bar appears within 10 seconds.
- When the boss bar appears it presses 3, R, then 2, 0.15 seconds apart, then your attack keys. This happens every raid.
- While the boss is up it holds W and presses E, until the boss bar has been gone for 10 seconds.
- A win is logged once the boss bar has been gone for 1.3 seconds.
- **Attack rotation:** tick keys under **Settings -> Attack rotation**. They repeat from the boss bar appearing until the raid ends. R also toggles Infinity.
- Uses its own `event_boss_bar.png` template for the **Xmas Boss Rush** bar. Heian-Sukuna keeps its existing `boss_bar.png` template.

#### Naoya
- Pick **Naoya** under **Settings -> Raid**, then press Start.
- Clicks Ready, runs your attack keys, counts a win on Raid Summary Successful and a loss on Failure, then clicks Retry.
- **Auto rejoin:** if the Disconnected box shows, it clicks back through the menus into the raid.
- Searches the whole Roblox window. **Image size %** 0 finds the size by itself; 71 suits a half-screen 3440x1440 window (press Undock first).
- **Test** shows how well each raid picture matches what is on screen.

#### Heian-Sukuna raid
- **Runs the raid for you:** menus, teleport, portal, attacks, then round again.
- **Loadout and attack keys:** cursed technique, weapon, slot and which keys to attack with.
- **Portal fallback:** tries Portal 1, 2, 3, then 4 if no boss bar appears within 10 seconds.
- **Win counting:** a win when the boss bar disappears, and a reset if it stays gone for 5 seconds.
- **Stuck boss bar:** presses ESC, R, Enter if the bar stays too long (2 seconds by default).
- **Move back:** optional extra step back before the portal.
- **Boss bar snip and Test button:** capture your own boss bar image and check it is detected.

Set up: snip the boss bar, then grab TP, RAID, Teleport, Difficulty and Create. The teleport route is Cursed Prodigy, Hein Sukuna, then Teleport.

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

## 4.14.0
- **Your own boss bar pictures:** up to 10 each in `Images\\Heian-Sukuna-BossBar` and `Images\\EVENT-BossBar`, named `boss-bar1.png` to `boss-bar10.png`.
- **Boss-Outliner:** drag a picture onto `Boss-Outliner\\Boss-Outliner.bat` to remove everything but the lettering.
- **New raid names:** Heian-Sukuna and Naoya.

## 4.13.1
- **Boss bar detection setting:** Settings -> Raid: Text (default) or Full image.

## 4.13.0
- **Boss bar:** now reads the boss name's lettering first, so the scenery behind it matters much less. The picture check is still there as a backup.
- **Hein-Sukuna Snip boss bar:** Settings -> Raid.
- **EVENT Portal 6:** hold D for 2.654 seconds, then wait for the boss.

## 4.12.1
- **Middle click:** Hein-Sukuna and EVENT now click it once before the first M press after Start, and never again until you stop and start.

## 4.12.0
- **Calamity Cleaver is now inside LemonDrop:** Jujutsu Zero -> Settings -> Raid.

## 4.11.8
- **EVENT boss keys:** when the boss bar appears it presses 3, R, 2, then the attack keys.
- Removed the Six Eyes / Infinity check and the wave search.

## 4.11.7
- **Snip fixed:** no more overlay window. Press Snip, then drag over the picture in Roblox.

## 4.11.6
- **Snip boss bar for EVENT:** Settings -> Raid. Takes the Xmas Boss Rush title from your own screen, so the size matches.

## 4.11.5
- **Test button:** Settings -> Raid -> Test says whether the picked raid's boss bar can be seen.

## 4.11.4
- **EVENT boss bar:** now also matched the same way as Hein-Sukuna's (no mask, same threshold).


## 4.11.1
- **EVENT boss bar:** also looks for a sharper picture of the Xmas Boss Rush title.

## 4.11.0
- **Hein-Sukuna has 4 portals:** new Portal 2 is Portal 1 with W held 0.17 seconds less. The old Portal 2 and 3 are now 3 and 4.
- **EVENT Portal 5:** S held 0.35 seconds longer (1.632 seconds).

## Unreleased
- **EVENT Portal 5:** tried after Portal 4. Same as Portal 1, with S held 0.75 seconds longer.
- **EVENT attack rotation:** its own key choices, started on Waves 7-10 and stopped on Wave 1.

## 4.10.0
- **EVENT boss bar fixed:** the see-through parts of the Xmas Boss Rush picture are now ignored, so it is found over snow and other backgrounds.
- **FPS counter uses less CPU:** PresentMon now runs only while Roblox is open, skips tracking it does not need, and closes with Glint. LemonDrop also closes a leftover one.
- **Lighter scanning:** images are first looked for where they were last seen.
- Checking for Roblox no longer starts tasklist several times a second.

## 4.9.0
- **EVENT Six Eyes check:** equips True Six Eyes and turns Infinity on only when they are off.
- The fixed 3 and R presses are gone from the EVENT route.

## 4.8.0
- **EVENT Portal 4:** tried after Portal 3 (hold D, then W).
- EVENT now waits 10 seconds for the boss bar before trying the next portal.

## 4.7.0
- **EVENT boss-bar correction:** EVENT exclusively detects `event_boss_bar.png` (the Xmas Boss Rush text); Hein-Sukuna exclusively detects the original `boss_bar.png`.
- **Jujutsu Zero EVENT raid:** new raid with three portals and its own boss routine. Pick it under Settings -> Raid.

## 4.6.0
- **EXP, Yen, Currency and Crate:** set the amount per win; totals are kept for each raid.
- **Dock size:** new 1920x1080 option that follows your Windows display scale.
- Hein-Sukuna no longer needs the Portal 1 point.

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
