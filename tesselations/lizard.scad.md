# LibFile: lizard.scad

This file has all the modules needed to make lizard tesselations.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`LizardSingle()`](#module-lizardsingle)
- [`LizardTriangle()`](#functionmodule-lizardtriangle)
- [`HexagonalTesselationTriangle()`](#functionmodule-hexagonaltesselationtriangle)
- [`LizardSingleOutline()`](#module-lizardsingleoutline)
- [`LizardRepeatAtLocation()`](#functionmodule-lizardrepeatatlocation)
- [`LizardRepeat()`](#module-lizardrepeat)
- [`LizardHexTesselation()`](#functionmodule-lizardhextesselation)


### Module: LizardSingle()

**Description:** 

Creates a single  lizard.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the lizard

**Example 1:** 

<img align="left" alt="LizardSingle() Example 1" src="images/lizard/lizardsingle.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardSingle(size=20);

<br clear="all" /><br/>

---

### Function/Module: LizardTriangle()

**Description:** 

Makes the triangle that can be used to fill in the  lizard
tesselation in a wider group.  This will not need to be
rotated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size the hex
`outer_offset`       | how much padding on the outside

**Example 1:** 

<img align="left" alt="LizardTriangle() Example 1" src="images/lizard/lizardtriangle.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardTriangle(size=20, thickness=2);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="LizardTriangle() Example 2" src="images/lizard/lizardtriangle_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardTriangle(size=20, thickness=2, outer_offset=0.1);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="LizardTriangle() Example 3" src="images/lizard/lizardtriangle_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardTriangle(size=20);

<br clear="all" /><br/>

---

### Function/Module: HexagonalTesselationTriangle()

**Description:** 

Makes the triangle that can be used to fill in the hexagonal
rotated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size the hex
`pts`                | points to use (only in function)

**Example 1:** 

<img align="left" alt="HexagonalTesselationTriangle() Example 1" src="images/lizard/hexagonaltesselationtriangle.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    HexagonalTesselationTriangle(size=20)
       LizardHexTesselation(radius=10, thickness=1);

<br clear="all" /><br/>

---

### Module: LizardSingleOutline()

**Description:** 

Creates a single  lizard with an outline.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the lizard
`thickness`          | the thickness to use

**Example 1:** 

<img align="left" alt="LizardSingleOutline() Example 1" src="images/lizard/lizardsingleoutline.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardSingleOutline(size=20, thickness=1);

<br clear="all" /><br/>

---

### Function/Module: LizardRepeatAtLocation()

**Description:** 

Used to create an  lizard at a specific spot in a grid given an
x and a y location.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`x`                  | the x location to generate at
`y`                  | the y location to generate at
`size`               | the size of the lizard
`thickness`          | the thickness of the lines
`outer_offset`       | extra space to put around the shape.

**Example 1:** 

<img align="left" alt="LizardRepeatAtLocation() Example 1" src="images/lizard/lizardrepeatatlocation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardRepeatAtLocation(x=0, y=0, size=20, thickness=1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="LizardRepeatAtLocation() Example 2" src="images/lizard/lizardrepeatatlocation_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LizardRepeatAtLocation(x=0, y=0, size=20, thickness=1, outer_offset=0.1);

**Example 3:** 

<img align="left" alt="LizardRepeatAtLocation() Example 3" src="images/lizard/lizardrepeatatlocation_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    region(LizardRepeatAtLocation(x=0, y=0, size=20, thickness=1));

---

### Module: LizardRepeat()

**Description:** 

Creates an  lizard blob that can be repeated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`rows`               | number of rows to generate
`cols`               | number of columns to generate
`size`               | the size of the lizard
`thickness`          | the thickness of the lines
`outer_offset`       | offset for the outer edge

**Example 1:** 

<img align="left" alt="LizardRepeat() Example 1" src="images/lizard/lizardrepeat.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardRepeat(rows=4, cols=4, size=20, thickness=1);

<br clear="all" /><br/>

---

### Function/Module: LizardHexTesselation()

**Description:** 

A hex tesselation of the esched lizard, this can be rotated and used
to fill in hex spaces when doing tesselations.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`thickness`          | thickness of the lines
`outer_offset`       | extra space to put around the shape
`radius`             | the radius of the hex to use

**Example 1:** 

<img align="left" alt="LizardHexTesselation() Example 1" src="images/lizard/lizardhextesselation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardHexTesselation(radius=29);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="LizardHexTesselation() Example 2" src="images/lizard/lizardhextesselation_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(LizardHexTesselation(radius=29));

<br clear="all" /><br/>

---

