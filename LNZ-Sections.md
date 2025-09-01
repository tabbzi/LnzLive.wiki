In this section, you will find how to use LNZ sections and what does and does not affect visuals rendered in Lnzlive. LnzLive does not yet support and render all LNZ sections that control game visuals, nor always does so consistent to the games. Most information about how these sections affect game visuals was discovered by Carolyn Horn of [Carolyn's Creations](https://homebody.eu/carolyn/carolyn.htm), and draws directly from her LNZ tutorials captured also in the [melissamcewen/carolyns-bible](https://github.com/melissamcewen/carolyns-bible/) repository.

# Declarations

## `[Species]`

## `[Species]`

# Scales

# 

# Overrides

# Colors and Textures

## `[Palette]`

Feature exclusive to [Prism's PetzA](https://ratshack.neocities.org/text/petz/petzutils) mod. Accepts a single line with the file name of a palette BMP saved to `Resource/Palettes/`.

```
[Palette]
cottagecore
```

For example, this will tell the game to use `Resource/Palettes/cottagecore.bmp` for indexed colors.

In LnzLive, `[Palette]` affects these colors, so long as you have loaded a palette ramp PNG of the same indexed colors, and displays in Options Menu -> View Palette.

Custom palettes can be loaded from local storage, but need to be in a color ramp PNG format. **You will need to convert your BMP palette image to a PNG in the format that LnzLive expects**. You can generate this using either of these web tools:

- [Petz Palette Converter](https://draconizations.github.io/petz-palette-converter/)
- [Petz Paletteiare](https://tabbzi.github.io/petz-paletteiare/)

To load your palette image, use the "Import LNZ / BMP / PNG" button. These should now appear under `Local Palettes` in the file tree. You can now apply the palettes as normal in the LNZ data, make sure to omit the `.png` at the end. Or, double-click the palette file name to apply automatically.

You can also add files directly for LnzLive to access from your file system:

Go to `%APPDATA%/Godot/app_userdata/PetzRendering/resources/textures` (you may have to create this folder).

> *Loading palettes from palette BMP files directly is a **planned feature**.*

## `[256 Eyelid Color]`

## `[Texture List]`

# Visuals

# Inheritance


# Unorganized

[Fur Pattern Balls]
[Fur Color Areas]
[Fur Markings]
[Marking Factor] (apparently unused)
[Spot Factor] (apparently unused)
[Adjust Clothing]
[Flat Clothing]
[Add Clothing]
[Force To Female] and [Force To Male]
[Color Info Override]
[Outline Color Override]
[Fuzz Override]
[Ball Size Override]

[Thin/Fat]
[Texture List]
[Add Ball]
[Default Linez Thickness]
[Linez]
[Paint Ballz]
[Ballz Info]


Available in Babyz only
----------------------
[Eyelash Info]
[Polygons]

Available in all games
---------------------

[Sounds]
[Species]
[Little one]
[Default Linez File]
[Eyes]
[256 Eyelid Color]

Very important for breedz where the ballz positions are radically
changed
--------------------------
[Project Ball]  
[Move]
[Whiskers]  
[Omissions]
[Add Ball Override]

things which control the rendering of the pet on-screen
----------------------------
[Draw Small Balls]
[Z Shade Slope] 
[Default Glue Ball] 
[Line Render Mode]  
[Circle Render Mode]
[Draw Linez Before Ballz]

things which control certain shapes without the effort of using [Move]
etc
------------------------------
[Ear Extension] 
[Face Extension]
[Body Extension]
[Default Scales]
[Feet Enlargement]  
[Head Enlargement]  
[Leg Extension] 

The way the head works
------------------
[Head Tilt Limits]  
[Head Rotation Limits]
[Head Shot] (same as [Get Info] in Oddballz)

The real crazy-gang
------------------
[Key Balls]
[Num Ballz]

Telling the game to use certain ballz as particular body parts
========================
[Extra Head Balls]
[Extra Balls]
[Left Brow Balls]
[Right Brow Balls]
[Jowlz Balls]
[Whisker Balls]
[Tail Balls]
[Left Ear Balls]
[Right Ear Balls]
[Left Arm Balls]
[Right Arm Balls]
[Head Balls]
[Left Foot Balls]
[Right Foot Balls]
[Left Hand Balls]
[Right Hand Balls]
[Left Leg Balls]
[Right Leg Balls]
[Body Balls]

Not so useful to hexers
======================

[Lnz Version]
[Additional Frames] 
[Breed Name]
[No Texture Rotate]  (<B>not</B> as useful as it sounds)

[Default Factors]
Personality of the breed -- great stuff

[Outline Type]
[Outline Color]
[Fuzz]
[16 Ball Color]
[Ball Size Diffs]
[Speckle Color]
[Body Area]
[Ball Texture]
[256 Ball Color]
Just a  bunch of overrides

[Skeleton Type]
[Vocal Type]
[Swat Type]
[Sing Type]
[Extra Sounds]
[Learning Rate]
[Num Tricks]
[Align To Food Offset]
[Locomote Types]
[Grub Love]
[Favorite Toy]
[Favorite Flavor]
[Poison Flavor]
[Clumsiness]
[JumpToCeiling]
Lots of goodies in that lot!!  I particularly enjoy Grub Love
and wish I could have all three grubz' numbers in there.

[MinBallScale]
[MaxBallScale]
[MinMasterScale]
[MaxMasterScale]
Can get some interesting effects, as well as
crashes, with this lot

[Feeding Times]
[Fasting Times]
[Awake Times]
[Sleeping Times]
Control your breed's sleepiness and hungriness :-)

[Farminator Switches]
Transformations!!

[OddLove Breed Name]
Awww...

[16 Eyelid Color]
[16 Iris Color]
[Pupil Color]
Not so useful

[Strings]
tips etc

[Move Up]
[Move Foward]
[Move Sideways]
Just the [Move] command done the way it was before Petz II

[Dont Layer Ballz]
Interesting effects

[Get Info]
Appearance in the info screen