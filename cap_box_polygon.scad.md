# LibFile: cap\_box\_polygon.scad

This file has all the modules needed to generate a cap box
using a polygon for the outside.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`FingerHoleSegmentCutout()`](#module-fingerholesegmentcutout)
- [`PolygonBoxLidCatch()`](#module-polygonboxlidcatch)
- [`MakePathBoxWithCapLid()`](#module-makepathboxwithcaplid)
- [`CapPathBoxLid()`](#module-cappathboxlid)
- [`CapPathBoxLidWithLabelAndCustomShape()`](#module-cappathboxlidwithlabelandcustomshape)
- [`CapPathBoxLidWithLabel()`](#module-cappathboxlidwithlabel)


### Module: FingerHoleSegmentCutout()

**Description:** 

Makes a single segment for use in the capbox wall.  It will make the rounded
finger holes on the side of the capbox at the correct direction and length.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`path`               | the path to generate for (this should be one line segment)
`radius`             | the radius of the rounding on the fingerhole
`height`             | the height of the fingerhole
`wall_thickness`     | the thickness of the walls

**Example 1:** 

<img align="left" alt="FingerHoleSegmentCutout() Example 1" src="images/cap_box_polygon/fingerholesegmentcutout.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    FingerHoleSegmentCutout([[0,0], [50,50]], radius=5, height=7, wall_thickness=2);

---

### Module: PolygonBoxLidCatch()

**Topics:** [CapBox](Topics#capbox)

**Description:** 


**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`path`               | the path to generate for (this should be one line segment)
`offset`             | the offset of the rounding on the fingerhole
`wall_thickness`     | the thickness of the walls
`delta`              | how much to offset the segment by

**Example 1:** 

<img align="left" alt="PolygonBoxLidCatch() Example 1" src="images/cap_box_polygon/polygonboxlidcatch.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    PolygonBoxLidCatch(path=[[0,0], [50,50]], offset=5, wall_thickness = 2, delta=0);

**Example 2:** 

<img align="left" alt="PolygonBoxLidCatch() Example 2" src="images/cap_box_polygon/polygonboxlidcatch_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    PolygonBoxLidCatch(path=[[0,0], [50,50]], offset=5, wall_thickness = 2, delta=2);

---

### Module: MakePathBoxWithCapLid()

**Topics:** [CapLid](Topics#caplid)

**Topics:** [CapBox](Topics#capbox)

**Usage:** MakePathBoxWithCapLid(path=[[0,0], [0,100], [100,100]], height=20);


**Description:** 

Makes a box with a cap lid.  Inside the children of the box you can use the
$inner_height , $inner_width, $inner_length = length variables to
deal with the box sizes.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | outside width of the box
`length`             | inside width of the box
`height`             | outside height of the box
`cap_height`         | height of the cap on the box (default 10)
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`floor_thickness`    | thickness of the floor (default [default\_floor\_thickness](base_bgtk.scad#constant-default_floor_thickness))
`size_sizeing`       | amount of wiggle room between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_wall_thickness` | the thickess of the walls in the lid (default wall_thickness / 2)
`finger_hold_height` | how heigh the finger hold bit it is (default 5)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`positive_only_children` | the list of children to be positive only
`positive_negative_children` | the list of children to be positive and negative
`lid_catch`          | [CATCH\_NONE](base_bgtk.scad#constant-catch_none) - no catch, [CATCH\_LONG](base_bgtk.scad#constant-catch_long) - length catch, [CATCH\_SHORT](base_bgtk.scad#constant-catch_short) - width catch (default
`[default\_lid\_catch\_type](lids_base.scad#constant-default_lid_catch_type))`

**Example 1:** 

<img align="left" alt="MakePathBoxWithCapLid() Example 1" src="images/cap_box_polygon/makepathboxwithcaplid.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakePathBoxWithCapLid(path=[[0,0], [0,100], [100,100]], height=20);

**Example 2:** 

<img align="left" alt="MakePathBoxWithCapLid() Example 2" src="images/cap_box_polygon/makepathboxwithcaplid_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakePathBoxWithCapLid(path=[[0,0], [0,100], [100,100]], height=10);

**Example 3:** 

<img align="left" alt="MakePathBoxWithCapLid() Example 3" src="images/cap_box_polygon/makepathboxwithcaplid_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakePathBoxWithCapLid(path=[[0,0], [0,100], [100,100]], height=5, cap_height = 2, finger_hold_height = 1);

---

### Module: CapPathBoxLid()

**Topics:** [CapBox](Topics#capbox)

**Usage:** CapPathBoxLid(path=[[0,0], [0,100], [100,100]], 20);


**Description:** 

Lid for a cap box, small cap to go on the box with finger cutouts.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | outside width of the box
`length`             | inside width of the box
`height`             | outside height of the box
`cap_height`         | height of the cap on the box (default 10)
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`size_sizeing`       | amount of wiggle room between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_wall_thickness` | the thickess of the walls in the lid (default wall_thickness / 2)
`finger_hold_height` | how heigh the finger hold bit it is (default 5)
`lid_roudning`       | how much to round the edge of the lid (default wall_thickness / 2)
`lid_inner_rounding` | how much to round the inside of the box (default calc_lid_wall_thickness/2)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))

**Example 1:** 

<img align="left" alt="CapPathBoxLid() Example 1" src="images/cap_box_polygon/cappathboxlid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    CapPathBoxLid(path=[[0,0], [0,100], [100,100]], 30);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="CapPathBoxLid() Example 2" src="images/cap_box_polygon/cappathboxlid_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    CapPathBoxLid(path=[[0,0], [0,100], [100,100]], 10);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="CapPathBoxLid() Example 3" src="images/cap_box_polygon/cappathboxlid_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    CapPathBoxLid(path=[[0,0], [0,100], [100,100]], 10, cap_height = 3);

---

### Module: CapPathBoxLidWithLabelAndCustomShape()

**Topics:** [CapBox](Topics#capbox)

**Usage:** CapPathBoxLidWithLabelAndCustomShape(path=[[0,0], [0,100], [100,100]], height=30, text\\_str = "Frog",  text\\_length=50, label\\_width\\_offset=20, label\\_length\\_offset=-20);


**Description:** 

Lid for a cap box, small cap to go on the box with finger cutouts.  This uses the first
child as the shape for repeating on the lid.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`psth`               | the path for the outside of the box
`height`             | outside height of the box
`lid_boundary`       | boundary around the outside for the lid (default 10)
`cap_height`         | height of the cap on the box (default 10)
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`size_sizeing`       | amount of wiggle room between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_wall_thickness` | the thickess of the walls in the lid (default wall_thickness / 2)
`finger_hold_height` | how heigh the finger hold bit it is (default 5)
`text_str`           | the string to use for the label
`text_length`        | the length of the text to use (defaults to 3/4 of length/width)
`text_scale`         | the scale of the text, making it higher or shorter on the width (default 1.0)
`label_radius`       | radius of the label corners (default text_width/4)
`label_type`         | the type of the label (default [default\_label\_type](base_bgtk.scad#constant-default_label_type))
`label_border`       | border of the item (default 2)
`label_offset`       | offset in from the edge for the label (default 4)
`label_width_offset` | the width to move the label by (default 0})
`label_length_offset` | the length to move the label by (default 0)
`layout_width`       | the width of the layout pieces (default [default\_lid\_layout\_width](lids_base.scad#constant-default_lid_layout_width))
`shape_width`        | width of the shape (default [default\_lid\_shape\_width](lids_base.scad#constant-default_lid_shape_width))
`shape_thickness`    | how wide the pieces are (default [default\_lid\_shape\_thickness](lids_base.scad#constant-default_lid_shape_thickness))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [default\_lid\_aspect\_ratio](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | extra spacing to apply between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_pattern_dense`  | if the layout is dense (default false)
`lid_dense_shape_edges` | the number of edges on the dense layout (default 6)
`label_colour`       | the color of the label (default undef)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`label_background_colour` | the colour of the label background (default [default\_label\_background\_colour](base_bgtk.scad#constant-default_label_background_colour))
`inner_control`      | if the shape needs inner control (default false)
`finger_hole_size`   | size of the finger hole to use in the lid (default 10)

**Example 1:** 

<img align="left" alt="CapPathBoxLidWithLabelAndCustomShape() Example 1" src="images/cap_box_polygon/cappathboxlidwithlabelandcustomshape.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    CapPathBoxLidWithLabelAndCustomShape(path=[[0,0], [0,100], [100,100]], height=30, text_str = "Frog",
        text_length=50, label_width_offset=20,
        label_length_offset=-20) {
      ShapeByType(shape_type = SHAPE_TYPE_SUPERSHAPE, shape_thickness = 2, supershape_m1 = 12, supershape_m2 = 12,
         supershape_n1 = 1, supershape_b = 1.5, shape_width = 15);
    }

---

### Module: CapPathBoxLidWithLabel()

**Topics:** [CapBox](Topics#capbox)

**Usage:** CapPathBoxLidWithLabel(path=[[0,0], [0,100], [100,100]], height=30, text\\_str = "Frog", text\\_length=50,  label\\_width\\_offset=20,  label\\_length\\_offset=-20);


**Description:** 

Lid for a cap box, small cap to go on the box with finger cutouts.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`path`               | the path dor the outside ot the box
`height`             | outside height of the box
`text_str`           | the string to use for the label
`text_length`        | the length of the text to use (defaults to 3/4 of length/width)
`text_scale`         | the scale of the text, making it higher or shorter on the width (default 1.0)
`label_radius`       | radius of the label corners (default text_width/4)
`label_type`         | the type of the label (default [default\_label\_type](base_bgtk.scad#constant-default_label_type))
`label_width_offset` | the width to move the label by (default 0})
`label_length_offset` | the length to move the label by (default 0)
`lid_boundary`       | boundary around the outside for the lid (default 10)
`cap_height`         | height of the cap on the box (default 10)
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`size_sizeing`       | amount of wiggle room between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_wall_thickness` | the thickess of the walls in the lid (default wall_thickness / 2)
`finger_hold_height` | how heigh the finger hold bit it is (default 5)
`border`             | border of the item (default 2)
`label_offset`       | offset in from the edge for the label (default 4)
`layout_width`       | the width of the layout pieces (default [default\_lid\_layout\_width](lids_base.scad#constant-default_lid_layout_width))
`shape_width`        | width of the shape (default [default\_lid\_shape\_width](lids_base.scad#constant-default_lid_shape_width))
`shape_thickness`    | how wide the pieces are (default [default\_lid\_shape\_thickness](lids_base.scad#constant-default_lid_shape_thickness))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [default\_lid\_aspect\_ratio](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | extra spacing to apply between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`label_colour`       | the color of the label (default undef)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`label_background_colour` | the colour of the label background (default [default\_label\_background\_colour](base_bgtk.scad#constant-default_label_background_colour))
`finger_hole_size`   | size of the finger hole to use in the lid (default 10)

**Example 1:** 

<img align="left" alt="CapPathBoxLidWithLabel() Example 1" src="images/cap_box_polygon/cappathboxlidwithlabel.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    CapPathBoxLidWithLabel(path=[[0,0], [0,100], [100,100]], height=30, text_str = "Frog", text_length=50,  label_width_offset=20,  label_length_offset=-20);

**Example 2:** 

<img align="left" alt="CapPathBoxLidWithLabel() Example 2" src="images/cap_box_polygon/cappathboxlidwithlabel_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    CapPathBoxLidWithLabel(path=[[0,0], [0,100], [100,100]], height=30, text_str = "Frog",  text_length=50, label_width_offset=20,  label_length_offset=-20);

**Example 3:** 

<img align="left" alt="CapPathBoxLidWithLabel() Example 3" src="images/cap_box_polygon/cappathboxlidwithlabel_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    CapPathBoxLidWithLabel(path=[[0,0], [0,100], [100,100]], height=30, text_str = "Frog", material_colour =
    "lightblue", label_colour = "black", text_length=50, label_width_offset=20,  label_length_offset=-20);

**Example 4:** 

<img align="left" alt="CapPathBoxLidWithLabel() Example 4" src="images/cap_box_polygon/cappathboxlidwithlabel_4.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    default_lid_shape_type = SHAPE_TYPE_CIRCLE;
    default_lid_shape_thickness = 1;
    default_lid_shape_width = 13;
    default_lid_layout_width = 10;
    CapPathBoxLidWithLabel(path=[[0,0], [0,120], [70,120]], height=30, text_str = "Cards", text_length=50,  label_width_offset=20,  label_length_offset=-20);

---

