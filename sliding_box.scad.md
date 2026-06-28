# LibFile: sliding\_box.scad

This file has all the modules needed to generate a sliding box.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: SlidingBox](#section-slidingbox)
    - [`MakeSlidingLidOptions()`](#function-makeslidinglidoptions)
    - [`SlidingLid()`](#module-slidinglid)
    - [`SlidingBoxLidWithCustomShape()`](#module-slidingboxlidwithcustomshape)
    - [`SlidingBoxLidWithLabelAndCustomShape()`](#module-slidingboxlidwithlabelandcustomshape)
    - [`SlidingBoxLidWithLabel`](#module-slidingboxlidwithlabel)
    - [`SlidingBoxLidWithShape`](#module-slidingboxlidwithshape)
    - [`MakeBoxWithSlidingLid()`](#module-makeboxwithslidinglid)


## Section: SlidingBox

All the pieces for making sliding lids and different types of sliding lids/boxes.

### Function: MakeSlidingLidOptions()

**Description:** 

Make the sliding lid options object.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`two_layer`          | if the lid has a cap layer, a second layer on top (default false)
`two_layer_top_lid_ratio` | the ratio of the top bit to the sliding bit (default 0.5)
`two_layer_vee_shape` | if the two layer lid should use a vee slide (default false)

---

### Module: SlidingLid()

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Usage:** 

- SlidingLid(size=[10, 30], lid_thickness=3, wall_thickness = 2, size_spacing = 0.2);

**Description:** 

Creates a sliding lid for a sliding lid box, the children to this module are inserted into the lid.
This does all the right things on the edges, uses some
wiggle room to add in a buffer and also does a small amount of angling on the ends to make them easier
to insert.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | [width, length] the size of the box itself
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`size_spacing`       | how much of an offset to use in generate the slides spacing (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_rounding`       | how much rounding on the edge of the lid (default wall_thickness/2)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`sliding_lid_options` | the sliding lid options (default {{MakeSlidingLidOptions()})

**Example 1:** 

<img align="left" alt="SlidingLid() Example 1" src="images/sliding_box/slidinglid.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingLid(size = [100, 100], lid_thickness=3, wall_thickness = 2)
      translate([ 10, 10, 0 ])
        LidMeshHex(size = [100, 100], lid_thickness = 3, boundary = 10, radius = 12);

**Example 2:** 

<img align="left" alt="SlidingLid() Example 2" src="images/sliding_box/slidinglid_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingLid(size=[100, 100], lid_thickness=3, wall_thickness = 2)
      translate([ 10, 10, 0 ])
        LidMeshHex(size = [100, 100], lid_thickness = 3, boundary = 10, radius = 12);

**Example 3:** 

<img align="left" alt="SlidingLid() Example 3" src="images/sliding_box/slidinglid_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingLid(size=[100, 100], lid_thickness=3, wall_thickness = 2, sliding_lid_options=MakeSlidingLidOptions(two_layer=true))
      translate([ 10, 10, 0 ])
        LidMeshHex(size = [100, 100], lid_thickness = 3, boundary = 10, radius = 12);

**Example 4:** 

<img align="left" alt="SlidingLid() Example 4" src="images/sliding_box/slidinglid_4.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingLid(size=[100, 100], lid_thickness=3, wall_thickness = 2,
         sliding_lid_options=MakeSlidingLidOptions(two_layer=true, two_layer_vee_shape=true))
      translate([ 10, 10, 0 ])
        LidMeshHex(size = [100, 100], lid_thickness = 3, boundary = 10, radius = 12);

**Example 5:** 

<img align="left" alt="SlidingLid() Example 5" src="images/sliding_box/slidinglid_5.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingLid(size=[100, 100], lid_thickness=3, wall_thickness = 2,
         sliding_lid_options=MakeSlidingLidOptions(two_layer=true, two_layer_top_lid_ratio=0.25))
      translate([ 10, 10, 0 ])
        LidMeshHex(size = [100, 100], lid_thickness = 3, boundary = 10, radius = 12);

---

### Module: SlidingBoxLidWithCustomShape()

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Description:** 

Lid for a sliding lid box.  This uses the first
child as the shape for repeating on the lid and the rest as children for the lid.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | [width, length] outside size of the lid
`lid_boundary`       | boundary around the outside for the lid (default 10)
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`layout_width`       | the width of the layout pieces (default [default\_lid\_layout\_width](lids_base.scad#constant-default_lid_layout_width))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [default\_lid\_aspect\_ratio](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | extra spacing to apply between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_rounding`       | how much rounding on the edge of the lid (default wall_thickness/2)
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`lid_pattern_dense`  | if the layout is dense (default false)
`lid_dense_shape_edges` | the number of edges on the dense layout (default 6)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`pattern_inner_control` | if the shape needs inner control (default false)
`sliding_lid_options` | the sliding lid options (default {{MakeSlidingLidOptions()})

**Example 1:** 

<img align="left" alt="SlidingBoxLidWithCustomShape() Example 1" src="images/sliding_box/slidingboxlidwithcustomshape.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingBoxLidWithCustomShape([100, 50]) {
      ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_SUPERSHAPE, shape_thickness = 2, supershape_m1 = 12, supershape_m2 = 12,
         supershape_n1 = 1, supershape_b = 1.5, shape_width = 15));
    }

---

### Module: SlidingBoxLidWithLabelAndCustomShape()

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Usage:** SlidingBoxLidWithLabelAndCustomShape(size=[100, 50], text\\_str = "Frog");


**Description:** 

Lid for a sliding lid box.  This uses the first
child as the shape for repeating on the lid.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | [width, length] outside size of the lid
`text_str`           | the string to use for the label
`lid_boundary`       | boundary around the outside for the lid (default 10)
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`layout_width`       | the width of the layout pieces (default [default\_lid\_layout\_width](lids_base.scad#constant-default_lid_layout_width))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [default\_lid\_aspect\_ratio](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | extra spacing to apply between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`wall_thickness`     | the width of the wall (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`lid_rounding`       | how much rounding on the edge of the lid (default wall_thickness/2)
`lid_pattern_dense`  | if the layout is dense (default false)
`lid_dense_shape_edges` | the number of edges on the dense layout (default 6)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`label_options`      | options for the label (default undef)
`pattern_inner_control` | if the shape needs inner control (default false)
`sliding_lid_options` | the sliding lid options (default {{MakeSlidingLidOptions()})

**Example 1:** 

<img align="left" alt="SlidingBoxLidWithLabelAndCustomShape() Example 1" src="images/sliding_box/slidingboxlidwithlabelandcustomshape.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingBoxLidWithLabelAndCustomShape(size=[100, 50], text_str = "Frog") {
      ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_SUPERSHAPE, shape_thickness = 2, supershape_m1 = 12, supershape_m2 = 12,
         supershape_n1 = 1, supershape_b = 1.5, shape_width = 15));
    }

---

### Module: SlidingBoxLidWithLabel

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Usage:** 

- SlidingBoxLidWithLabel(size = [100, 100], lid_thickness = 3, text_str
- = "Trains");

**Description:** 

This is a composite method that joins together the other pieces to make a simple lid with a label and a hex
grid. The children to this as also pulled out of the lid so can be used to build more complicated lids.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | [width, length] outside size of the lid
`text_str`           | The string to write
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`lid_boundary`       | how much boundary should be around the pattern (default 10)
`layout_width`       | the width of the layout pieces (default [default\_lid\_layout\_width](lids_base.scad#constant-default_lid_layout_width))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [default\_lid\_aspect\_ratio](lids_base.scad#constant-default_lid_aspect_ratio))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`size_spacing`       | how much of an offset to use in generate the slides spacing (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_rounding`       | how much rounding on the edge of the lid (default wall_thickness/2)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`label_options`      | options for the label (default undef)
`shape_options`      | options for the shape (default undef)
`sliding_lid_options` | the sliding lid options (default {{MakeSlidingLidOptions()})

**Example 1:** 

<img align="left" alt="SlidingBoxLidWithLabel Example 1" src="images/sliding_box/slidingboxlidwithlabel.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingBoxLidWithLabel(
        size = [100, 100], lid_thickness = 3, text_str = "Trains");

---

### Module: SlidingBoxLidWithShape

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Usage:** 

- SlidingBoxLidWithShape(size = [100, 100], lid_thickness = 3);

**Description:** 

This is a composite method that joins together the other pieces to make a simple lid with a label and a hex
grid. The children to this as also pulled out of the lid so can be used to build more complicated lids.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | [width, length] outside size of the lid
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`lid_boundary`       | how much boundary should be around the pattern (default 10)
`layout_width`       | the width of the layout pieces (default [default\_lid\_layout\_width](lids_base.scad#constant-default_lid_layout_width))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [default\_lid\_aspect\_ratio](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | how much of an offset to use in generate the slides spacing (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_rounding`       | how much rounding on the edge of the lid (default wall_thickness/2)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`shape_options`      | options for the shape (default undef)
`sliding_lid_options` | the sliding lid options (default {{MakeSlidingLidOptions()})

**Example 1:** 

<img align="left" alt="SlidingBoxLidWithShape Example 1" src="images/sliding_box/slidingboxlidwithshape.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    SlidingBoxLidWithShape(
        size = [100, 100], lid_thickness = 3);

<br clear="all" /><br/>

---

### Module: MakeBoxWithSlidingLid()

**Topics:** [SlidingBox](Topics#slidingbox)

**Usage:** 

- MakeBoxWithSlidingLid([50, 100, 20]);

**Description:** 

Makes a box with a sliding lid, this just creates the box itself with the cutouts for the
sliding lid pieces.  The children to this will be removed from inside the box and how to add
in the cutouts.

The children all start from the edge inside the wall width and up from the floor in the box.

Inside the children of the box you can use the
$inner_height , $inner_width, $inner_length = length variables to
deal with the box sizes.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | [width, length, height] outside size of the box
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`floor_thickness`    | thickness of the floor (default [default\_floor\_thickness](base_bgtk.scad#constant-default_floor_thickness))
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`positive_only_children` | the list of children to be positive only
`positive_negative_children` | the list of children to be positive and negative
`positive_colour`    | colour of the postive pieces [default\_positive\_colour](base_bgtk.scad#constant-default_positive_colour)
`size_spacing`       | amount of wiggle room between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`spin`               | the spin to spin the box by (default 0)
`anchor`             | the anchor to use (default BOTTOM + FRONT + LEFT)
`orient`             | the orientation to use (default UP)
`sliding_lid_options` | the sliding lid options (default {{MakeSlidingLidOptions()})

**Example 1:** 

<img align="left" alt="MakeBoxWithSlidingLid() Example 1" src="images/sliding_box/makeboxwithslidinglid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    MakeBoxWithSlidingLid([50, 100, 20]);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="MakeBoxWithSlidingLid() Example 2" src="images/sliding_box/makeboxwithslidinglid_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeBoxWithSlidingLid(size=[100, 100, 20], lid_thickness=3, wall_thickness = 2, sliding_lid_options=MakeSlidingLidOptions(two_layer=true));

**Example 3:** 

<img align="left" alt="MakeBoxWithSlidingLid() Example 3" src="images/sliding_box/makeboxwithslidinglid_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeBoxWithSlidingLid(size=[100, 100, 20], lid_thickness=3, wall_thickness = 2,
         sliding_lid_options=MakeSlidingLidOptions(two_layer=true, two_layer_vee_shape=true));

**Example 4:** 

<img align="left" alt="MakeBoxWithSlidingLid() Example 4" src="images/sliding_box/makeboxwithslidinglid_4.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeBoxWithSlidingLid(size=[100, 100, 20], lid_thickness=3, wall_thickness = 2,
         sliding_lid_options=MakeSlidingLidOptions(two_layer=true, two_layer_top_lid_ratio=0.25));

---

