# _Paranormasight: The Seven Mysteries of Honjo_ - geo-11 Stereoscopic 3D Fix

 _If you want to see the journey it took to get to this point, please [start here](../../../tutorials/paranormasight-1/README.md)_

- [Changelog](#changelog)
- [General](#general)
- [Instructions](#instructions)
- [Fixed Items and Issues](#fixed-items-and-issues)
- [Credits](#credits)
- [Thanks](#thanks)
- [LICENSE](#license)


<p align="center">
    <a href="screenshots/screenshot1.webp"><img src="screenshots/screenshot1.webp" width="75%" height="75%"></a>
</p>
<p align="center">
    <a href="screenshots/screenshot2.webp"><img src="screenshots/screenshot2.webp" width="75%" height="75%"></a>
</p>
<p align="center">
    <a href="screenshots/screenshot3.webp"><img src="screenshots/screenshot3.webp" width="75%" height="75%"></a>
</p>

## Changelog

- 1.0
  - Initial release

## General

[Store Link](https://store.steampowered.com/app/2106840/PARANORMASIGHT_The_Seven_Mysteries_of_Honjo/)

[PCGW](https://www.pcgamingwiki.com/wiki/Paranormasight:_The_Seven_Mysteries_of_Honjo)


Fix was created for the following build number of the game's executable:

- `2021.3.8.819`

Fix was tested with the following version(s) of geo-11:

- `v0.7.14`

If either of these items change due to updates, this fix may no longer work.  Any updates to this fix will be posted to [the repo](https://github.com/BigRobotBil/3d-releases/blob/main/Fixes/geo-11/Paranormasight/) it was downloaded from.

This fix was tested in the following environments and performed as expected in relation to the display type:

- Samsung Odyssey G9 G90XF
- LG 55UH8500
- Sony KDL-50W800C
- Hisense PX3-PRO
- New Nintendo 3DS

An Nvidia 5070 Ti was used to test/develop this fix.  Other brands/models are untested.

## Instructions

- geo-11 `v0.7.14` is included in this archive

Download the `7z` archive [included in this folder](./geo11_paranormasight_1.0.7z).

Navigate to the game's executable `PARANORMASIGHT.exe`:

`<path to your Steam library>\steamapps\common\PARANORMASIGHT\`

Place all files within this archive in the same directory.  Meaning in the same folder as the game's main executable, you should now have `d3dx.ini`, `nvapi64.dll`, `ShaderFixes\`, etc.

Adjust settings in-game or within the `d3dxdm.ini` to your liking, which includes the output method. By default, it is set to side-by-side output (`sbs`).


### Control Setup

> [!WARNING]
> If using a controller, you **MUST** remap the buttons described below in Steam Input so they are actual controller buttons and/or disable Steam Input. By default, they are mapped as "Game Actions," and geo-11 _will not_ pick them up correctly

The following key/controller bindings are active:
- Cycle through dept presets (`20`, `50`, `75`)
  - Header: `KeyDepthPresets`
  - `1` (in the number row)
  - `Left Stick Button`/`L3`
- Cycle through convergence presets (`0.25`, `0.50`, `0.75`)
  - Header: `KeyConvergencePresets`
  - `2` (in the number row)
  - `Right Stick Button`/`R3`
- Pop out UI/Text
  - Header: `KeyHUDDepthToggle`
  - `3` (in the number row)
  - `Select`/`Back`/`-`
- Kill 3D Completely
  - Header: `KeyNo3D`
  - `4` (in the number row)
  - `Right Trigger`/`R2`
- Toggle Pause Icon On/Off
  - Header: `KeyPauseToggle`
  - `0` (in the number row)

If you would like to permanently change the pause icon to always be off on startup, please edit the following variable under the `[Constants]` section to be `1` instead of `0`:

```ini
; Pause toggle
w20=0
```


Key bindings can be adjusted by editing the relevant sections in the `d3dx.ini` file.

> [!NOTE]
> Please reference <a href="https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes">the list of Virtual Keycodes</a> for precise mapping

## Fixed Items and Issues

_PARANORMASIGHT_ generally works without too many problems. The main issues arise when large textures are displayed on screen, and they get split in places they shouldn't. Other issues include textures appearing at a bad depth. I played through the game with a depth of `20` and a convergence of `.50`. The other values in the presets I found are _generally_ fine, but during sections where characters are close to the screen, it can get hard to look at.

Fixes the following:
- Characters that are "far away" are blurred, and this blurring breaks, causing characters to phase into themselves
- Various large textures cross into another dimension when appearing on screen, these instances have been fixed to, well, not do that
 - The map, inventory selections, flashbacks where a single texture is brought on screen, etc

During segments with the spirit board, convergence is forced down to `0.25`. If you want to disable this and control it yourself, comment out or delete the following section in the `d3dx.ini`:

```ini
[TextureOverride_SpiritBoard]
Hash=2b9e4b3b
filter_index=310
```

Remaining issues:
- The game has characters get _very_ close to the screen during interactions, to the point where characters will be borderline 1:1 with screen depth and sometimes in front of the screen. This can make the text hard to read
  - The HUD pop out and killing the 3D via the hotkeys can mitigate this issue, depending on your level of tolerance. Try both to see what you're liking is when this occurs
- Playing at a convergence at or above `1.0` will break many things in the game, and isn't recommended. The presets max out at `.75`, which I found to be tolerable
- If using the toggle to pop-out the text, this will carry over on some choices/screens where not everything will be popped out correctly
  - I attempted to kill the 3D in as many of the screens as I could, but there were some that I couldn't find a good flag for (for example, the Files/Persons of Interests)

An issue you may come across is that the "game over" screen (where you speak with The Storyteller in front of a television after dying in a scene) sometimes does not appear. There is still text to advance through and read, so you are not softlocked. This appears to happen in the normal game without geo-11 applied, and isn't a side-effect of using the fix.

## Credits

- cicicleta for providing the fix for the blurring issue and helping me out in general
- Toggles and some general fixes by Zeek
- Uses the 2019 Unity universal fix to fix a few common issues with the game (shadows, halos, etc)
  - The original release can be found [here](https://helixmod.blogspot.com/2018/09/unity-universal-fix.html)
- [`adjust_from_depth_buffer`](https://github.com/bo3b/3Dmigoto/wiki/Auto-Crosshair)

## Thanks

- Masterotaku for pointing me in the right direction that something was amiss with how I was approaching the blurring
- cicicleta for providing the fix for the blurring problem
- DHR, 4everawake for their work on the 2019 Unity universal fix
- Members of the HelixMod community that have made fixes over the years.  Even without that much direct documentation (and myself knowing nothing about shaders at all), it really wasn't too difficult to start putting pieces together after going through created fixes

## LICENSE

- For any fixes/patterns/whatever that I have created directly within this archive, do whatever you want.  Please reference the [Beerware license](https://fedoraproject.org/wiki/Licensing/Beerware) (but with me instead) for more information
    - If you learn something, that's all that matters.  If you want to give me credit for something, that's `pretty neat`
- For any fixes/patterns included from other individuals, please reference their release information for how they should be attributed and/or reused

----Zeek/BigRobotBil