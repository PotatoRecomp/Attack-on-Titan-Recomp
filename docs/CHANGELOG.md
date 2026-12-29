# Changelog

## 1.0.5

**Fixed**
- A crash during missions that came with 1.0.4. It was the crash reported most.
- Roofs and ground that swayed when the camera turned on wide screens.
- Mod screen: Mikasa's cheek no longer has a hole.

**Performance**
- Less processor work for drawing.
- The color filter costs the GPU less.
- People far away are drawn with simpler shapes. Up close nothing changes.

**Not confirmed yet.** These have not been confirmed on a phone that had the problem:
- On-screen buttons that shrank by themselves after coming back from another app.
- Stuck at the end of a video: the game now goes on by itself after a few seconds.
- Sound that was gone after coming back from the background on some phones: the game opens its sound again.
- The help for a companion's stuck horse no longer lifts horses that are simply standing still.

**Known problems**
- A rarer crash during missions and one in the camp are still there. If the game closes by itself, please send the report.

## 1.0.4

**Fixed**
- The short stutter that came back every 10 seconds on some phones. Fights no longer hitch when a trophy is won.
- A rare crash in the camp after long play.
- Sound that died completely during play on some phones.
- A game file that is missing or cut short is now reported. Before, the game crashed when starting to play, or froze at a video.
- Leaving the game no longer scrambles the phone's home screen.
- Questions and notices in the camp no longer flicker.
- The smoke signal asking for help is green again, as in the original.
- The item row no longer falls apart when the HUD is resized or moved.

**Fights**
- The camera shake when a Titan stomps or you attack is much softer.
- Titan form: the buttons stay those of a Titan while someone is speaking.
- The hint for combat orders now names the steps: lock on to a Titan first, then tap the Action button.

**Controls**
- Mission results: the Back button that did nothing is now Skip. A tap on the empty part beside the list goes on too.
- In the camp the character stops as soon as the stick is let go, even while the sprint button is still held.

**Not confirmed yet.** These work in tests on a PC but have not been confirmed on a phone:
- Small Titans that twitched when their movement changed.
- A companion's horse that walks on the spot against a low wall is helped over it after 4 seconds. It could hold up a whole mission.
- When the game folder cannot be written to, the save goes to the phone's own storage. A failed save now says why.
- At 30 FPS, 90 and 120 Hz screens are asked to go down to 60 Hz right away.

## 1.0.3

**Fixed**
- The screen that stayed dark forever while saving or loading on some phones. A short notice now says *Game saved* and *Save loaded*.
- Sound that stayed silent after a phone call or after changing headphones.
- A damaged game file led to a black screen or a crash without a word. It is now reported, and unpacking again really replaces it. When unpacking fails, the message says why.
- At 60 FPS the camera shake ran twice as fast as in the original, so small Titans far away seemed to have a fit.
- The game's videos and pictures no longer show in the phone's gallery, including those already there.
- Whole-body mods: the mod's face no longer shows up on outfits it does not belong to.
- The Back button that did nothing on the expedition route screen is gone. The way out is Fall Back.

**Sound**
- Wind, leaves and distant footsteps are no longer too loud, and the volume no longer rises and falls by itself. The mix follows the original game, with effects 30% quieter.
- A larger sound buffer against crackling.

**Controls**
- New button in battle: Provoke Titans. It can be moved in the layout editor.
- Gamepad: Select is now the game's own gesture and Provoke Titans button. The settings open with Home, or with L3 and R3 together.
- Less, More and OK buttons while you choose how many to buy or sell.
- The left stick is always visible.

**Lighter**
- The game no longer waits for the screen in every frame, so the processor is not pushed without need. Picture quality stays the same.
- At 30 FPS, 90 and 120 Hz screens go down to 60 Hz.
- When the phone gets too hot, the game offers 30 FPS in the camp or the main menu.

**Storage**
- A game file on the SD card is unpacked to the SD card too, if there is room.

**Not confirmed yet.** Phones with a PowerVR graphics chip that read textures wrong (black or broken picture) are now noticed by the game, which then uses another format. That and unpacking to an SD card have not been tried on such a phone.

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
