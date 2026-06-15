# LibFile: quad\_tesselations.scad

This file has all the modules needed to make a variety of tesselations.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`QuadrilateralCoords()`](#function-quadrilateralcoords)
- [`TesselationSideLine()`](#function-tesselationsideline)
- [`TesselationFromQuadradicPoints()`](#function-tesselationfromquadradicpoints)


### Function: QuadrilateralCoords()

**Description:** 

Computes the four 2-D vertices [P0, P1, P2, P3] of a quadrilateral given
its four interior angles and the length of one side.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`angles`             | Four interior angles [a0, a1, a2, a3] in degrees, one per
`vertex.  Must sum to 360.`
`side`               | Length of side P0→P1.
`side_ratio`         | Ratio of side P1→P2 to side P0→P1.  Adjusting this parameter
`slides through the family of valid quadrilaterals that share`
`the same four angles.  Default: 1 (equal adjacent sides).`

**Example 1:** 

    include <boardgame_toolkit.scad>
    polygon(QuadrilateralCoords(angles=[90, 90, 90, 90], side=20));

<br clear="all" /><br/>

**Example 2:** 

    include <boardgame_toolkit.scad>
    polygon(QuadrilateralCoords(angles=[70, 110, 70, 110], side=20));

<br clear="all" /><br/>

**Example 3:** 

    include <boardgame_toolkit.scad>
    polygon(QuadrilateralCoords(angles=[60, 120, 60, 120], side=20, side_ratio=1.5));

<br clear="all" /><br/>

---

### Function: TesselationSideLine()

**Description:** 

Do the tesselation from a side line.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`path`               | the path to point the side on
`side`               | the pattern to do with the side

---

### Function: TesselationFromQuadradicPoints()

**Description:** 

Make a nice tesselation from a set of points and sides.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`points`             | the quad points
`side1`              | the line for the one side, [-0.5, x] - [0.5, x]
`side2`              | the line for the one side, [-0.5, x] - [0.5, x]
`side3`              | the line for the one side, [-0.5, x] - [0.5, x]
`side4`              | the line for the one side, [-0.5, x] - [0.5, x]

---

