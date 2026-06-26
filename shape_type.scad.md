# LibFile: shape\_type.scad

Used in the lids to generate shapes of specific types.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: Shapes](#section-shapes)
    - [`ShapeNeedsInnerControl()`](#function-shapeneedsinnercontrol)
    - [`ShapeByType()`](#module-shapebytype)


## Section: Shapes

Shapes to use in boxes and stuff.

### Function: ShapeNeedsInnerControl()

**Description:** 

If the specified shape needs inner control

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`shnape_type`        | the type of shape to check

---

### Module: ShapeByType()

**Description:** 

Creates shapes by a specific type to use in the lids.  This is pulled out so the shape creation
layout are handled independantly.

**Example 1:** 

<img align="left" alt="ShapeByType() Example 1" src="images/shape_type/shapebytype.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DENSE_HEX, shape_thickness = 2, shape_width = 10));

**Example 2:** 

<img align="left" alt="ShapeByType() Example 2" src="images/shape_type/shapebytype_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DENSE_HEX, shape_thickness = 1, shape_width = 14));

**Example 3:** 

<img align="left" alt="ShapeByType() Example 3" src="images/shape_type/shapebytype_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DENSE_HEX, shape_thickness = 1, shape_width = 11));

**Example 4:** 

<img align="left" alt="ShapeByType() Example 4" src="images/shape_type/shapebytype_4.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DENSE_TRIANGLE, shape_thickness = 2, shape_width = 10));

**Example 5:** 

<img align="left" alt="ShapeByType() Example 5" src="images/shape_type/shapebytype_5.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_CIRCLE, shape_thickness = 2, shape_width = 14));

**Example 6:** 

<img align="left" alt="ShapeByType() Example 6" src="images/shape_type/shapebytype_6.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_TRIANGLE, shape_thickness = 2, shape_width = 10));

**Example 7:** 

<img align="left" alt="ShapeByType() Example 7" src="images/shape_type/shapebytype_7.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_HEX, shape_thickness = 1, shape_width = 14));

**Example 8:** 

<img align="left" alt="ShapeByType() Example 8" src="images/shape_type/shapebytype_8.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_OCTOGON, shape_thickness = 1, shape_width = 16));

**Example 9:** 

<img align="left" alt="ShapeByType() Example 9" src="images/shape_type/shapebytype_9.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_OCTOGON, shape_thickness = 1, shape_width = 13, shape_aspect_ratio=1.25));

**Example 10:** 

<img align="left" alt="ShapeByType() Example 10" src="images/shape_type/shapebytype_10.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_OCTOGON, shape_thickness = 1, shape_width = 10.5, shape_aspect_ratio=1));

**Example 11:** 

<img align="left" alt="ShapeByType() Example 11" src="images/shape_type/shapebytype_11.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_SQUARE, shape_thickness = 2, shape_width = 11));

**Example 12:** 

<img align="left" alt="ShapeByType() Example 12" src="images/shape_type/shapebytype_12.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    default_lid_shape_rounding = 3;
    ShapeByType(MakeShapeObject(shape_type= SHAPE_TYPE_SQUARE, shape_thickness = 2, shape_width = 11));

**Example 13:** 

<img align="left" alt="ShapeByType() Example 13" src="images/shape_type/shapebytype_13.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_CLOUD, shape_thickness = 2, shape_width = 11));

**Example 14:** 

<img align="left" alt="ShapeByType() Example 14" src="images/shape_type/shapebytype_14.png" width="480" height="360">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_SUPERSHAPE, shape_thickness = 2));

**Example 15:** 

<img align="left" alt="ShapeByType() Example 15" src="images/shape_type/shapebytype_15.png" width="640" height="480">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_SUPERSHAPE, shape_thickness = 2, supershape_m1 = 12, supershape_m2 = 12,
        supershape_n1 = 1, supershape_b = 1.5, shape_width = 15));

**Example 16:** 

<img align="left" alt="ShapeByType() Example 16" src="images/shape_type/shapebytype_16.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    $polygon_grid_rows = 2;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R1, shape_thickness = 1, shape_width = 10));

**Example 17:** 

<img align="left" alt="ShapeByType() Example 17" src="images/shape_type/shapebytype_17.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_width = 50;
    $polygon_length = 50;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R2, shape_thickness = 1, shape_width = 10));

**Example 18:** 

<img align="left" alt="ShapeByType() Example 18" src="images/shape_type/shapebytype_18.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_width = 50;
    $polygon_length = 50;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R2, shape_thickness = 1, shape_width = 10, pentagon_first_angle_modifier=10));

**Example 19:** 

<img align="left" alt="ShapeByType() Example 19" src="images/shape_type/shapebytype_19.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R3, shape_thickness = 1, shape_width = 10));

**Example 20:** 

<img align="left" alt="ShapeByType() Example 20" src="images/shape_type/shapebytype_20.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R4, shape_thickness = 1, shape_width = 10));

**Example 21:** 

<img align="left" alt="ShapeByType() Example 21" src="images/shape_type/shapebytype_21.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R5, shape_thickness = 1, shape_width = 10));

**Example 22:** 

<img align="left" alt="ShapeByType() Example 22" src="images/shape_type/shapebytype_22.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R6, shape_thickness = 1, shape_width = 10));

**Example 23:** 

<img align="left" alt="ShapeByType() Example 23" src="images/shape_type/shapebytype_23.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R7, shape_thickness = 1, shape_width = 10));

**Example 24:** 

<img align="left" alt="ShapeByType() Example 24" src="images/shape_type/shapebytype_24.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R8, shape_thickness = 1, shape_width = 10));

**Example 25:** 

<img align="left" alt="ShapeByType() Example 25" src="images/shape_type/shapebytype_25.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R9, shape_thickness = 1, shape_width = 10));

**Example 26:** 

<img align="left" alt="ShapeByType() Example 26" src="images/shape_type/shapebytype_26.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R10, shape_thickness = 1, shape_width = 10));

**Example 27:** 

<img align="left" alt="ShapeByType() Example 27" src="images/shape_type/shapebytype_27.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R11, shape_thickness = 1, shape_width = 10));

**Example 28:** 

<img align="left" alt="ShapeByType() Example 28" src="images/shape_type/shapebytype_28.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R12, shape_thickness = 1, shape_width = 10));

**Example 29:** 

<img align="left" alt="ShapeByType() Example 29" src="images/shape_type/shapebytype_29.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R13, shape_thickness = 1, shape_width = 10));

**Example 30:** 

<img align="left" alt="ShapeByType() Example 30" src="images/shape_type/shapebytype_30.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R14, shape_thickness = 1, shape_width = 10));

**Example 31:** 

<img align="left" alt="ShapeByType() Example 31" src="images/shape_type/shapebytype_31.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENTAGON_R15, shape_thickness = 1, shape_width = 10));

**Example 32:** 

<img align="left" alt="ShapeByType() Example 32" src="images/shape_type/shapebytype_32.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_LIZARD, shape_thickness = 1, shape_width = 10));

**Example 33:** 

<img align="left" alt="ShapeByType() Example 33" src="images/shape_type/shapebytype_33.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_RHOMBI_TRI_HEXAGONAL, shape_thickness = 1, shape_width = 10));

**Example 34:** 

<img align="left" alt="ShapeByType() Example 34" src="images/shape_type/shapebytype_34.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_HALF_REGULAR_HEXAGON, shape_thickness = 1, shape_width = 20));

**Example 35:** 

<img align="left" alt="ShapeByType() Example 35" src="images/shape_type/shapebytype_35.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DROP, shape_thickness = 1, shape_width = 10));

**Example 36:** 

<img align="left" alt="ShapeByType() Example 36" src="images/shape_type/shapebytype_36.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_width = 100;
    $polygon_length = 100;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_VORONOI, shape_thickness = 1, shape_width = 10));

**Example 37:** 

<img align="left" alt="ShapeByType() Example 37" src="images/shape_type/shapebytype_37.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_width = 100;
    $polygon_length = 100;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENROSE_TILING_5, shape_thickness = 1, shape_width = 10));

**Example 38:** 

<img align="left" alt="ShapeByType() Example 38" src="images/shape_type/shapebytype_38.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_width = 100;
    $polygon_length = 100;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PENROSE_TILING_7, shape_thickness = 1, shape_width = 10));

**Example 39:** 

<img align="left" alt="ShapeByType() Example 39" src="images/shape_type/shapebytype_39.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DELTOID_TRIHEXAGONAL, shape_thickness = 1, shape_width = 10));

**Example 40:** 

<img align="left" alt="ShapeByType() Example 40" src="images/shape_type/shapebytype_40.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_DELTOID_TRIHEXAGONAL_KITE, shape_thickness = 1, shape_width = 10));

**Example 41:** 

<img align="left" alt="ShapeByType() Example 41" src="images/shape_type/shapebytype_41.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_x = 0;
    $polygon_y = 0;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_PEGASUS, shape_thickness = 1, shape_width = 25));

**Example 42:** 

<img align="left" alt="ShapeByType() Example 42" src="images/shape_type/shapebytype_42.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_width = 100;
    $polygon_length = 100;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_GOOSE, shape_thickness = 1, shape_width = 25));

**Example 43:** 

<img align="left" alt="ShapeByType() Example 43" src="images/shape_type/shapebytype_43.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_width = 100;
    $polygon_length = 100;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_CHICKEN, shape_thickness = 1, shape_width = 25));

**Example 44:** 

<img align="left" alt="ShapeByType() Example 44" src="images/shape_type/shapebytype_44.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_width = 100;
    $polygon_length = 100;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_SHEEP, shape_thickness = 1, shape_width = 25));

**Example 45:** 

<img align="left" alt="ShapeByType() Example 45" src="images/shape_type/shapebytype_45.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_width = 101;
    $polygon_length = 100;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_BIRD, shape_thickness = 1, shape_width = 25));

**Example 46:** 

<img align="left" alt="ShapeByType() Example 46" src="images/shape_type/shapebytype_46.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    $polygon_width = 101;
    $polygon_length = 100;
    ShapeByType(MakeShapeObject(shape_type = SHAPE_TYPE_FLYING_BIRD, shape_thickness = 1, shape_width = 25));

---

