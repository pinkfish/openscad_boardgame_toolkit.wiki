# LibFile: hinge\_box.scad

This file has all the modules needed to generate a hinge box.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: Hinges](#section-hinges)
    - [`HingeCone()`](#module-hingecone)
    - [`HingeLine()`](#module-hingeline)
    - [`HingeLineWithSpacingAndNum()`](#module-hingelinewithspacingandnum)
    - [`InsetHinge()`](#module-insethinge)
    - [`MakeBoxWithInsetHinge()`](#module-makeboxwithinsethinge)


## Section: Hinges


### Module: HingeCone()

**Topics:** [Hinges](Topics#hinges)

**Usage:** HingeCone(6, 0.5)


**Description:** 

Makes the hinge cone for use in hinges, this makes a 45 degree cone with an inner/outer that
can be joined with other pieces to make a hinge.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`r`                  | radius of the cone
`offset`             | how far inside the cone to leave space

**Example 1:** 

<img align="left" alt="HingeCone() Example 1" src="images/hinge_box/hingecone.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    HingeCone(6, 0.5);

<br clear="all" /><br/>

---

### Module: HingeLine()

**Topics:** [Hinges](Topics#hinges)

**Description:** 

Makes a hinge setup in a straight line, has pieces that stick out each side wide enough to hook onto
edges within 0.5 of the side.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the line to hinge
`diameter`           | diameter of the hinge itself
`offset`             | how much of a space to leave on the conical holes for the hinge
`spin`               | how much to rotate one of the legs (default 0)

**Example 1:** 

<img align="left" alt="HingeLine() Example 1" src="images/hinge_box/hingeline.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    HingeLine(length = 60, diameter = 6, offset = 0.5);

<br clear="all" /><br/>

---

### Module: HingeLineWithSpacingAndNum()

**Topics:** [Hinges](Topics#hinges)

**Description:** 

Makes a hinge setup in a straight line, has pieces that stick out each side wide enough to hook onto
edges within 0.5 of the side.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`num`                | number of hinge locations
`spacing`            | spacing between hinge spots
`diameter`           | diameter of the hinge itself
`offset`             | how much of a space to leave on the conical holes for the hinge
`spin`               | how much to rotate one of the legs (default 0)

**Example 1:** 

<img align="left" alt="HingeLineWithSpacingAndNum() Example 1" src="images/hinge_box/hingelinewithspacingandnum.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    HingeLineWithSpacingAndNum(num = 10, spacing = 6, diameter = 6, offset = 0.5);

---

### Module: InsetHinge()

**Topics:** [Hinges](Topics#hinges)

**Usage:** InsetHinge(100, 20, 6, 0.5);


**Description:** 

Create a hinge that works and moves in the middle.  Centers the pices back on the line with the
middle being the length/2, width2/2 and the diameter/2, the legs stick down a little to make it
easier to join onto other parts of the system.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the hinge (outside)
`width`              | width of the middle pice (outside)
`diameter`           | diameter of the round piece in the middle.
`offset`             | how much to offset the middle sections, 0.5 is usually good for this

**Example 1:** 

<img align="left" alt="InsetHinge() Example 1" src="images/hinge_box/insethinge.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    InsetHinge(length = 100, width = 20, diameter = 6, offset = 0.5);

---

### Module: MakeBoxWithInsetHinge()

**Topics:** [Hinges](Topics#hinges), [HingeBox](Topics#hingebox)

**Usage:** MakeBoxAndLidWithInsetHinge(100, 50, 20);


**Description:** 

Makes a box with an inset hinge on the side, this is a print in place box with a hinge that will
make lid hinge onto the top, it is the same height on both sides, child 1 is in the base, child 2
is in the lid and child 3+ are lid pieces.  Inside the children of the box you can use the
 $inner_height , $inner_width, $inner_length = length variables to
 deal with the box sizes.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | outside with of the box
`length`             | outside length of the box
`height`             | outside height of the box
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`floor_thickness`    | thickness of the floor (default [default\_floor\_thickness](base_bgtk.scad#constant-default_floor_thickness))
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))

**Example 1:** 

<img align="left" alt="MakeBoxWithInsetHinge() Example 1" src="images/hinge_box/makeboxwithinsethinge.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    MakeBoxAndLidWithInsetHinge(100, 50, 20);

<br clear="all" /><br/>

---

