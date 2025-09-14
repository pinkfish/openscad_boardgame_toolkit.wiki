# LibFile: penrose\_tilings.scad

This file has all the modules needed to make a penrose tesslation.

## File Contents

- [`PenroseTriangles()`](#function-penrosetriangles)
- [`PenroseTrianglesDivision()`](#function-penrosetrianglesdivision)
- [`r2d()`](#function-r2d)
- [`PenroseTiling()`](#module-penrosetiling)


### Function: PenroseTriangles()

**Description:** 

Subdivides the triangles to the correct size.

---

### Function: PenroseTrianglesDivision()

**Description:** 

Recursively call the triangles function to subdivide.

---

### Function: r2d()

**Description:** 

Convert radians to degrees.

---

### Module: PenroseTiling()

**Description:** 

This makes a penrose tiling based on the nice layout with a different
type of spaces.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | the width of the tiling space
`divisions`          | the number of recursive divisions
`thickness`          | the thickness of the stoke to use
`base`               | the base divisions of the circle

**Example 1:** 

<img align="left" alt="PenroseTiling() Example 1" src="images/penrose_tiling/penrosetiling.png" width="320" height="240">

    PenroseTilding(100, divisions=5, thickness=1, base=5);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="PenroseTiling() Example 2" src="images/penrose_tiling/penrosetiling_2.png" width="320" height="240">

    PenroseTilding(100, divisions=5, thickness=1, base=7);

<br clear="all" /><br/>

---

