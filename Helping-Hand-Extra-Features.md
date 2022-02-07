# Table of Contents
<details>
<summary>Click to expand Table of Contents</summary>

  * [Animated Parallax Stylegrounds](#animated-parallax-stylegrounds)
  * [HD Parallax Stylegrounds](#hd-parallax-stylegrounds)
  * [Reskinning Strawberries in Menus](#reskinning-strawberries-in-menus)
  * [Custom Wipes](#custom-wipes)

</details>

This page lists all features from max480's Helping Hand that are not entities, triggers or effects.

## Animated Parallax Stylegrounds

This allows you to have an animation you can use as any other parallax styleground.

In order to make an animated parallax:  

*   add all your frames in `Graphics/Atlases/Gameplay/bgs/MaxHelpingHand/animatedParallax/YourModName/bgName00.png`, `bgName01.png`, etc...
*   if you want a specific frame rate, specify it in the animation name by adding `XXfps` at the end of it: `mySlowBackground3fps00.png`, `mySlowBackground3fps01.png`... If you don't, the default frame rate will be 12fps (same as for decals). The frame rate does not have to be an integer: `myVerySlowBackground0.5fps00.png` will display at 0.5 frames per second (1 frame every 2 seconds).
*   then, set up one of the frames as a parallax styleground in Ahorn as you would for a regular parallax.

Those steps also work with **Sine Parallax Stylegrounds** from [Flaglines And Such](https://gamebanana.com/mods/53762), if you want your animated stylegrounds to oscillate as well.

## HD Parallax Stylegrounds

This allows you to have a parallax styleground that renders in high resolution (1920x1080) instead of in-game resolution (320x180).

In order to make a parallax render in high definition, you just have to place it in `Graphics/Atlases/Gameplay/bgs/MaxHelpingHand/hdParallax/YourModName/bgName.png`, and to add it to your map like you would add any other parallax styleground.

There are some quirks to take into account though:
- only background HD stylegrounds are supported (for now), checking the "foreground" checkbox will make it disappear.
- HD stylegrounds will render behind everything else, including other stylegrounds. (This is because the entire gameplay is on a 320x180 "layer", so inserting a HD styleground in there would require changing how level rendering works, as opposed to just rendering a styleground behind gameplay.)
- you might need to multiply X/Y and Scroll X / Scroll Y values by 6 compared to what you usually type, since 1920x1080 is 6 times 320x180.

## Reskinning Strawberries in Menus

This allows you to reskin the strawberry on chapter cards or in the pause menu.

If your map is in `Maps/yourmapfoldername/map.bin`, put the strawberry image to use in `Graphics/Atlases/Gui/MaxHelpingHand/yourmapfoldername/strawberry.png`. To reskin the golden berry icon, do the same, but name the file `goldberry.png` instead. (You can reskin the strawberry in the level itself by using Sprites.xml, [check the wiki for that](https://github.com/EverestAPI/Resources/wiki/Reskinning-Entities#reskinning-entities-through-spritesxml).)

## Custom Wipes

The wipe is the animation that is played to fade the screen out, most frequently when Madeline dies.

If you have a series of 1920x1080 PNG files in black and white (or black and transparent), you can turn it into a custom wipe. [Visit this website for instructions!](https://max480-random-stuff.herokuapp.com/celeste/wipe-converter)
