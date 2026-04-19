# LibFile: lids\_base.scad

This file has all the shared lid pieces for making lids.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: Lid](#section-lid)
    - [`default_lid_shape_width`](#constant-default_lid_shape_width)
    - [`default_lid_layout_width`](#constant-default_lid_layout_width)
    - [`default_lid_aspect_ratio`](#constant-default_lid_aspect_ratio)
    - [`default_lid_shape_thickness`](#constant-default_lid_shape_thickness)
    - [`default_lid_shape_rounding`](#constant-default_lid_shape_rounding)
    - [`default_lid_shape_type`](#constant-default_lid_shape_type)
    - [`default_lid_supershape_m1`](#constant-default_lid_supershape_m1)
    - [`default_lid_supershape_m2`](#constant-default_lid_supershape_m2)
    - [`default_lid_supershape_n1`](#constant-default_lid_supershape_n1)
    - [`default_lid_supershape_n2`](#constant-default_lid_supershape_n2)
    - [`default_lid_supershape_n3`](#constant-default_lid_supershape_n3)
    - [`default_lid_supershape_a`](#constant-default_lid_supershape_a)
    - [`default_lid_supershape_b`](#constant-default_lid_supershape_b)
    - [`default_lid_catch_type`](#constant-default_lid_catch_type)
    - [`IsDenseShapeType()`](#function-isdenseshapetype)
    - [`DenseShapeEdges()`](#function-denseshapeedges)
    - [`LidMeshDense()`](#module-lidmeshdense)
    - [`LidMeshHex()`](#module-lidmeshhex)
    - [`LidMeshRepeating()`](#module-lidmeshrepeating)
    - [`LidMeshBasic()`](#module-lidmeshbasic)
    - [`internal_build_lid()`](#module-internal_build_lid)
    - [`SlidingLidFingernail()`](#module-slidinglidfingernail)
    - [`MakeLidTab()`](#module-makelidtab)
    - [`MakeTabs()`](#module-maketabs)
    - [`MakeLidLabel()`](#module-makelidlabel)


## Section: Lid

Building blocks for making various kinds of lids and labels.

### Constant: default\_lid\_shape\_width

**Description:** 

Set this at the top of the file to change the default shape width of the box lid.

---

### Constant: default\_lid\_layout\_width

**Description:** 

Set this at the top of the file to change the default layout width of the box lid.

---

### Constant: default\_lid\_aspect\_ratio

**Description:** 

Set this at the top of the file to change the default aspect ratio of the box lid.

---

### Constant: default\_lid\_shape\_thickness

**Description:** 

Set this at the top of the file to change the default shape_thickness of the box lid.

---

### Constant: default\_lid\_shape\_rounding

**Description:** 

Set this at the top of the file to change the default rounding of the box lid.

---

### Constant: default\_lid\_shape\_type

**Description:** 

Set this at the top of the file to change the default shape type of the box lid.

---

### Constant: default\_lid\_supershape\_m1

**Description:** 

Set this at the top of the file to change the default supershape m1 element

---

### Constant: default\_lid\_supershape\_m2

**Description:** 

Set this at the top of the file to change the default supershape m]2 element

---

### Constant: default\_lid\_supershape\_n1

**Description:** 

Set this at the top of the file to change the default supershape n1 element

---

### Constant: default\_lid\_supershape\_n2

**Description:** 

Set this at the top of the file to change the default supershape n2 element

---

### Constant: default\_lid\_supershape\_n3

**Description:** 

Set this at the top of the file to change the default supershape n3 element

---

### Constant: default\_lid\_supershape\_a

**Description:** 

Set this at the top of the file to change the default supershape a element

---

### Constant: default\_lid\_supershape\_b

**Description:** 

Set this at the top of the file to change the default supershape b element

---

### Constant: default\_lid\_catch\_type

**Description:** 

The default type of catch to use on boxes that support catches.

---

### Function: IsDenseShapeType()

**Description:** 

If the shape type is dense or not.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`shape_type`         | the shape_type to check

---

### Function: DenseShapeEdges()

**Description:** 

The number of edges on the dense shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`shape_type`         | the shape_type to check

---

### Module: LidMeshDense()

**Topics:** [PatternFill](Topics#patternfill)

**Usage:** 

- LidMeshDense(path=square([100,50]), lid_thickness = 3, boundary = 10, radius = 5, shape_edges = 6);

**Description:** 

Make a hex mesh for the lid.  This makes a nice pattern for use on the lids.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`path`               | the path for the mesh section
`lid_thickness`      | how high the lid is
`boundary`           | how wide of a boundary edge to put on the side of the lid
`radius`             | the radius of the polygon to create
`shape_edges`        | the number of edges on the dense shape (default 6)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`inner_control`      | if the polygon lays itself out by using $polygonX and $polygonY (default false)

**Example 1:** 

<img align="left" alt="LidMeshDense() Example 1" src="images/lids_base/lidmeshdense.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshDense(path=square([100,50]), lid_thickness = 3, boundary = 10, radius = 10, shape_edges = 6) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DENSE_HEX,  shape_width = $layout_width));
    }

**Example 2:** 

<img align="left" alt="LidMeshDense() Example 2" src="images/lids_base/lidmeshdense_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshDense(path=square([100,50]), lid_thickness = 3, boundary = 10, radius = 10, shape_edges = 3) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DENSE_TRIANGLE,  shape_width = $layout_width));
    }

---

### Module: LidMeshHex()

**Topics:** [PatternFill](Topics#patternfill)

**Usage:** 

- LidMeshHex(size = [70, 50], lid_thickness = 3, boundary = 10, radius = 5);

**Description:** 

Make a hex mesh for the lid.  This makes a nice pattern for use on the lids.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | [x,y] size  of the mesh section
`lid_thickness`      | how high the lid is
`boundary`           | how wide of a boundary edge to put on the side of the lid
`radius`             | the radius of the polygon to create
`shape_thickness`    | how thick to generate the gaps between the hexes
`inner_control`      | if the polygon lays itself out by using $polygonX and $polygonY (default false)

**Example 1:** 

<img align="left" alt="LidMeshHex() Example 1" src="images/lids_base/lidmeshhex.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshHex(size = [100, 50], lid_thickness = 3, boundary = 10, radius = 10);

---

### Module: LidMeshRepeating()

**Topics:** [PatternFill](Topics#patternfill)

**Usage:** 

- LidMeshRepeating(square([50,20]), 3, 5, 10);

**Description:** 

Make a mesh for the lid with a repeating shape.  It uses the children of this to repeat the shape.
Sets $layout_width as the layout width

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`path`               | the size of the layout grid [x,y]
`lid_thickness`      | how high the lid is
`boundary`           | how wide of a boundary edge to put on the side of the lid
`layout_width`       | the width to use between each shape.
`aspect_ratio`       | the aspect ratio (multiple by dy) (default 1.0)
`shape_edges`        | the number of edges on the shape (default 4)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`inner_control`      | if the polygon lays itself out by using $polygonX and $polygonY (default false)

**Example 1:** 

<img align="left" alt="LidMeshRepeating() Example 1" src="images/lids_base/lidmeshrepeating.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshRepeating(path=square([50,50]), lid_thickness = 3, boundary = 5, layout_width = 10)
       difference() {
         circle(r = 7);
         circle(r = 6);
       }

**Example 2:** 

<img align="left" alt="LidMeshRepeating() Example 2" src="images/lids_base/lidmeshrepeating_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshRepeating(path=square([50,50]), lid_thickness = 3, boundary = 5, layout_width = 10, inner_control = 2)
       Voronoi(width = 50, length = 50, thickness = 2, cellsize = 10);

---

### Module: LidMeshBasic()

**Topics:** [PatternFill](Topics#patternfill)

**Description:** 

Creates a lid mesh with a set of known shapes.  The width is the width of the shape
for layout purposes and the shape_width is the width for generation purposes.  The layout
width and shape width default to being the same for dense layouts, and overlapping for
non-dense layouts.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | [x,y] width of the mesh section
`lid_thickness`      | how high the lid is
`boundary`           | how wide of a boundary edge to put on the side of the lid
`layout_width`       | the width to use between each shape.
`path`               | the path for the mesh section
`aspect_ratio`       | the aspect ratio (multiple by dy) (default 1.0)
`dense`              | if the layout is dense (default false)
`dense_shape_edges`  | number of edges on the dense shape
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`inner_control`      | if the polygon lays itself out by using $polygonX and $polygonY (default false)

**Example 1:** 

<img align="left" alt="LidMeshBasic() Example 1" src="images/lids_base/lidmeshbasic.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10, dense = true) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DENSE_HEX, shape_thickness = 2, shape_width = $layout_width));
    }

**Example 2:** 

<img align="left" alt="LidMeshBasic() Example 2" src="images/lids_base/lidmeshbasic_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [70, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DENSE_HEX, shape_thickness = 1, shape_width = 14));
    }

**Example 3:** 

<img align="left" alt="LidMeshBasic() Example 3" src="images/lids_base/lidmeshbasic_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [70, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DENSE_HEX, shape_thickness = 1, shape_width = 11));
    }

**Example 4:** 

<img align="left" alt="LidMeshBasic() Example 4" src="images/lids_base/lidmeshbasic_4.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DENSE_TRIANGLE, shape_thickness = 2, shape_width = $layout_width));
    }

**Example 5:** 

<img align="left" alt="LidMeshBasic() Example 5" src="images/lids_base/lidmeshbasic_5.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_CIRCLE, shape_thickness = 2, shape_width = 14));
    }

**Example 6:** 

<img align="left" alt="LidMeshBasic() Example 6" src="images/lids_base/lidmeshbasic_6.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_TRIANGLE, shape_thickness = 2, shape_width = $layout_width));
    }

**Example 7:** 

<img align="left" alt="LidMeshBasic() Example 7" src="images/lids_base/lidmeshbasic_7.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_HEX, shape_thickness = 1, shape_width = 14));
    }

**Example 8:** 

<img align="left" alt="LidMeshBasic() Example 8" src="images/lids_base/lidmeshbasic_8.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_OCTOGON, shape_thickness = 1, shape_width = 16));
    }

**Example 9:** 

<img align="left" alt="LidMeshBasic() Example 9" src="images/lids_base/lidmeshbasic_9.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_OCTOGON, shape_thickness = 1, shape_width = 13, shape_aspect_ratio=1.25));
    }

**Example 10:** 

<img align="left" alt="LidMeshBasic() Example 10" src="images/lids_base/lidmeshbasic_10.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_OCTOGON, shape_thickness = 1, shape_width = 10.5, shape_aspect_ratio=1));
    }

**Example 11:** 

<img align="left" alt="LidMeshBasic() Example 11" src="images/lids_base/lidmeshbasic_11.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_SQUARE, shape_thickness = 2, shape_width = 11));
    }

**Example 12:** 

<img align="left" alt="LidMeshBasic() Example 12" src="images/lids_base/lidmeshbasic_12.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    default_lid_shape_rounding = 3;
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_SQUARE, shape_thickness = 2, shape_width = 11));
    }

**Example 13:** 

<img align="left" alt="LidMeshBasic() Example 13" src="images/lids_base/lidmeshbasic_13.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_CLOUD, shape_thickness = 2, shape_width = $layout_width+1));
    }

**Example 14:** 

<img align="left" alt="LidMeshBasic() Example 14" src="images/lids_base/lidmeshbasic_14.png" width="480" height="360">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_SUPERSHAPE, shape_thickness = 2));
    }

**Example 15:** 

<img align="left" alt="LidMeshBasic() Example 15" src="images/lids_base/lidmeshbasic_15.png" width="640" height="480">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LidMeshBasic(size = [100, 50], lid_thickness = 2, boundary = 10, layout_width = 10) {
       ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_SUPERSHAPE, shape_thickness = 2, supershape_m1 = 12, supershape_m2 = 12,
        supershape_n1 = 1, supershape_b = 1.5, shape_width = 15));
    }

---

### Module: internal\_build\_lid()

**Topics:** [PatternFill](Topics#patternfill)

**Description:** 

Used to build lids internally.  Does a mapping of all children to carve
out holes in all of them so they match nicely in the object.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`lid_thickness`      | thickness of the lid
`size_spacing`       | spacing between pieces

---

### Module: SlidingLidFingernail()

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Usage:** 

- SlidingLidFingernail(radius = 10, lid_thickness = 3);

**Description:** 

Creates a fingernail section for moving a sliding lid.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`radius`             | radius of the circle the gap is in
`lid_thickness`      | height of the lid
`finger_gap`         | the space to make for a finger gap (default = 1.5)
`sphere`             | the size of the sphere for the inset (default 12)
`finger_length`      | the length of the finger section (default = 15)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))

**Example 1:** 

<img align="left" alt="SlidingLidFingernail() Example 1" src="images/lids_base/slidinglidfingernail.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    SlidingLidFingernail(3);

<br clear="all" /><br/>

---

### Module: MakeLidTab()

**Topics:** [TabbedBox](Topics#tabbedbox), [TabbedLid](Topics#tabbedlid)

**Usage:** 

- MakeLidTab(5, 10, 2);

**Description:** 

Makes a lid tab, a single lid lab, to use for boxes.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | the length of the tab
`height`             | the height of the tab
`lid_thickness`      | the height of the lid (defaults to [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`prism_width`        | the width of the prism (defaults to 0.75)
`wall_thickness`     | the thickness of the walls (default 2)

**Example 1:** 

<img align="left" alt="MakeLidTab() Example 1" src="images/lids_base/makelidtab.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeLidTab(length = 5, height = 10, lid_thickness = 2, prism_width = 0.75, wall_thickness = 2);

---

### Module: MakeTabs()

**Topics:** [TabbedBox](Topics#tabbedbox), [TabbedLid](Topics#tabbedlid)

**Usage:** 

- MakeTabs(50, 100, wall_thickness = 2, lid_thickness = 2);

**Description:** 

Create the tabs for the box, this can be used on the lids and the box to create cutouts,
this just does the layout. Use the [`MakeLidTab()`](#module-makelidtab) to make the tabs, it will place the children
at each of the specified offsets to make the tabs.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | [width, length] of the box
`lid_thickness`      | the height of the lid (default = default_lid_thickness)
`tab_length`         | how long the tab is (default = 10)
`make_tab_width`     | make tabs on the width side (default false)
`make_tab_length`    | make tabs on the length side (default true)

**Example 1:** 

<img align="left" alt="MakeTabs() Example 1" src="images/lids_base/maketabs.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    MakeTabs([50, 100])
      MakeLidTab(length = 10, height = 6);

<br clear="all" /><br/>

---

### Module: MakeLidLabel()

**Topics:** [Label](Topics#label)

**Description:** 

Makes a label to put into the lid in the right place with the right rotation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | [x,y] inside width of the lid
`options`            | the options for the label
`lid_thickness`      | thickness of the lid
`text_str`           | the string to use for the label

**Example 1:** 

<img align="left" alt="MakeLidLabel() Example 1" src="images/lids_base/makelidlabel.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeLidLabel([100, 20], lid_thickness = 2, text_str = "frog",
      options=MakeLabelOptions(text_length = 50, text_scale = 1.0, border = 2,
        offset = 4, font = default_label_font, radius = 2,
        label_type = LABEL_TYPE_FRAMED, full_height = true));

**Example 2:** 

<img align="left" alt="MakeLidLabel() Example 2" src="images/lids_base/makelidlabel_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeLidLabel([100, 20], text_str = "frog",  lid_thickness = 2,
       options=MakeLabelOptions(text_length = 50,
       label_type = LABEL_TYPE_FRAMED_SHORT,text_scale = 0.7,
       border = 2,
       offset = 4, font = default_label_font, radius = 2, full_height = false));

**Example 3:** 

<img align="left" alt="MakeLidLabel() Example 3" src="images/lids_base/makelidlabel_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeLidLabel([100, 20], text_str = "frog", lid_thickness = 2,
       options=MakeLabelOptions(text_length = 50, text_scale = 0.5, border = 2,
       offset = 4, font = default_label_font, label_type = LABEL_TYPE_FRAMED,
       radius = 2, full_height = false));

**Example 4:** 

<img align="left" alt="MakeLidLabel() Example 4" src="images/lids_base/makelidlabel_4.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeLidLabel([100, 30],  text_str = "frog", lid_thickness = 2,
       options=MakeLabelOptions(text_length = 50, text_scale = 0.3, border = 1,
       offset = 4, font = default_label_font, radius = 2, full_height = true,
       label_type = LABEL_TYPE_FRAMED));

---

