# LibFile: pentagons.scad

This file has all the modules needed to make a sheep tesselation.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`SheepTesselation()`](#module-sheeptesselation)


### Module: SheepTesselation()

**Description:** 

Make a sheep tesselation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | length of the sheep
`x`                  | x location
`y`                  | y location
`thickness`          | thickness of the sheep

**Example 1:** 

<img align="left" alt="SheepTesselation() Example 1" src="images/pentagons/sheeptesselation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    SheepTesselation(size=20, x=0, y=0, thickness=2);

<br clear="all" /><br/>

---

