# Changelog

## 1.0.2

- Fixed: characters and Titans missing their body (only hair left) on Snapdragon phones with an older graphics driver, seen on Adreno 610 and 650. A change in 1.0.0 caused it; 1.0.1 did not reach all of these phones.
- Those phones prepare their shaders once more at the first start. This can take a few minutes.

## 1.0.1

- Attempted fix for characters missing their body (only the hair was drawn) on Adreno 650 with the built-in driver 512.502. Not confirmed on such a phone yet.
- Nothing changes on other phones.

## 1.0.0

First public release.

**Play**
- 60 FPS at the game's normal speed, or 30 for weak phones. The picture fills the whole screen without stretching.
- Touch controls made for a phone: menus are tapped or swiped, and every button and part of the battle HUD can be moved, resized or hidden.
- First person view.
- Item button: one swipe moves one item. Hold it for a wheel, slide to the item and let go.
- FOV button: hold and slide to set how wide you see, 0.5x to 3x. Turn it on in *Recomp > Screen*.
- Gamepads over Bluetooth or USB. Select opens the Recomp settings; hold it to provoke Titans.

**Picture**
- 3D resolution from 40% to 200% with FSR upscaling, colour filters, and presets.
- Smooth edges in two kinds: FXAA with a percentage, and MSAA 2x or 4x, cleaner but heavier.

**Your files**
- The game may lie on the SD card, also inside another folder.
- Saves from a PS Vita or Vita3K, from any region. Your own DLC.
- Mods for textures and 3D models, with a preview. Every model goes out and in as GLB: characters, Titans, horses, blades, scabbards and ODM gear.

**App**
- English and Indonesian.
- Updates are found, downloaded and installed from inside the game.
- Bug reports are off until you turn them on.

**Not confirmed yet.** The fixes for PowerVR phones (freezes, black flicker), and MSAA and the FOV button on phones other than the developer's.

## Test versions

Versions 0.5 to 0.7 went to testers in December 2026. If you still have one, or the 1.0.0 of 26 December, see [Updating](INSTALL.md#updating).
