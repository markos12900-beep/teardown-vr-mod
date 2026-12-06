# Teardown VR Mod (experimental)

![Teardown VR Mod preview](preview.jpg)

Play **Teardown** in VR. This mod sends the game to your PC VR headset through **OpenXR**: SteamVR, the
Meta Quest / Oculus app (Meta Horizon Link) or another OpenXR runtime.
You look around with your head, aim with your hand and pick things up with your own hands.

> **Experimental.** This is an early version made by one hobby modder. Expect bugs.
> **Single-player only.** Do not use it in multiplayer.

**Download:** [TeardownVR-Mod.zip](https://github.com/markos12900-beep/teardown-vr-mod/releases/latest/download/TeardownVR-Mod.zip) (always the newest version)

Or open https://github.com/markos12900-beep/teardown-vr-mod/releases/latest and download `TeardownVR-Mod-v0.23.zip` under **Assets** (not 'Source code').

## What it does

* **Real 3D with head tracking.** The world is around you and follows your head (look, lean, duck).
* **Blocky hands.** Both controllers show square, block-style hands and forearms (our own pixel art).
  Squeeze the grip for a fist, pull the trigger to point. Work gloves, bare hands and (new, experimental) your
  character's own hands are options.
* **The tool in your hand.** The sledgehammer, guns, spray can and the other tools sit in your right hand and turn with it.
* **Grab and throw with your hands.** Squeeze a grip next to a loose object to pick it up. Let go while you swing to throw it.
* **Solid hands.** Your hands push things, rest on tables and stop at walls. Punch a box and it flies.
* **See your body.** Look down and you see your character's body and legs. Your lower legs are solid, so walking kicks cans away.
* **Controller mapping.** Walk, turn, jump, crouch, use tools, open the map and more, all from the controllers.
  New: the further you push the left stick, the faster you walk.
* **Menus on a screen.** Menus, the map and cutscenes appear on a big flat screen in front of you. Point with the laser and pull the trigger to click.
* **Three VR modes.** Stereo (3D), mono (smoother, no depth) and theater (the whole game on a flat screen).
* **New in v0.23:** works with any OpenXR runtime (Quest Link / Air Link, Rift S and Virtual Desktop no longer need
  SteamVR when their own app is the OpenXR runtime), a fix for the squeezed picture with the Meta Horizon Link
  (Oculus) runtime, a warning in the headset while a game option spoils the picture, and `Install.bat` offers to
  switch those options off for you.

> **The v0.23 changes have not been tested in a headset yet**, and the solid hands, punching and the visible body
> (new in v0.22) have only had a little testing. If one of them bothers you, switch just that part off in
> `teardown_vr.ini` (see "Settings" and "Troubleshooting").

## Requirements

* Windows 10 or Windows 11
* **Teardown** on Steam (the current version, which uses Direct3D 12)
* **SteamVR**, or the **Meta Quest / Oculus app (Meta Horizon Link)**, or another OpenXR runtime with Direct3D 12 support
* A PC VR headset (see the table below)
* An **NVIDIA or AMD** graphics card (RTX class recommended). Teardown is a heavy game and VR needs a high frame rate.

| Headset | How it connects | Status |
|---|---|---|
| Meta Quest 3 | Steam Link + SteamVR | tested by the developer |
| Oculus Rift S | Meta Horizon Link (Oculus) runtime | v0.22 started and rendered, but the picture was squeezed (player report); v0.23 fixes that (not tested yet) |
| Meta Quest 2 / 3S / Pro | Link or Air Link (Meta runtime), Steam Link (SteamVR), Virtual Desktop | should work, untested (with Link / Air Link on the Meta runtime, v0.22 showed a squeezed picture; v0.23 fixes that) |
| Pico 4 / Neo 3 | SteamVR (PICO Connect / Streaming Assistant) | should work, untested |
| Valve Index, HTC Vive, other SteamVR headsets | SteamVR | should work, untested |
| Windows Mixed Reality headsets | WMR OpenXR runtime | untested; Windows 10 or Windows 11 23H2 and older only (Windows Mixed Reality was removed in 24H2) |

Graphics cards: NVIDIA (developer) and AMD (a player report on an RX 5700 XT, about 79 fps in the menu).

Tried a headset that is marked untested? Please tell us whether it worked (see "Reporting a problem").

## Download and install

1. Download [**TeardownVR-Mod.zip**](https://github.com/markos12900-beep/teardown-vr-mod/releases/latest/download/TeardownVR-Mod.zip).
   Or open https://github.com/markos12900-beep/teardown-vr-mod/releases/latest and download `TeardownVR-Mod-v0.23.zip`
   under **Assets** (not 'Source code').
2. Unzip it anywhere (for example on your Desktop).
3. **Close Teardown** if it is running.
4. Double-click **`Install.bat`**. It finds your Teardown folder by itself.
   It copies `dxgi.dll` into the Teardown folder and the Lua mod into `Documents\Teardown\mods\TeardownVR`.
   If it says access is denied, right-click `Install.bat` and choose **Run as administrator**.
   At the end it lists the game options that spoil the VR picture and asks whether to turn them off (answer Y or N,
   see "Game options to change once").
5. Start your VR runtime and connect the headset: SteamVR (Quest: the Steam Link app in the headset), or the Meta
   Horizon Link app with Link / Air Link.
   Which app must run depends on the `OpenXR runtime:` line in `teardown_vr.log`. If it says SteamVR: start SteamVR
   too (it runs over Link / Air Link), or make the Meta Horizon Link app the OpenXR runtime (Settings > General >
   OpenXR Runtime), or set `wait_for_runtime = no`.
6. Start **Teardown** from Steam.
7. In the game, open **Mods** > **Local files** > **Teardown VR Mod** and enable it. If the Steam Workshop copy of
   the mod is enabled, switch it off (never enable both, see "Steam Workshop version").
8. Load a level. Sandbox mode is a good place to start.

The mod connects to the headset by itself within a few seconds. If the headset is not connected yet, it keeps trying.

### Updating from an older version

Close Teardown and run `Install.bat` from the new zip. If you play with the Steam Workshop copy of the mod, also read
"Steam Workshop version" below.
If you had a settings file from an older version, `Install.bat` moves it to `teardown_vr.ini.<old version>.bak`
(for example `teardown_vr.ini.v0.22.bak`) and the mod writes a new file with all the new options at the next start.
Copy over any value you had changed.

**Updating from 0.22:** the setting `require_steamvr` is now called `wait_for_runtime` (an old file still works).
When you copy values into the new file, use `wait_for_runtime`, not `require_steamvr`.

### Game options to change once

These game options bend, blur or shake the VR picture. Set them in Teardown's **Options**:

* Graphics: **Barrel distortion OFF**, **Depth of field OFF**
* Graphics: **Motion blur OFF** - optional (the mod turns it off while VR is active; turning it off as well does no harm)
* Graphics: Render scale **100%**
* Input: **Head bob 0**, **Tool sway OFF**

`Install.bat` offers to switch off Barrel distortion, Depth of field, Motion blur, Head bob and Tool sway for you.
The change also applies when you play without VR. It keeps a backup of the game's settings file, and `Uninstall.bat`
offers to put your old values back.

While Barrel distortion or Depth of field is on, the headset shows a warning for 15 seconds after a level starts
(not in the main menu) and again when one of them is switched on. The game normally does not let a mod change its
options, so please switch them off yourself (or let `Install.bat` do it).

The option names are those of the English menu. With another game language, answer Y to the installer's question
(it works in any language) or switch the game to English briefly.

If your Steam shows it: right-click Teardown > *Properties* > *General* and turn off
"Use Desktop Game Theatre while SteamVR is active".

## Steam Workshop version

There is also a [**Teardown VR Mod** item on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3815974803). Please read this first:

* The Workshop item contains **only the Lua part** of the mod. It does nothing on its own.
* You **still need `dxgi.dll` from this release**. Run `Install.bat` from the zip as described above.
  When the Workshop item gets a new version, also install the `dxgi.dll` of the same version.
* The Lua part and `dxgi.dll` must have the same version, and the Workshop item is updated separately: it can be a
  version behind the newest release here (when v0.23 came out on GitHub, the Workshop item still had v0.22; see the
  change notes on its Workshop page). If it is older than the zip you installed, switch the Workshop copy off and
  enable the local copy that `Install.bat` installed (**Mods** > **Local files** > **Teardown VR Mod**).
  With an older Workshop copy VR still starts, but the newer features are missing, and `teardown_vr.log` says
  `bridge: Lua mod version ... does not match dll ...`.
* **Do not enable both** the Workshop copy and the local copy (Mods > Local files) at the same time. Enable only one of them.
* When both have the same version, it does not matter which one you enable: both use the tool and character models
  from your own Teardown installation.

## Controls

| Controller | In a level | In menus |
|---|---|---|
| Right trigger | Use tool (left mouse) | Click |
| Right grip | Near an object: pick it up with your hand (let go to throw). Otherwise: the game's normal grab (right mouse) | Right click |
| Left grip | Pick up / throw objects with your left hand | - |
| Left stick | Walk where you look (W A S D). Push further to walk faster | Arrow keys |
| Right stick left / right | Turn (snap 30 degrees) | - |
| Right stick down / up | Next / previous tool | Scroll |
| A | Jump (press the button fully) | Enter |
| B | Crouch (hold) | Esc |
| X | Interact (E) | - |
| Y | Map (Tab) | - |
| Left menu button | Pause (Esc) | Esc |
| Left menu button, **hold about half a second** | Switch VR mode: stereo > mono > theater > stereo | same |
| Left stick click | Flashlight (F) | - |
| Left stick click, **hold** | Switch aiming: hand or head | same |
| Right stick click | Recenter the view | Recenter the view |

To punch, just hit an object fast with your hand. No button is needed.

Keyboard (with the game window in focus):

| Key | What it does |
|---|---|
| F6 | Reload the settings file `teardown_vr.ini` |
| F7 | Recenter the view |
| F8 | Switch VR mode |
| F9 | Switch aiming (hand / head) |
| F10 | VR on / off |
| F11 | Show debug values on screen |

### VR modes

* **stereo** (default): real 3D. The eyes take turns, so it needs a high frame rate. Fast movement can look doubled.
* **mono**: both eyes see the same picture, but it still follows your head. Smoother. Try this if stereo makes you feel sick.
* **theater**: the whole game on a big flat screen in front of you. Good for a break.

## Settings

The first time you start the game with the mod, it creates **`teardown_vr.ini`** in your Teardown folder
(for example `C:\Program Files (x86)\Steam\steamapps\common\Teardown\teardown_vr.ini`).
Every option has a short explanation in the file. Change a value, save the file and press **F6** in the game.

The most useful options:

| Option | What it does |
|---|---|
| `start_mode = stereo` | VR mode at start: `stereo`, `mono`, `theater` or `off` |
| `wait_for_runtime = auto` | When VR starts, wait for SteamVR only when SteamVR is the OpenXR runtime the mod uses. With any other runtime (Meta Horizon Link / Oculus app, Virtual Desktop, Windows Mixed Reality) VR starts right away. `yes` = always wait until SteamVR runs (the 0.22 behaviour), `no` = never wait (with SteamVR this may start SteamVR by itself). Replaces `require_steamvr` |
| `xr_runtime = active` | Which OpenXR runtime the mod uses: `active` = the one Windows has as the active OpenXR runtime, like every other OpenXR game. `steamvr` = always SteamVR, even when another app (for example the Meta Horizon Link app) is the active runtime: for Quest players on Steam Link, ALVR or Virtual Desktop with SteamVR. Takes effect at the next game start |
| `game_option_warning = yes` | A short warning in the headset while Barrel distortion or Depth of field is on. The mod also tries once per level to hold Barrel distortion at 0 while VR runs (the game usually refuses this; your own value comes back when VR stops). `no` = no warning and no change to Barrel distortion |
| `turn_mode = snap` | `snap` (jumps, most comfortable) or `smooth` |
| `snap_angle = 30` | Degrees per snap turn |
| `smooth_speed` | Turning speed for smooth turning (degrees per second) |
| `walk_analog = yes` | The further you push the left thumbstick, the faster you walk: walking starts at `stick_deadzone` at about a third of full speed and reaches full speed near the edge. A lower `stick_deadzone` (for example 0.3) gives a wider slow range and also changes the menu arrows. `no` = any push past `stick_deadzone` walks at full speed (the 0.22 behaviour). The direction still snaps to 8 directions |
| `left_handed = no` | `yes` swaps the hands: the left controller holds the tool |
| `aim_mode = hand` | Aim with your `hand` or with your `head` |
| `sharpen = 0.7` | Sharpens the headset picture. 0 = off, 1 = strongest |
| `fov_mode = full` | `full` fills the whole view. `horizontal` is sharper but has black bands at the top and bottom. With the headset's own field of view (see `fov_submit`), `horizontal` works like `full` |
| `fov_submit = auto` | How the picture is handed to the VR runtime. `auto` = the headset's own field of view when the runtime needs it (Meta Horizon Link / Oculus app), otherwise the whole picture. `full` = always the whole picture with the wider field of view (the 0.22 behaviour). `headset` = always the headset's own field of view. Try `headset` if the picture looks squeezed |
| `world_scale = 1` | Change it if the world feels too big or too small |
| `ipd_scale = 1` | Strength of the 3D effect. 0 = flat, bigger = stronger |
| `theater_distance`, `theater_width` | Where and how big the flat menu screen is (metres) |
| `hand_style = gloves` | `gloves` (3D hands, see `hand_texture`), `lines` or `off` |
| `hand_texture = blocky` | `blocky` (square block-style hands and forearms), `glove` (work gloves), `skin` (bare hands) or `player` (see below) |
| `hand_offset_pos`, `hand_offset_rot` | Nudge the hands if they sit wrong on your controllers |
| `hand_physics = yes` | Grab, throw and push objects with your hands |
| `grab_max_mass = 120` | Heaviest object (kg) a hand can lift |
| `hand_collision = yes` | Solid hands: they push things, rest on tables and stop at walls. `no` = hands pass through everything |
| `hand_strength = normal` | How hard solid hands push and punch: `weak` (breaks less), `normal` or `strong` (moves heavy things) |
| `hand_punch = yes` | A fast hit with a solid hand knocks loose objects away. `no` = solid hands only push |
| `hand_steady = yes` | Keeps solid hands steady while you walk and when they touch a wall. `no` = the older hand movement |
| `show_body = yes` | See your character's body and legs when you look down. `no` = no body |
| `body_turn = yes` | Your body turns toward where you look once you turn your head more than about 50 degrees. `no` = it only turns when you use a tool or turn with the stick |
| `body_collision = yes` | Solid lower legs: walking kicks cans and small objects. `no` = only the game's normal player shape touches things |
| `scope_zoom = no` | `no` = the headset picture stays normal while you aim (the rifle scope and other tools that zoom). `yes` = it zooms in, as on a monitor |
| `haptic_scale = 1` | Controller vibration. 0 = off, 2 = double |
| `bind_<button> = <key>` | Change what a controller button does (the file lists all names) |
| `enabled = yes` | `no` turns the whole mod off without uninstalling it |

**`hand_texture = player` (experimental):** your character's own forearms and hands sit on the controllers instead of
the blocky hands. They do not make a fist or point. If they cannot be shown, you see the blocky hands and
`teardown_vr.log` says why (the `[hands]` line). The blocky hands stay the default.

Solid hands need `hand_style = gloves`. Solid hands, punching, solid legs and the visible body work in single-player only.
In multiplayer they stay off by themselves.

To see which OpenXR runtime the mod uses, look for the lines `OpenXR runtime:` and `XR loader: runtime` in
`teardown_vr.log`. The `FOV submit:` line shows whether the mod sends the headset's own field of view or the whole
picture.

## Sharper picture

Teardown draws one flat picture, and the mod stretches it over your whole headset view.
More pixels in the game means a sharper picture in the headset. The best way is **NVIDIA DSR** (AMD: *Virtual Super
Resolution* in the AMD Software, Display tab):

1. Open the **NVIDIA Control Panel** > *Manage 3D settings* > *DSR - Factors*.
   Tick **2.25x DL** (and 1.78x DL). Set *DSR - Smoothness* to about 50%. Click Apply.
2. In Teardown: *Options* > *Display*: **Fullscreen**, resolution **2880x1620** (that is 2.25x of 1920x1080).
3. If the frame rate drops too much, try 2560x1440 or go back to 1920x1080.
4. Quest with Steam Link: raise the streaming quality and bitrate in the Steam Link settings as far as your Wi-Fi allows.

## Known limitations

* **Experimental.** Things may break, look odd or run slowly.
* **Single-player only.** Multiplayer is not supported. Do not use this mod in multiplayer.
* **Tested by the developer only on a Meta Quest 3 with Steam Link.** A player ran it on a Rift S with the Oculus
  runtime. Other headsets and runtimes are untested (see the table under "Requirements").
* **New features are untested.** Everything new in v0.23 (starting without SteamVR, the squeezed-picture fix for the
  Meta Horizon Link runtime, the game-options warning, analog walking, player hands) has not been tried in a headset
  yet. The visible body, solid hands, punching, steady hands, solid legs and the scope setting (v0.22) have only had
  a little testing. Each one can be switched off on its own.
* **Player hands are experimental.** They are one rigid piece (no fist, no pointing), and the hand angle is
  estimated, so a thumb or palm may point the wrong way. If they cannot be shown, the blocky hands are used and the
  `[hands]` line in `teardown_vr.log` says why (for some solid-hand modes it asks for `hand_collision = no`).
* **Analog walking** still snaps to 8 directions. Full speed needs the stick pushed almost to the edge.
* **Your body is a copy.** When you look down you see a copy of your game character that the mod draws itself.
  Head and arms stay hidden (your VR hands replace the arms). If you change character, the copy is rebuilt by itself.
  The body hides itself in vehicles, when riding something, in water, when you lean or crouch far, when you die and in multiplayer.
* **Solid hands at walls.** A wall stops your hand. A thin outline then shows where your real hand is,
  and the tool keeps aiming where your real hand points.
* **Only the lower legs are solid.** Feet, thighs and the upper body use the game's normal player shape.
* **Short self-test.** When a level starts, the mod quickly checks that solid hands and legs are safe.
  If they are not, it turns them off by itself until the next level loads.
* **Scope.** With `scope_zoom = no` the mod asks the game not to zoom while you aim with any tool. If the game does not
  allow it, the picture zooms as before. The game's black scope ring may still show while you aim.
* **The tool in your hand is usually a copy.** While you hold a tool, you see a steady copy of it in your hand.
  The game's own tool only comes to your hand while you use it, so the bullets and sparks start in the right place.
  Tools from other mods always use the game's own tool.
* **The picture is softer than in a real VR game.** Teardown only draws a normal flat picture. See "Sharper picture".
* **Stereo needs a high frame rate.** The eyes are drawn one after the other. If 3D feels choppy, switch to mono.
* **The warning and the docs use the English option names.** Steam Cloud might put old game options back after the
  installer changed them; then switch them off in the game.
* Some tools from other mods may aim with your head instead of your hand.
* Heavy objects (over `grab_max_mass`) can be pushed but not lifted.
* **Antivirus warnings.** Your antivirus may warn about `dxgi.dll`. This mod works by placing its own
  `dxgi.dll` next to the game, so the game loads it at start. This is a common way for game mods to work
  (ReShade does the same), but it is also something malware can do. The file is new and not signed,
  so some antivirus programs do not trust it yet. You can upload `dxgi.dll` to
  [VirusTotal](https://www.virustotal.com/) to check it with many scanners before you install.

## Linux / Steam Deck (untested)

Nobody has tried the mod on Linux yet. It may work under Proton like this:

1. Copy `dxgi.dll` into the Teardown game folder (`steamapps/common/Teardown`). `Install.bat` does not run on Linux.
2. Copy the `TeardownVR` folder into the game's mods folder inside the Proton prefix
   (`steamapps/compatdata/1167630/pfx/drive_c/users/steamuser/Documents/Teardown/mods/`).
3. In Steam, set the launch options of Teardown to `WINEDLLOVERRIDES="dxgi=n,b" %command%`.
4. You need an OpenXR runtime that Proton exposes with Direct3D 12 support (SteamVR for Linux).
5. Start the game once, then set `wait_for_runtime = no` in `teardown_vr.ini` (in the game folder): the check for a
   running SteamVR may not see SteamVR under Proton.
6. Switch off the game options yourself (see "Game options to change once").

If you try it, please send `teardown_vr.log` from the game folder, whether it worked or not.

## Uninstall

* Double-click **`Uninstall.bat`** from the zip, **or**
* Delete `dxgi.dll` from your Teardown folder (and the folder `Documents\Teardown\mods\TeardownVR` if you like).

Without `dxgi.dll` the game is exactly as before. If `Install.bat` turned off game options, `Uninstall.bat` offers to
put your old values back (it only changes an option that is still off, so a value you changed later is kept).

## Troubleshooting

**The world looks stretched, bent or doubled / my eyes hurt.**
Turn off **Barrel distortion** and **Depth of field** in the game's *Options* > *Graphics*. Motion blur is optional
(the mod turns it off in VR). `Install.bat` can switch them off for you: run it again and answer Y.
While one of the two is on, the headset shows a warning for 15 seconds after a level starts.
If everything looks thinner and the world seems to turn when you look around, see "The picture looks squeezed" below.

**Nothing in the headset.**
Start SteamVR or the Meta Horizon Link app and connect the headset. The `OpenXR runtime:` line in `teardown_vr.log`
decides which app must run: if it says SteamVR, start SteamVR too (also with Link / Air Link), or make the Meta
Horizon Link app the OpenXR runtime (Settings > General > OpenXR Runtime), or set `wait_for_runtime = no`.
Quest on Steam Link while the Meta app is the active OpenXR runtime: set `xr_runtime = steamvr` and restart the game.
Wait a few seconds after starting the game, or press **F10** twice (VR off and on) to try again.
The lines `OpenXR runtime:` and `XR loader: runtime` in the log show which runtime the mod uses.

**The picture in each eye looks separate / doubled.**
First check the game options (see the first entry). If it still looks wrong, please send `teardown_vr.log`
(see "Reporting a problem").

**The picture looks squeezed / thinner and the world seems to turn when I look around.**
This happened in v0.22 with the Meta Horizon Link (Oculus) runtime (Rift / Rift S, Quest with Link / Air Link):
that runtime always uses the headset's own field of view, so the wider picture that the mod sent was squeezed.
v0.23 sends the headset's own field of view to such runtimes (`fov_submit = auto`). Check the `FOV submit:` line in
`teardown_vr.log`: it says whether the mod sends the headset's own field of view or the whole picture. If the picture
still looks squeezed, set `fov_submit = headset` in `teardown_vr.ini`, save and press **F6**. Please report it with
the bug report form, also when `headset` helped, and attach `teardown_vr.log` (see "Reporting a problem").

**Walking is slow unless I push the stick all the way.**
Push the stick to the edge for full speed. A lower `stick_deadzone` (for example 0.3) gives a wider slow range,
and `walk_analog = no` walks at full speed with any push, as in 0.22.

**The game does not start or VR never comes up after installing.**
Windows Smart App Control or your antivirus may block the unsigned `dxgi.dll`.
Check Windows Security > App & browser control > Smart App Control, or your antivirus quarantine.
`Uninstall.bat` (or deleting `dxgi.dll`) restores the normal game.

**Where is the log?**
`teardown_vr.log` is in your Teardown folder, for example
`C:\Program Files (x86)\Steam\steamapps\common\Teardown\teardown_vr.log`.
If the game crashed, there may also be a `teardown_vr_crash.log` next to it.
Please attach these files when you report a problem.

**Black or frozen picture in the headset.**
Open `teardown_vr.ini`, set `xr_queue = game`, save, then press F10 twice (or restart the game).

**The controllers do nothing in the game.**
The game window must have the keyboard focus. Click once on the Teardown window on your monitor.
Keep the Teardown window visible on the monitor (not minimized and not covered by another window).

**The view shakes when I walk.**
Set *Head bob* to 0 and turn *Tool sway* off in the game's *Options* > *Input*.

**I feel sick.**
Switch to mono (hold the left menu button for about half a second) or theater mode. Use snap turning. Take breaks.

**I want to switch off one of the new features.**
Open `teardown_vr.ini`, change the value, save and press **F6** in the game:

* The squeezed-picture fix (the headset's own field of view): `fov_submit = full` (the 0.22 behaviour)
* The game-options warning: `game_option_warning = no`
* Analog walking speed: `walk_analog = no`
* Player hands: `hand_texture = blocky`
* Waiting for SteamVR as in 0.22: `wait_for_runtime = yes` (restart the game)
* Body looks wrong or gets in the way: `show_body = no`
* Body turns when you do not want it to: `body_turn = no`
* Hands shake, stick to walls or get in the way: `hand_collision = no` (hands pass through everything again, as in v0.20)
* Punches throw things too far or break too much: `hand_strength = weak`, or `hand_punch = no`
* Legs catch on stairs or kick things you did not want to: `body_collision = no`
* You want the scope to zoom the picture: `scope_zoom = yes`
* You prefer the old gloves: `hand_texture = glove`

**The game got slower.**
The visible body and the steady hands cost some frame rate. Try `show_body = no` or `hand_steady = no`.

## Reporting a problem

Open an issue with the bug report form: https://github.com/markos12900-beep/teardown-vr-mod/issues/new/choose
Please say which headset, connection (Link, Air Link, Steam Link, Virtual Desktop, ...) and graphics card you use,
and attach `teardown_vr.log` from your Teardown folder.

## Licence

This project is released under the **MIT licence**. See [LICENSE](LICENSE).
Third-party parts are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Credits

* Made by markos12900-beep. Built with the help of Claude by Anthropic.
* **Teardown** is made by **Tuxedo Labs**. This mod is a fan project. It is **not affiliated with or endorsed by Tuxedo Labs**.
  Teardown and its assets belong to Tuxedo Labs and are not included here.
* Uses the OpenXR headers from the Khronos Group.
