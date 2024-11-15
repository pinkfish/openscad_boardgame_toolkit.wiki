# LibFile: shapes3d.scad

This file has all the modules needed to make various 3d shapes.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: Shapes3d](#section-shapes3d)
    - [`Dodecahedron()`](#module-dodecahedron)


## Section: Shapes3d

3d shapes to use in boxes and stuff.

### Module: Dodecahedron()

**Description:** 

Creates a 12 sided dice/shape for use in things.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the width of the do-decahedron

**Example 1:** 

<img align="left" alt="Dodecahedron() Example 1" src="images/shapes3d/dodecahedron.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Dodecahedron(20);

<br clear="all" /><br/>

---

