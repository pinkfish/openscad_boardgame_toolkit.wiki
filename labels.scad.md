# LibFile: labels.scad

This file has all the shared label pieces for the system.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: Labels](#section-labels)
    - [`IsLabelRotated()`](#function-islabelrotated)
    - [`MakeStripedGrid()`](#module-makestripedgrid)
    - [`Make3dStripedGrid()`](#module-make3dstripedgrid)
    - [`MakeMainLidLabelSolid()`](#module-makemainlidlabelsolid)
    - [`MakeMainLidLabelStriped()`](#module-makemainlidlabelstriped)
    - [`MakeFramedLidLabel()`](#module-makeframedlidlabel)
    - [`MakeFramelessLidLabel()`](#module-makeframelesslidlabel)


## Section: Labels

Building blocks for making labels.

### Function: IsLabelRotated()

**Description:** 

If the label is rotated or not.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`label_type`         | the type of label to check.

---

### Module: MakeStripedGrid()

**Topics:** [Label](Topics#label)

**Usage:** 

- MakeStripedGrid(20,50);

**Description:** 

Creates a background striped grid, this is used in the label space generation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the grid space
`length`             | length of the grid space
`bar_width`          | width of the bars (default 1)

**Example 1:** 

<img align="left" alt="MakeStripedGrid() Example 1" src="images/labels/makestripedgrid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    MakeStripedGrid(20, 50);

<br clear="all" /><br/>

---

### Module: Make3dStripedGrid()

**Topics:** [Label](Topics#label)

**Usage:** 

- Make3dStripedGrid(20,50);

**Description:** 

Creates a background striped grid, this is used in the label space generation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the grid space
`length`             | length of the grid space
`bar_width_top`      | width of the bars (default 1)
`bar_width_bottom`   | height of the bar (default bar_width_top)

**Example 1:** 

<img align="left" alt="Make3dStripedGrid() Example 1" src="images/labels/make3dstripedgrid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Make3dStripedGrid(width = 20, length = 50, height = 1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="Make3dStripedGrid() Example 2" src="images/labels/make3dstripedgrid_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    Make3dStripedGrid(width = 20, length = 50, height = 0.2, bar_width_bottom = 1);

---

### Module: MakeMainLidLabelSolid()

**Topics:** [Label](Topics#label)

**Usage:** 

- MakeMainLidLabelSolid(20, 80, 2, label="Australia", border = 2, offset = 4);

**Description:** 

Makes a label inside a solid background to use in the lid.  It makes a label with a border and a stripped
or solid grid in the background to keep the label in place.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the label section
`length`             | length of the label section
`lid_thickness`      | height of the lid/label
`label`              | the text of the label
`border`             | how wide the border is around the label (default 2)
`offset`             | how far in from the sides the text should be (default 4)
`font`               | the font to use for the text (default [default\_label\_font](base_bgtk.scad#constant-default_label_font))
`radius`             | the radius of the corners on the label section (default 5)
`full_height`        | full height of the lid (default false)
`label_colour`       | the label colour to use (default [default\_label\_colour](base_bgtk.scad#constant-default_label_colour))
`solid_background`   | if the background should be solid (default false)
`label_background_colour` | the colour to use for the label background (default [default\_label\_background\_colour](base_bgtk.scad#constant-default_label_background_colour))

**Example 1:** 

<img align="left" alt="MakeMainLidLabelSolid() Example 1" src="images/labels/makemainlidlabelsolid.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeMainLidLabelSolid(width = 20, length = 80, lid_thickness = 2, label = "Australia");

**Example 2:** 

<img align="left" alt="MakeMainLidLabelSolid() Example 2" src="images/labels/makemainlidlabelsolid_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeMainLidLabelSolid(width = 20, length = 80, lid_thickness = 2, label = "Australia",
    full_height = true);

**Example 3:** 

<img align="left" alt="MakeMainLidLabelSolid() Example 3" src="images/labels/makemainlidlabelsolid_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeMainLidLabelSolid(width = 20, length = 80, lid_thickness = 2,label = "Australia",
    full_height = true, label_colour = "blue");

---

### Module: MakeMainLidLabelStriped()

**Topics:** [Label](Topics#label)

**Usage:** 

- MakeMainLidLabelStriped(20, 80, 2, label="Australia", border = 2, offset = 4);

**Description:** 

Makes a label inside a striped grid to use in the lid.  It makes a label with a border and a stripped
or solid grid in the background to keep the label in place.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the label section
`length`             | length of the label section
`lid_thickness`      | height of the lid/label
`label`              | the text of the label
`border`             | how wide the border is around the label (default 2)
`offset`             | how far in from the sides the text should be (default 4)
`font`               | the font to use for the text (default [default\_label\_font](base_bgtk.scad#constant-default_label_font))
`radius`             | the radius of the corners on the label section (default 5)
`full_height`        | full height of the lid (default false)
`label_colour`       | the label colour to use (default [default\_label\_colour](base_bgtk.scad#constant-default_label_colour))
`solid_background`   | if the background should be solid (default false)
`label_background_colour` | the colour to use for the label background (default [default\_label\_background\_colour](base_bgtk.scad#constant-default_label_background_colour))

**Example 1:** 

<img align="left" alt="MakeMainLidLabelStriped() Example 1" src="images/labels/makemainlidlabelstriped.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeMainLidLabelStriped(width = 20, length = 80, lid_thickness = 2, label = "Australia");

**Example 2:** 

<img align="left" alt="MakeMainLidLabelStriped() Example 2" src="images/labels/makemainlidlabelstriped_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeMainLidLabelStriped(width = 20, length = 80, lid_thickness = 2, label = "Australia",
    full_height = true);

**Example 3:** 

<img align="left" alt="MakeMainLidLabelStriped() Example 3" src="images/labels/makemainlidlabelstriped_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeMainLidLabelStriped(width = 20, length = 80, lid_thickness = 2,label = "Australia",
    full_height = true, label_colour = "blue");

---

### Module: MakeFramedLidLabel()

**Topics:** [Label](Topics#label)

**Usage:** 

- MakeMainLiMakeFramedLidLabelLabel(20, 80, 2, label="Australia", border = 2, offset = 4);

**Description:** 

Makes a label inside a solid or striped grid to use in the lid.  It makes a label with a border and a stripped
or solid grid in the background to keep the label in place.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the label section
`length`             | length of the label section
`lid_thickness`      | height of the lid/label
`label`              | the text of the label
`text_scale`         | the scale of the font to use (default 1.0)
`border`             | how wide the border is around the label (default 2)
`offset`             | how far in from the sides the text should be (default 4)
`font`               | the font to use for the text (default [default\_label\_font](base_bgtk.scad#constant-default_label_font))
`radius`             | the radius of the corners on the label section (default 5)
`full_height`        | full height of the lid (default false)
`label_colour`       | the label colour to use (default [default\_label\_colour](base_bgtk.scad#constant-default_label_colour))
`solid_background`   | if the background should be solid (default false)
`label_background_colour` | the colour to use for the label background (default [default\_label\_background\_colour](base_bgtk.scad#constant-default_label_background_colour))
`finger_holes`       | put in finger holes around the label {{default true}}

**Example 1:** 

<img align="left" alt="MakeFramedLidLabel() Example 1" src="images/labels/makeframedlidlabel.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeFramedLidLabel(width = 20, length = 80, lid_thickness = 2, label = "Australia");

**Example 2:** 

<img align="left" alt="MakeFramedLidLabel() Example 2" src="images/labels/makeframedlidlabel_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeFramedLidLabel(width = 20, length = 80, lid_thickness = 2, label = "Australia",
    full_height = true);

**Example 3:** 

<img align="left" alt="MakeFramedLidLabel() Example 3" src="images/labels/makeframedlidlabel_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeFramedLidLabel(width = 20, length = 80, lid_thickness = 2,label = "Australia",
    full_height = true, label_colour = "blue");

---

### Module: MakeFramelessLidLabel()

**Topics:** [Label](Topics#label)

**Usage:** 

- MakeFramelessLidLabel(20, 80, 2, "Australia");

**Description:** 

Makes a label with just the text and no frame.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the box without the walls
`length`             | length of the box without the walls
`lid_thickness`      | height of the lid/label
`label`              | the text of the label
`text_scale`         | the scale of the font to use
`font`               | the font to use for the text (default [default\_label\_font](base_bgtk.scad#constant-default_label_font))
`label_colour`       | the label colour to use (default [default\_label\_colour](base_bgtk.scad#constant-default_label_colour))
`solid_background`   | if the background should be solid (default false)
`label_background_colour` | the colour to use for the label background (default [default\_label\_background\_colour](base_bgtk.scad#constant-default_label_background_colour))

**Example 1:** 

<img align="left" alt="MakeFramelessLidLabel() Example 1" src="images/labels/makeframelesslidlabel.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeFramelessLidLabel(width = 40, length = 80, lid_thickness = 2, label = "Australia",
       label_type = LABEL_TYPE_FRAMELESS);

**Example 2:** 

<img align="left" alt="MakeFramelessLidLabel() Example 2" src="images/labels/makeframelesslidlabel_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeFramelessLidLabel(width = 40, length = 80, lid_thickness = 2, label = "Australia",
       label_colour = "blue", label_type = LABEL_TYPE_ANGLE);

---

