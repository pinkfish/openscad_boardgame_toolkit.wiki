# LibFile: sliding\_box.scad

This file has all the modules needed to generate a sliding box.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: SlidingBox](#section-slidingbox)
    - [`SlidingLid()`](#module-slidinglid)
    - [`SlidingBoxLidWithCustomShape()`](#module-slidingboxlidwithcustomshape)
    - [`SlidingBoxLidWithLabelAndCustomShape()`](#module-slidingboxlidwithlabelandcustomshape)
    - [`SlidingBoxLidWithLabel`](#module-slidingboxlidwithlabel)
    - [`SlidingBoxLidWithShape`](#module-slidingboxlidwithshape)
    - [`MakeBoxWithSlidingLid()`](#module-makeboxwithslidinglid)


## Section: SlidingBox

All the pieces for making sliding lids and different types of sliding lids/boxes.

### Module: SlidingLid()

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Usage:** 

- SlidingLid(width=10, length=30, lid_thickness=3, wall_thickness = 2, size_spacing = 0.2);

**Description:** 

Creates a sliding lid for a sliding lid box, the children to this module are inserted into the lid.
This does all the right things on the edges, uses some
wiggle room to add in a buffer and also does a small amount of angling on the ends to make them easier
to insert.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | the width of the box itself
`length`             | the length of the box itself
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`size_spacing`       | how much of an offset to use in generate the slides spacing on all four sides defaults to
`[m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room)`
`lid_on_length`      | lid along the length of the box (default false)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))

**Example 1:** 

<img align="left" alt="SlidingLid() Example 1" src="images/sliding_box/slidinglid.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingLid(width=100, length=100, lid_thickness=3, wall_thickness = 2)
      translate([ 10, 10, 0 ])
        LidMeshHex(width = 100, length = 100, lid_thickness = 3, boundary = 10, radius = 12);

**Example 2:** 

<img align="left" alt="SlidingLid() Example 2" src="images/sliding_box/slidinglid_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingLid(width=100, length=100, lid_thickness=3, wall_thickness = 2, lid_on_length = true)
      translate([ 10, 10, 0 ])
        LidMeshHex(width = 100, length = 100, lid_thickness = 3, boundary = 10, radius = 12);

---

### Module: SlidingBoxLidWithCustomShape()

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Usage:** SlidingBoxLidWithCustomShape(100, 50);


**Description:** 

Lid for a sliding lid box.  This uses the first
child as the shape for repeating on the lid and the rest as children for the lid.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | outside width of the box
`length`             | outside length of the box
`lid_boundary`       | boundary around the outside for the lid (default 10)
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`size_sizeing`       | amount of wiggle room between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`layout_width`       | the width of the layout pieces (default [default\_lid\_layout\_width](lids_base.scad#constant-default_lid_layout_width))
`shape_width`        | width of the shape (default [default\_lid\_shape\_width](lids_base.scad#constant-default_lid_shape_width))
`shape_thickness`    | how wide the pieces are (default [default\_lid\_shape\_thickness](lids_base.scad#constant-default_lid_shape_thickness))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [default\_lid\_aspect\_ratio](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | extra spacing to apply between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_rounding`       | how much rounding on the edge of the lid (default wall_thickness/2)
`lid_on_length`      | lid along the length of the box (default false)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))

**Example 1:** 

<img align="left" alt="SlidingBoxLidWithCustomShape() Example 1" src="images/sliding_box/slidingboxlidwithcustomshape.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingBoxLidWithCustomShape(100, 50) {
      ShapeByType(shape_type = SHAPE_TYPE_SUPERSHAPE, shape_thickness = 2, supershape_m1 = 12, supershape_m2 = 12,
         supershape_n1 = 1, supershape_b = 1.5, shape_width = 15);
    }

---

### Module: SlidingBoxLidWithLabelAndCustomShape()

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Usage:** SlidingBoxLidWithLabelAndCustomShape(100, 50, text\\_str = "Frog");


**Description:** 

Lid for a sliding lid box.  This uses the first
child as the shape for repeating on the lid.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | outside width of the box
`length`             | outside length of the box
`lid_boundary`       | boundary around the outside for the lid (default 10)
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`size_sizeing`       | amount of wiggle room between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`text_str`           | the string to use for the label
`text_length`        | the length of the text to use (defaults to 3/4 of length/width)
`text_scale`         | the scale of the text, making it higher or shorter on the width (default 1.0)
`label_radius`       | radius of the label corners (default text_width/4)
`label_type`         | the type of the label (default [default\_label\_type](base_bgtk.scad#constant-default_label_type))
`label_border`       | border of the item (default 2)
`label_offset`       | offset in from the edge for the label (default 4)
`layout_width`       | the width of the layout pieces (default [default\_lid\_layout\_width](lids_base.scad#constant-default_lid_layout_width))
`shape_width`        | width of the shape (default [default\_lid\_shape\_width](lids_base.scad#constant-default_lid_shape_width))
`shape_thickness`    | how wide the pieces are (default [default\_lid\_shape\_thickness](lids_base.scad#constant-default_lid_shape_thickness))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [default\_lid\_aspect\_ratio](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | extra spacing to apply between pieces (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_rounding`       | how much rounding on the edge of the lid (default wall_thickness/2)
`lid_on_length`      | lid along the length of the box (default false)
`label_colour`       | the color of the label (default undef)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`label_background_colour` | the colour of the label background (default [default\_label\_background\_colour](base_bgtk.scad#constant-default_label_background_colour))

**Example 1:** 

<img align="left" alt="SlidingBoxLidWithLabelAndCustomShape() Example 1" src="images/sliding_box/slidingboxlidwithlabelandcustomshape.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingBoxLidWithLabelAndCustomShape(100, 50, text_str = "Frog") {
      ShapeByType(shape_type = SHAPE_TYPE_SUPERSHAPE, shape_thickness = 2, supershape_m1 = 12, supershape_m2 = 12,
         supershape_n1 = 1, supershape_b = 1.5, shape_width = 15);
    }

---

### Module: SlidingBoxLidWithLabel

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Usage:** 

- SlidingBoxLidWithLabel(width = 100, length = 100, lid_thickness = 3, text_str
- = "Trains");

**Description:** 

This is a composite method that joins together the other pieces to make a simple lid with a label and a hex
grid. The children to this as also pulled out of the lid so can be used to build more complicated lids.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the box (outside dimension)
`length`             | length of the box (outside dimension)
`text_str`           | The string to write
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`floor_thickness`    | thickness of the floor (default [default\_floor\_thickness](base_bgtk.scad#constant-default_floor_thickness))
`lid_boundary`       | how much boundary should be around the pattern (default 10)
`text_length`        | the length of the text to use (defaults to 3/4 of length/width)
`text_scale`         | the scale of the text, making it higher or shorter on the width (default 1.0)
`label_radius`       | radius of the label corners (default text_width/4)
`label_type`         | the type of the label (default [default\_label\_type](base_bgtk.scad#constant-default_label_type))
`label_border`       | how wide the border strip on the label should be (default 2)
`label_offset`       | how far inside the border the label should be (default 4)
`layout_width`       | the width of the layout pieces (default [default\_lid\_layout\_width](lids_base.scad#constant-default_lid_layout_width))
`shape_width`        | width of the shape (default [default\_lid\_shape\_width](lids_base.scad#constant-default_lid_shape_width))
`shape_thickness`    | how wide the pieces are (default [default\_lid\_shape\_thickness](lids_base.scad#constant-default_lid_shape_thickness))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [default\_lid\_aspect\_ratio](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | how much of an offset to use in generate the slides spacing on all four sides defaults to
`[m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room)`
`lid_on_length`      | lid along the length of the box (default false)
`label_colour`       | the color of the label (default undef)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`label_background_colour` | the colour of the label background (default [default\_label\_background\_colour](base_bgtk.scad#constant-default_label_background_colour))

**Example 1:** 

<img align="left" alt="SlidingBoxLidWithLabel Example 1" src="images/sliding_box/slidingboxlidwithlabel.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingBoxLidWithLabel(
        width = 100, length = 100, lid_thickness = 3, text_str = "Trains");

---

### Module: SlidingBoxLidWithShape

**Topics:** [SlidingBox](Topics#slidingbox), [SlidingLid](Topics#slidinglid)

**Usage:** 

- SlidingBoxLidWithShape(width = 100, length = 100, lid_thickness = 3);

**Description:** 

This is a composite method that joins together the other pieces to make a simple lid with a label and a hex
grid. The children to this as also pulled out of the lid so can be used to build more complicated lids.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the box (outside dimension)
`length`             | length of the box (outside dimension)
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`floor_thickness`    | thickness of the floor (default [default\_floor\_thickness](base_bgtk.scad#constant-default_floor_thickness))
`lid_boundary`       | how much boundary should be around the pattern (default 10)
`layout_width`       | the width of the layout pieces (default [default\_lid\_layout\_width](lids_base.scad#constant-default_lid_layout_width))
`shape_width`        | width of the shape (default [default\_lid\_shape\_width](lids_base.scad#constant-default_lid_shape_width))
`shape_thickness`    | how wide the pieces are (default [default\_lid\_shape\_thickness](lids_base.scad#constant-default_lid_shape_thickness))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [default\_lid\_aspect\_ratio](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | how much of an offset to use in generate the slides spacing on all four sides defaults to
`[m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room)`
`lid_on_length`      | lid along the length of the box (default false)
`label_colour`       | the color of the label (default undef)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`label_background_colour` | the colour of the label background (default [default\_label\_background\_colour](base_bgtk.scad#constant-default_label_background_colour))

**Example 1:** 

<img align="left" alt="SlidingBoxLidWithShape Example 1" src="images/sliding_box/slidingboxlidwithshape.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    SlidingBoxLidWithShape(
        width = 100, length = 100, lid_thickness = 3);

<br clear="all" /><br/>

---

### Module: MakeBoxWithSlidingLid()

**Topics:** [SlidingBox](Topics#slidingbox)

**Usage:** 

- MakeBoxWithSlidingLid(50,100,20);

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
`width`              | width of the box (outside width)
`length`             | length of the box (outside length)
`height`             | height of the box (outside height)
`lid_thickness`      | thickness of the lid (default [default\_lid\_thickness](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`floor_thickness`    | thickness of the floor (default [default\_floor\_thickness](base_bgtk.scad#constant-default_floor_thickness))
`lid_on_length`      | lid along the length of the box (default false)
`material_colour`    | the colour of the material in the box (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`positive_only_children` | the list of children to be positive only
`positive_negative_children` | the list of children to be positive and negative
`positive_colour`    | colour of the postive pieces [default\_positive\_colour](base_bgtk.scad#constant-default_positive_colour)

**Example 1:** 

<img align="left" alt="MakeBoxWithSlidingLid() Example 1" src="images/sliding_box/makeboxwithslidinglid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    MakeBoxWithSlidingLid(50, 100, 20);

<br clear="all" /><br/>

---

