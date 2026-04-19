# LibFile: shapes3d.scad

This file has all the modules needed to make various 3d shapes.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: Shapes3d](#section-shapes3d)
    - [`Dodecahedron()`](#module-dodecahedron)
    - [`Tetrahedron()`](#module-tetrahedron)
    - [`Octahedron()`](#module-octahedron)
    - [`Icosahedron()`](#module-icosahedron)
    - [`Trapezohedron()`](#module-trapezohedron)


## Section: Shapes3d

3d shapes to use in boxes and stuff.

### Module: Dodecahedron()

**Topics:** [Dice](Topics#dice)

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

### Module: Tetrahedron()

**Topics:** [Dice](Topics#dice)

**Description:** 

Makes a nice d4 shape for use in games.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the diameter of the dice, it fits inside this sphere.

**Example 1:** 

<img align="left" alt="Tetrahedron() Example 1" src="images/shapes3d/tetrahedron.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Tetrahedron(10);

<br clear="all" /><br/>

---

### Module: Octahedron()

**Topics:** [Dice](Topics#dice)

**Description:** 

Makes a nice d8 shape for use in games.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the diameter of the dice, it fits inside this sphere.

**Example 1:** 

<img align="left" alt="Octahedron() Example 1" src="images/shapes3d/octahedron.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Octahedron(10);

<br clear="all" /><br/>

---

### Module: Icosahedron()

**Topics:** [Dice](Topics#dice)

**Description:** 

Makes a nice d20 shape for use in games.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the diameter of the dice, it fits inside this sphere.

**Example 1:** 

<img align="left" alt="Icosahedron() Example 1" src="images/shapes3d/icosahedron.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Icosahedron(10);

<br clear="all" /><br/>

---

### Module: Trapezohedron()

**Topics:** [Dice](Topics#dice)

**Description:** 

Makes a nice d10 shape for use in games.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the diameter of the dice, it fits inside this sphere.
`length_mod`         | modification to the length of the trapezohedron (default 0).

**Example 1:** 

<img align="left" alt="Trapezohedron() Example 1" src="images/shapes3d/trapezohedron.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Trapezohedron(10);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="Trapezohedron() Example 2" src="images/shapes3d/trapezohedron_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    Trapezohedron(20)
    {
       down(.3) linear_extrude(height = 1) text(str($faceindex), halign = "center", valign = "center", size = 5);
    }

---

