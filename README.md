![Someone by a campfire at the edge of a birch wood, with three of the dead coming out of the grass](banner.png)

# 2D Euro Jank

A top-down extraction game set in a made-up Eastern European exclusion zone. Go in, find what you can, and make it to the end of the route before the emission comes: what you've found is yours once you're home.

**[Download the latest version](https://github.com/okijohnr/2d-euro-jank/releases/latest)**

## Which file

| File | For |
|---|---|
| `eurojank-windows-x86_64.zip` | Windows 10/11 (64-bit). Unzip and run `eurojank.exe`. It isn't signed, so SmartScreen may warn: More info, then Run anyway. |
| `eurojank-linux-x86_64.AppImage` | Linux PCs (x86_64). Make it executable (`chmod +x`) and run it. Needs FUSE. |
| `eurojank-linux-x86_64.tar.gz` | Linux PCs and Steam Deck (x86_64). Unpack it and run the one file inside. |
| `eurojank-android-arm64.apk` | Android, arm64. For handhelds with built-in controls, and from 0.9 for phones and tablets by touch. |
| `eurojank-rgds-portmaster.zip` | Anbernic RG DS, as a PortMaster port. Unzip into the ports folder. |

## Updates

The game can update itself on Windows and Linux (from 0.3), on Android (from 0.4; Android asks you to confirm each one) and on the RG DS (from 0.6): when a new version is out, the title screen shows an **UPDATE TO** row. Nothing is installed until you pick it, and your saves are backed up first. You can switch the check off in the options. On the RG DS with a version before 0.6, or on Android with one before 0.4, download the new file from here.

(Files named `eurojank-update-…` and `update.json` in a release are for the game itself. You don't need them.)

## Controls

| Action | Gamepad | Keyboard + mouse |
|---|---|---|
| Move / aim | Left stick / right stick | WASD / mouse |
| Aim down sights / fire | LT / RT | Right mouse / left mouse |
| Reload | X | R |
| Interact | X, when something's in reach | E |
| Sprint | L3 | Shift |
| Dodge roll | A | Space |
| Inventory | Y | Tab |
| Shovel | B | F |
| Quick slots | D-pad | 1 to 4 |
| Throw a grenade, once it's in hand | Hold RT to aim, let go | Hold left mouse, let go |
| Light | R3 | T |
| Night vision goggles | Hold R3 | N |
| Variable scope, while aiming | LB or RB | Mouse wheel |
| Pause | Start | Esc |
| Note down a bug (from 0.8) | Start + Select | F9 |

From 0.7.3 you can put any of these on another button or key: **OPTIONS > CONTROLLER > CHANGE THE BUTTONS**, or **OPTIONS > KEYS AND MOUSE**. **FIELD GUIDE** in the pause menu explains how the rest works.

From 0.7 you can move on the D-pad instead, with the quick slots on the left stick: **OPTIONS > MOVE ON THE D-PAD**. From 0.7.1 you always sprint when you do.

In the inventory, click a thing to pick it up and click again to put it down, or click it twice to send it across. (To hold and drag instead: **OPTIONS > KEYS AND MOUSE > MOVING ITEMS**.) On a gamepad, A moves things, Y sends them across and X has the rest. From 0.8 there are captions, colour help and more under **OPTIONS > ACCESSIBILITY**.

## Touch

From 0.9 you can play by touch on Android: a stick on the left to walk, one on the right to aim (push it all the way to fire), and buttons for the rest. They're there from your first touch until you use a controller. **OPTIONS > TOUCH** has their size, how solid they are, and whether pushing the stick fires.

## Two screens

From 0.7.1, a handheld with two screens keeps your backpack open on the second one. It works by touch: drag to move things, tap twice to quick-move, hold for the menu. To play on one screen, turn it off: **OPTIONS > SECOND SCREEN**.

## Playing together

Up to four players, from version 0.5:

- **Split-screen:** hold Start on a controller in the bunker. Best on a widescreen display; three or four players need 1080p or better.
- **LAN:** pick **LAN GAME** on the title screen. One of you hosts, and the others on the same network join. PCs and handhelds can play together, and everyone needs the same version. If joining times out, allow UDP ports 24755 and 24756 through the host's firewall.
- **Both:** a machine with players in split-screen can host or join a LAN game too.

From 0.9.2, **WHO YOU ARE** on the title screen gives you a character: a name and a suit colour. What they wear and carry goes with them, into any of your saves and into anybody's LAN game. **Q** (or **Select**) points something out to the others.

## Credits

Made by John Richardson, with assistance from LLMs. Built with [Godot Engine](https://godotengine.org) (its licences are in the game: Credits, then X or Tab) and Aseprite. The sounds come from CC0 and public domain recordings, listed in [SOUND_CREDITS.md](SOUND_CREDITS.md). The RG DS build includes [libevdev](LIBEVDEV_LICENSE.txt).

The Zone in this game is made up. Chornobyl is not.

This repo holds the downloads only, not the game's source. All rights reserved, except for the parts above, which keep their own licences.
