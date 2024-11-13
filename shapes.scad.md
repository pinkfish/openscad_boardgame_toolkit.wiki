# LibFile: shapes.scad

This file has all the modules needed to make various shapes.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: Shapes](#section-shapes)
    - [`DifferenceWithOffset()`](#module-differencewithoffset)
    - [`Sword2d()`](#module-sword2d)
    - [`Sword2dOutline()`](#module-sword2doutline)
    - [`Crossbow2d()`](#module-crossbow2d)
    - [`Crossbow2dOutline()`](#module-crossbow2doutline)
    - [`Sledgehammer2d()`](#module-sledgehammer2d)
    - [`Sledgehammer2dOutline()`](#module-sledgehammer2doutline)


## Section: Shapes

Shapes to use in boxes and stuff.

### Module: DifferenceWithOffset()

**Description:** 

Helper function that does an offset with the size inside the difference of the object
makes it easier for constructing outlines.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`offset`             | how much of an offset, -ve is inside the shape, +ve is outside the shape.

---

### Module: Sword2d()

**Description:** 

2d shape of a sword.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the sword
`width`              | width of the sword
`blade_width`        | width of the blade (default width / 3)
`hilt_length`        | length of the hilt (default length / 15)
`hilt_pos`           | position on the blade where the hilt starts (default length / 7)
`blade_rounding`     | how much rounding on the end of the blade (default 1)
`hilt_rounding`      | how much rounding on the hilt (default 1)

**Example 1:** 

<img align="left" alt="Sword2d() Example 1" src="images/shapes/sword2d.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Sword2d(100, 20);

<br clear="all" /><br/>

---

### Module: Sword2dOutline()

**Description:** 

2d outline of a sword.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the sword
`width`              | width of the sword
`blade_width`        | width of the blade (default width / 3)
`hilt_length`        | length of the hilt (default length / 15)
`hilt_pos`           | position on the blade where the hilt starts (default length / 7)
`blade_rounding`     | how much rounding on the end of the blade (default 1)
`hilt_rounding`      | how much rounding on the hilt (default 1)
`line_width`         | how wide the line is (default 1)

**Example 1:** 

<img align="left" alt="Sword2dOutline() Example 1" src="images/shapes/sword2doutline.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Sword2dOutline(100, 20);

<br clear="all" /><br/>

---

### Module: Crossbow2d()

**Description:** 

A 2d crossbow shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the cross bpw.
`width`              | width of the cross bow
`handle_width`       | width of the handle bit (default width/8)
`bow_width`          | width of the bow section of the bow (default width/4)
`outer_circle`       | how big of a circle with the crossbow to draw (default width*2)

**Example 1:** 

<img align="left" alt="Crossbow2d() Example 1" src="images/shapes/crossbow2d.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Crossbow2d(70, 50);

<br clear="all" /><br/>

---

### Module: Crossbow2dOutline()

**Description:** 

An outline of a 2d crossbow shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the cross bpw.
`width`              | width of the cross bow
`handle_width`       | width of the handle bit (default width/8)
`bow_width`          | width of the bow section of the bow (default width/4)
`outer_circle`       | how big of a circle with the crossbow to draw (default width*2)
`line_width`         | width of the line to display (default 1)

**Example 1:** 

<img align="left" alt="Crossbow2dOutline() Example 1" src="images/shapes/crossbow2doutline.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Crossbow2dOutline(70, 50);

<br clear="all" /><br/>

---

### Module: Sledgehammer2d()

**Description:** 

An outline of a 2d crossbow shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the cross bpw.
`width`              | width of the cross bow
`handle_width`       | width of the handle bit (default width/4)
`head_lenght`        | length of the head (default length/3.5)
`rounding_head`      | rounding amoubnt on the head (default 2)
`rounding_handle`    | rounding amount on the handle (default 1)

**Example 1:** 

<img align="left" alt="Sledgehammer2d() Example 1" src="images/shapes/sledgehammer2d.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Sledgehammer2d(70, 50);

<br clear="all" /><br/>

---

### Module: Sledgehammer2dOutline()

**Description:** 

An outline of a 2d crossbow shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the cross bpw.
`width`              | width of the cross bow
`handle_width`       | width of the handle bit (default width/4)
`head_lenght`        | length of the head (default length/3.5)
`rounding_head`      | rounding amoubnt on the head (default 2)
`rounding_handle`    | rounding amount on the handle (default 1)
`line_width`         | width of the lione (default 1)
`strap_width`        | width of the strap outline(default line_width*4)

**Example 1:** 

<img align="left" alt="Sledgehammer2dOutline() Example 1" src="images/shapes/sledgehammer2doutline.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Sledgehammer2dOutline(70, 50);

<br clear="all" /><br/>

---

