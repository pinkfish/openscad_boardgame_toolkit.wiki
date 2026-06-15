# LibFile: chicken.scad

This file has all the modules needed to make chicken tesselations.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`TesselationChickenHex()`](#module-tesselationchickenhex)


### Module: TesselationChickenHex()

**Description:** 

Make a chicken hex from a kite tesselation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | length of the chicken

**Example 1:** 

<img align="left" alt="TesselationChickenHex() Example 1" src="images/chicken/tesselationchickenhex.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationChickenHex(size=20);

<br clear="all" /><br/>

---

