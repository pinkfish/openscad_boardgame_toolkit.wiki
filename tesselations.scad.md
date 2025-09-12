# LibFile: tesselations.scad

This file has all the modules needed to make a variety of tesselations.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`EscherLizardSingle()`](#module-escherlizardsingle)
- [`EscherLizardTrangle()`](#module-escherlizardtrangle)
- [`EscherLizardSingleOutline()`](#module-escherlizardsingleoutline)
- [`EscherLizardRepeatAtLocation()`](#module-escherlizardrepeatatlocation)
- [`EscherLizardRepeat()`](#module-escherlizardrepeat)
- [`VoronoiPoints()`](#function-voronoipoints)
- [`NormalizeVector()`](#function-normalizevector)
- [`Vornonoi()`](#module-vornonoi)
- [`HexagonalTesselation()`](#module-hexagonaltesselation)
- [`EscherLizardHexTesselation()`](#module-escherlizardhextesselation)


### Module: EscherLizardSingle()

**Description:** 

Creates a single escher lizard.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the lizard

**Example 1:** 

<img align="left" alt="EscherLizardSingle() Example 1" src="images/tesselations/escherlizardsingle.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardSingle(size=20);

<br clear="all" /><br/>

---

### Module: EscherLizardTrangle()

**Description:** 

Makes the triangle that can be used to fill in the lizard
tesselation in a wider group.  This will not need to be
rotated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size the lizard
`thickness`          | thickness of the walls/edges

**Example 1:** 

<img align="left" alt="EscherLizardTrangle() Example 1" src="images/tesselations/escherlizardtrangle.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardTriangle(size=20, thickness=1);

<br clear="all" /><br/>

---

### Module: EscherLizardSingleOutline()

**Description:** 

Creates a single escher lizard with an outline.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the lizard

**Example 1:** 

<img align="left" alt="EscherLizardSingleOutline() Example 1" src="images/tesselations/escherlizardsingleoutline.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardSingleOutline(size=20, thickness=1);

<br clear="all" /><br/>

---

### Module: EscherLizardRepeatAtLocation()

**Description:** 

Used to create an escher lizard at a specific spot in a grid given an
x and a y location.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`x`                  | the x location to generate at
`y`                  | the y location to generate at
`size`               | the size of the lizard
`thickness`          | the thickness of the lines

**Example 1:** 

<img align="left" alt="EscherLizardRepeatAtLocation() Example 1" src="images/tesselations/escherlizardrepeatatlocation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardRepeatAtLocation(x=0, y=0, size=20, thickness=1);

<br clear="all" /><br/>

---

### Module: EscherLizardRepeat()

**Description:** 

Creates an escher lizard blob that can be repeated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the lizard

**Example 1:** 

<img align="left" alt="EscherLizardRepeat() Example 1" src="images/tesselations/escherlizardrepeat.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardRepeat(rows=4, cols=4, size=20, thickness=1);

<br clear="all" /><br/>

---

### Function: VoronoiPoints()

**Description:** 

Generates a set of Voronoi points to use in the system to make
the nice voronoi pattern.

---

### Function: NormalizeVector()

**Description:** 

Normalizes the vector to a size of 1, but keeps the relative sizes.

---

### Module: Vornonoi()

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

<img align="left" alt="Vornonoi() Example 1" src="images/tesselations/vornonoi.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Voronoi(width=100, length=100, thickness=1.5);

<br clear="all" /><br/>

---

### Module: HexagonalTesselation()

**Description:** 

Make a tessealation around a hex.  It will distort the sides using
the input sets for each side.  Each goes from -0.5 - 0.5 in the x
direction using the set of points to create the line.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`points`             | set of three lines to use as points on the hex.
`radius`             | the radius of the hex.

**Example 1:** 

<img align="left" alt="HexagonalTesselation() Example 1" src="images/tesselations/hexagonaltesselation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    HexagonalTesselation(
      points=[
        [[-0.5, 0], [0, 0.2], [0.5, 0]],
        [[-0.5, 0], [0, -0.2], [0.5, 0]],
        [[-0.5, 0], [0.3, 0.2], [0.5, 0]],
      ]
    );

<br clear="all" /><br/>

---

### Module: EscherLizardHexTesselation()

**Description:** 

A hex tesselation of the esched lizard, this can be rotated and used
to fill in hex spaces when doing tesselations.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`radius`             | the radius of the hex to use

**Example 1:** 

<img align="left" alt="EscherLizardHexTesselation() Example 1" src="images/tesselations/escherlizardhextesselation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardHexTesselation(radius=29);

<br clear="all" /><br/>

---

