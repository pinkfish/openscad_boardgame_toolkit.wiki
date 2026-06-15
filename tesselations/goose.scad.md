# LibFile: goose.scad

This file has all the modules needed to make a goose tesselation.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`TesselationGoose()`](#module-tesselationgoose)
- [`TesselationGooseBlock()`](#module-tesselationgooseblock)
- [`TesselationGooseGrid()`](#module-tesselationgoosegrid)
- [`TesselationGooseArea()`](#module-tesselationgoosearea)


### Module: TesselationGoose()

**Description:** 

The nice goose shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`flip`               | flip the tail end
`size`               | size of the hex
`thickness`          | thickness of the sides

**Example 1:** 

<img align="left" alt="TesselationGoose() Example 1" src="images/goose/tesselationgoose.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGoose(size=20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="TesselationGoose() Example 2" src="images/goose/tesselationgoose_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGoose(size=20, thickness=0.5);

<br clear="all" /><br/>

---

### Module: TesselationGooseBlock()

**Description:** 

The nice goose shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the goose
`thickness`          | the thickness of the goose

**Example 1:** 

<img align="left" alt="TesselationGooseBlock() Example 1" src="images/goose/tesselationgooseblock.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGooseBlock(size=30, thickness=1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="TesselationGooseBlock() Example 2" src="images/goose/tesselationgooseblock_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGooseBlock(size=20, thickness=0.5);

<br clear="all" /><br/>

---

### Module: TesselationGooseGrid()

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

<img align="left" alt="TesselationGooseGrid() Example 1" src="images/goose/tesselationgoosegrid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGooseGrid(5, 5, size=30, thickness=1);

<br clear="all" /><br/>

---

### Module: TesselationGooseArea()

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

<img align="left" alt="TesselationGooseArea() Example 1" src="images/goose/tesselationgoosearea.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGooseArea(200, 100, size=50, thickness=2);

<br clear="all" /><br/>

---

