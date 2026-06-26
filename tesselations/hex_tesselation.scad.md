# LibFile: hex\_tesselations.scad

This file has all the modules needed to make a variety of tesselations.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`generate_hexagon()`](#function-generate_hexagon)
- [`FlyingBirdTesselation()`](#functionmodule-flyingbirdtesselation)
- [`TesselationFlyingBirdGrid()`](#module-tesselationflyingbirdgrid)
- [`TesselationFlyingBirdArea()`](#module-tesselationflyingbirdarea)


### Function: generate\_hexagon()

**Description:** 

Function to calculate vertices for an irregular hexagon if you give the side_lengths and interor angles.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`side_lengths`       | the lengths of the sides to make the hex for, only 5 specified last one is calculated
`interior_angles`    | the interior angles for use inside the hex, only 5 specified last one is caldulated
`current_x`          | interal counter
`current_y`          | interal counter
`current_angle`      | interal counter
`num`                | interal counter

---

### Function/Module: FlyingBirdTesselation()

**Description:** 

Makes a hex sized flying bird tesselation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size of the bird
`thickness`          | thickness of the bird (default 0)

**Example 1:** 

<img align="left" alt="FlyingBirdTesselation() Example 1" src="images/hex_tesselation/flyingbirdtesselation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    FlyingBirdTesselation(20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="FlyingBirdTesselation() Example 2" src="images/hex_tesselation/flyingbirdtesselation_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    FlyingBirdTesselation(20, 2);

<br clear="all" /><br/>

---

### Module: TesselationFlyingBirdGrid()

**Description:** 

The nice goose shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`row`                | number of rows
`col`                | number of columns
`size`               | size of the goose
`thickness`          | thickness of the goose

**Example 1:** 

<img align="left" alt="TesselationFlyingBirdGrid() Example 1" src="images/hex_tesselation/tesselationflyingbirdgrid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationFlyingBirdGrid(5, 5, size=30, thickness=1);

<br clear="all" /><br/>

---

### Module: TesselationFlyingBirdArea()

**Description:** 

The nice goose shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the space
`length`             | length of the space
`size`               | size of the goose
`thickness`          | thickness of the goose

**Example 1:** 

<img align="left" alt="TesselationFlyingBirdArea() Example 1" src="images/hex_tesselation/tesselationflyingbirdarea.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationFlyingBirdArea(200, 100, size=50, thickness=2);

<br clear="all" /><br/>

---

