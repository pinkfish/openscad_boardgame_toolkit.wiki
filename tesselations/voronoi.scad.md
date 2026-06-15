# LibFile: voronoi.scad

This file has all the modules needed to make voronoi tesselations.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`VoronoiPoints()`](#function-voronoipoints)
- [`NormalizeVector()`](#function-normalizevector)
- [`Vornonoi()`](#functionmodule-vornonoi)


### Function: VoronoiPoints()

**Description:** 

Generates a set of Voronoi points to use in the system to make
the nice voronoi pattern.

---

### Function: NormalizeVector()

**Description:** 

Normalizes the vector to a size of 1, but keeps the relative sizes.

---

### Function/Module: Vornonoi()

**Description:** 

Creates a voronoi pattern to use on lids (and elsewhere).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the space to fill
`length`             | length of the space to fill
`thickness`          | thickness of the gaps between the shapes
`corner_size`        | how much rounding to use in the corners
`cellsize`           | the size of the cells in the space
`seed`               | the seed to use for the random number (degault [default\_voronoi\_seed](base_bgtk.scad#constant-default_voronoi_seed))
`allowable`          | how much space to randomize within the cell

**Example 1:** 

<img align="left" alt="Vornonoi() Example 1" src="images/voronoi/vornonoi.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Voronoi(width=100, length=100, thickness=1.5);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="Vornonoi() Example 2" src="images/voronoi/vornonoi_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(Voronoi(width=100, length=100, thickness=1.5));

<br clear="all" /><br/>

---

