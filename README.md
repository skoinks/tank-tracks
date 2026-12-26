# Tank Tracks

![Tank Tracks](images/banner.png)

**A plugin that makes tracked vehicles possible in SnowRunner. It's not a vehicle pack.** Vehicle mods made for it get working tracks:
links that run round the wheels, a drive for each side, and turning on the spot.

By itself it changes nothing in the game. It doesn't put tracks on the game's own trucks, or on mods that weren't made for it. There's
one vehicle to try it with, the Tracked Carrier, in the modders kit.

![The Tracked Carrier climbing out of a river](images/carrier.gif)

[Watch the whole video on mod.io](https://mod.io/g/snowrunner/m/tank-tracks) (50 seconds, no sound). The gear shifter in it
is [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul).

![The Tracked Carrier driving over uneven ground](images/driving.gif)

This is an early, experimental version.

## Downloads

On the [Releases page](https://github.com/skoinks/tank-tracks/releases):

- **tank_tracks:** the plugin. This is all you need to play with tracked mods.
- **tank_tracks_modders_kit:** for making tracked vehicles. It has the guide and the Tracked Carrier, a finished vehicle that you can also
  just drive.

## Requirements

- SnowRunner on PC. Made for the Steam version (1.907887, season 19). The Epic version is untested.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

Sideloader isn't needed.

## Install

1. Close the game.
2. Copy the `scripts` folder from the **tank_tracks** zip into `SnowRunner\Sources\Bin`. You should have
   `Sources\Bin\scripts\sr_tracks.asi`.

On Linux or a Steam Deck, Proton doesn't load `dinput8.dll` by itself. In Steam, set the game's launch options to:

```
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

### The Tracked Carrier

It works in the Proving Grounds, not in the campaign. You won't find it by searching the Mod Browser, which only lists mods from mod.io.

1. Copy `Mods\tracked_carrier` from the **modders kit** into `Documents\My Games\SnowRunner\Media\Mods`. If there's no `Media` or `Mods`
   folder, create it.
2. In the main menu, open **Mod Browser > More > Select map** and pick the Summer or Winter Proving Grounds.
3. Once you're on the map, open **Mod manager** in the **Tools** menu (top right) and enable `tracked_carrier`. It's already converted.
4. Open **Garage** in the Tools menu. The carrier is in the truck store under scouts, for 1000. If it isn't there, press **Reload** in the
   Tools menu.

If it isn't in the Mod manager:

- `classes`, `meshes` and `textures` should be directly inside `Media\Mods\tracked_carrier`.
- If Windows keeps your Documents in OneDrive, use that Documents folder.
- `base\Mods\.modio` is for mod.io mods. The carrier doesn't go there.

### Update or uninstall

To update, copy the new `scripts` folder over the old one.

To uninstall, sell your tracked vehicles and disable their mods, then delete `sr_tracks.asi`.

## Driving

![The Tracked Carrier turning on the spot](images/turning.gif)

- **Left and right with the throttle:** turns while driving.
- **Left and right without the throttle:** turns on the spot.
- **In reverse** it steers like a car. To change that, set `ReverseLikeCar=0` in the settings.
- **Broken wheels** weaken their track. When more than half of them are broken it comes off, until you repair the wheels. To switch this
  off, set `Damage=0` in the settings.

The settings are in `Documents\My Games\SnowRunner\sr_tracks.ini`. The plugin makes this file the first time you play. Changes work as soon as
you save it.

## For modders

One `<Tracks>` block in the truck's XML sets it all up. Trucks without the block aren't touched. You make:

- the truck's mesh, with a bone for each road wheel
- a mesh of up to 16 track links, which the plugin repeats until the track is full

Also supported:

- tracks that follow the suspension, with your choice of slack, grip and turning force
- several kinds of track for one vehicle, sold in the garage as tires
- steering levers that move, with the driver's hands on them
- four tracks, and vehicles that bend in the middle to steer
- track prints on the ground, with a script that makes the textures

`guide.html` in the modders kit explains every step and setting, with a list of common mistakes. The Tracked Carrier is a finished example
to copy from, with its FBX files and textures.

Your players need the plugin as well as your mod, but not the kit. Please link them here instead of packing the plugin with your mod.

## Known limits

- Co-op, tracked trailers and uploading a tracked mod to mod.io are untested.
- Without the plugin, a tracked vehicle has no visible tracks and doesn't steer.
- After a game update the plugin looks for what it needs in the new version, and stays off if it can't find it.

## Problems

Report problems in Issues and attach `Documents\My Games\SnowRunner\sr_tracks.log`.

## Credits

The Tracked Carrier is built from two models shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), both changed:

- ["GAZ-47"](https://sketchfab.com/3d-models/gaz-47-23eccd03cb3240589ad2f8bdbaed5266) by Labus: body, wheels and links
- ["Steyr RSO/01"](https://sketchfab.com/3d-models/steyr-rso01-b31001851855484f9321b1001242bb8a) by Hsu.Pei.Ge: seat, levers and
  instrument panel

## Terms

The plugin is free to use. Please don't reupload or modify it. The source code is not included.

See also [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul),
[Overdue Maintenance](https://github.com/skoinks/overdue-maintenance), [Walk Around](https://github.com/skoinks/walk-around)
and [Exterior Gauges](https://github.com/skoinks/exterior-gauges).

Not affiliated with Saber Interactive or Focus Entertainment.
