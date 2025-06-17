# LibFile: sliding\_catch\_box.scad

This file has all the modules needed to generate a sliding catch box.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: SlidingCatch](#section-slidingcatch)
    - [`MakeBoxWithSlidingCatchLid()`](#module-makeboxwithslidingcatchlid)
    - [`SlidingCatchBoxLid()`](#module-slidingcatchboxlid)
    - [`SlidingCatchBoxLidWithLabelAndCustomShape()`](#module-slidingcatchboxlidwithlabelandcustomshape)
    - [`SlidingCatchBoxLidWithLabel()`](#module-slidingcatchboxlidwithlabel)


## Section: SlidingCatch


### Module: MakeBoxWithSlidingCatchLid()

**Topics:** [SlidingCatch](Topics#slidingcatch)

**Usage:** MakeBoxWithSlidingCatchLid(100, 50, 20);


**Description:** 

Creates a box with a sliding catch lid on the top.

Inside the children of the box you can use the
$inner_height , $inner_width, $inner_length = length variables to
deal with the box sizes.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | outside width of the box
`length`             | inside width of the box
`height`             | outside height of the box
`lid_thickness`      | thickness of the lid (default [`default_lid_thickness`](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [`default_wall_thickness`](base_bgtk.scad#constant-default_wall_thickness))
`floor_thickness`    | thickness of the floor (default [`default_floor_thickness`](base_bgtk.scad#constant-default_floor_thickness))
`size_sizeing`       | amount of wiggle room between pieces (default [`m_piece_wiggle_room`](base_bgtk.scad#constant-m_piece_wiggle_room))
`top_thickness`      | the thickness of the all above the catch (default 2)
`material_colour`    | the colour of the material in the box (default [`default_material_colour`](base_bgtk.scad#constant-default_material_colour))

**Example 1:** 

<img align="left" alt="MakeBoxWithSlidingCatchLid() Example 1" src="images/sliding_catch_box/makeboxwithslidingcatchlid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    MakeBoxWithSlidingCatchLid(100, 50, 20);

<br clear="all" /><br/>

---

### Module: SlidingCatchBoxLid()

**Topics:** [SlidingCatch](Topics#slidingcatch)

**Usage:** SlidingCatchBoxLid(100, 50);


**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | outside width of the box
`length`             | inside width of the box
`lid_thickness`      | thickness of the lid (default [`default_lid_thickness`](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [`default_wall_thickness`](base_bgtk.scad#constant-default_wall_thickness))
`size_sizeing`       | amount of wiggle room between pieces (default [`m_piece_wiggle_room`](base_bgtk.scad#constant-m_piece_wiggle_room))
`top_thickness`      | the thickness of the all above the catch (default 2)
`material_colour`    | the colour of the material in the box (default [`default_material_colour`](base_bgtk.scad#constant-default_material_colour))

**Example 1:** 

<img align="left" alt="SlidingCatchBoxLid() Example 1" src="images/sliding_catch_box/slidingcatchboxlid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    SlidingCatchBoxLid(100, 50);

<br clear="all" /><br/>

---

### Module: SlidingCatchBoxLidWithLabelAndCustomShape()

**Topics:** [SlidingCatch](Topics#slidingcatch)

**Usage:** SlidingCatchBoxLidWithLabelAndCustomShape(100, 50, text\\_width = 70, text\\_height = 20, text\\_str = "Frog");


**Description:** 

Lid for a sliding catch box.  This uses the first
child as the shape for repeating on the lid.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | outside width of the box
`length`             | outside length of the box
`lid_boundary`       | boundary around the outside for the lid (default 10)
`lid_thickness`      | thickness of the lid (default [`default_lid_thickness`](base_bgtk.scad#constant-default_lid_thickness))
`size_sizeing`       | amount of wiggle room between pieces (default [`m_piece_wiggle_room`](base_bgtk.scad#constant-m_piece_wiggle_room))
`label_radius`       | radius of the label corners (default 5)
`label_border`       | border of the item (default 2)
`label_offset`       | offset in from the edge for the label (default 4)
`label_rotated`      | if the label is rotated (default false)
`layout_width`       | the width of the layout pieces (default [`default_lid_layout_width`](lids_base.scad#constant-default_lid_layout_width))
`shape_width`        | width of the shape (default [`default_lid_shape_width`](lids_base.scad#constant-default_lid_shape_width))
`shape_thickness`    | how wide the pieces are (default [`default_lid_shape_thickness`](lids_base.scad#constant-default_lid_shape_thickness))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [`default_lid_aspect_ratio`](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | extra spacing to apply between pieces (default [`m_piece_wiggle_room`](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_rounding`       | how much rounding on the edge of the lid (default wall_thickness/2)
`top_thickness`      | the thickness of the all above the catch (default 2)
`material_colour`    | the colour of the material in the box (default [`default_material_colour`](base_bgtk.scad#constant-default_material_colour))
`label_solid_background` | generate a solid label background, useful for mmu (default
`[`default_label_solid_background`](base_bgtk.scad#constant-default_label_solid_background))`
`label_background_colour` | the colour of the label background (default [`default_label_background_colour`](base_bgtk.scad#constant-default_label_background_colour))
`finger_hole_size`   | size of the finger hole to use in the lid (default 10)

**Example 1:** 

<img align="left" alt="SlidingCatchBoxLidWithLabelAndCustomShape() Example 1" src="images/sliding_catch_box/slidingcatchboxlidwithlabelandcustomshape.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingCatchBoxLidWithLabelAndCustomShape(100, 50, text_width = 70, text_height = 20, text_str = "Frog") {
      ShapeByType(shape_type = SHAPE_TYPE_SUPERSHAPE, shape_thickness = 2, supershape_m1 = 12, supershape_m2 = 12,
         supershape_n1 = 1, supershape_b = 1.5, shape_width = 15);
    }

---

### Module: SlidingCatchBoxLidWithLabel()

**Topics:** [SlidingCatch](Topics#slidingcatch)

**Usage:** SlidingCatchBoxLidWithLabel(100, 50, text\\_width = 70, text\\_height = 20, text\\_str = "Frog");


**Description:** 

Lid for a sliding catch with a label on top of it.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | outside width of the box
`length`             | inside width of the box
`lid_boundary`       | boundary around the outside for the lid (default 10)
`lid_thickness`      | thickness of the lid (default [`default_lid_thickness`](base_bgtk.scad#constant-default_lid_thickness))
`wall_thickness`     | thickness of the walls (default [`default_wall_thickness`](base_bgtk.scad#constant-default_wall_thickness))
`top_thickness`      | thickness of the top above the lid (default 1)
`size_sizeing`       | amount of wiggle room between pieces (default [`m_piece_wiggle_room`](base_bgtk.scad#constant-m_piece_wiggle_room))
`lid_wall_thickness` | the thickess of the walls in the lid (default wall_thickness / 2)
`finger_hold_height` | how heigh the finger hold bit it is (default 5)
`label_radius`       | radius of the label corners (default 5)
`border`             | border of the item (default 2)
`label_offset`       | offset in from the edge for the label (default 4)
`label_rotated`      | if the label is rotated (default false)
`layout_width`       | the width of the layout pieces (default [`default_lid_layout_width`](lids_base.scad#constant-default_lid_layout_width))
`shape_width`        | width of the shape (default [`default_lid_shape_width`](lids_base.scad#constant-default_lid_shape_width))
`shape_thickness`    | how wide the pieces are (default [`default_lid_shape_thickness`](lids_base.scad#constant-default_lid_shape_thickness))
`aspect_ratio`       | the aspect ratio (multiple by dy) (default [`default_lid_aspect_ratio`](lids_base.scad#constant-default_lid_aspect_ratio))
`size_spacing`       | extra spacing to apply between pieces (default [`m_piece_wiggle_room`](base_bgtk.scad#constant-m_piece_wiggle_room))
`top_thickness`      | the thickness of the all above the catch (default 2)
`material_colour`    | the colour of the material in the box (default [`default_material_colour`](base_bgtk.scad#constant-default_material_colour))
`label_solid_background` | generate a solid label background, useful for mmu (default
`[`default_label_solid_background`](base_bgtk.scad#constant-default_label_solid_background))`
`label_background_colour` | the colour of the label background (default [`default_label_background_colour`](base_bgtk.scad#constant-default_label_background_colour))

**Example 1:** 

<img align="left" alt="SlidingCatchBoxLidWithLabel() Example 1" src="images/sliding_catch_box/slidingcatchboxlidwithlabel.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    SlidingCatchBoxLidWithLabel(100, 50, text_width = 70, text_height = 20, text_str = "Frog");

---

