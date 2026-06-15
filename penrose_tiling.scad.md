# LibFile: penrose\_tilings.scad

This file has all the modules needed to make a penrose tesslation.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`PenroseTriangles()`](#function-penrosetriangles)
- [`PenroseTrianglesDivision()`](#function-penrosetrianglesdivision)
- [`r2d()`](#function-r2d)
- [`PenroseTiling()`](#functionmodule-penrosetiling)


### Function: PenroseTriangles()

**Description:** 

Subdivides the triangles to the correct size.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`triangles`          | a list of triangle definitions to subdivide.

---

### Function: PenroseTrianglesDivision()

**Description:** 

Recursively call the triangles function to subdivide.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`triangles`          | the initial list of triangles.
`division`           | the number of recursive subdivisions to perform.

---

### Function: r2d()

**Description:** 

Convert radians to degrees.

---

### Function/Module: PenroseTiling()

**Description:** 

This makes a penrose tiling based on the nice layout with a different
type of spaces.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | the width of the tiling space
`divisions`          | the number of recursive divisions (default 7)
`thickness`          | the thickness of the stroke to use (default 1)
`base`               | the base divisions of the circle (default 5)

**Example 1:** 

<img align="left" alt="PenroseTiling() Example 1" src="images/penrose_tiling/penrosetiling.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    PenroseTiling(100, divisions=5, thickness=1, base=5);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="PenroseTiling() Example 2" src="images/penrose_tiling/penrosetiling_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    PenroseTiling(100, divisions=5, thickness=1, base=7);

<br clear="all" /><br/>

---

