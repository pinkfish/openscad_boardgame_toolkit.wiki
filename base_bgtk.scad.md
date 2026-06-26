# LibFile: base\_bgtk.scad

This file has all the modules needed to generate varioius inserts
for board games.  It makes the generation of the inserts simpler by
creating a number of useful base modules for making boxes and lids
of various types specific to board game inserts.  Specifically it
makes tabbed lids and sliding lids easily.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`m_piece_wiggle_room`](#constant-m_piece_wiggle_room)
- [`default_lid_thickness`](#constant-default_lid_thickness)
- [`default_wall_thickness`](#constant-default_wall_thickness)
- [`default_floor_thickness`](#constant-default_floor_thickness)
- [`default_stackable_thickness`](#constant-default_stackable_thickness)
- [`default_print_in_place_offset`](#constant-default_print_in_place_offset)
- [`default_slicing_layer_height`](#constant-default_slicing_layer_height)
- [`default_hinge_hole_diameter`](#constant-default_hinge_hole_diameter)
- [`default_hinge_pin_slop`](#constant-default_hinge_pin_slop)
- [`default_hinge_thickness`](#constant-default_hinge_thickness)
- [`default_voronoi_seed`](#constant-default_voronoi_seed)
- [`default_material_colour`](#constant-default_material_colour)
- [`default_label_colour`](#constant-default_label_colour)
- [`default_label_background_colour`](#constant-default_label_background_colour)
- [`default_positive_colour`](#constant-default_positive_colour)
- [`DefaultValue()`](#function-defaultvalue)
- [`SHAPE_TYPE_DENSE_HEX`](#constant-shape_type_dense_hex)
- [`SHAPE_TYPE_DENSE_TRIANGLE`](#constant-shape_type_dense_triangle)
- [`SHAPE_TYPE_CIRCLE`](#constant-shape_type_circle)
- [`SHAPE_TYPE_HEX`](#constant-shape_type_hex)
- [`SHAPE_TYPE_OCTOGON`](#constant-shape_type_octogon)
- [`SHAPE_TYPE_TRIANGLE`](#constant-shape_type_triangle)
- [`SHAPE_TYPE_NONE`](#constant-shape_type_none)
- [`SHAPE_TYPE_SQUARE`](#constant-shape_type_square)
- [`SHAPE_TYPE_SUPERSHAPE`](#constant-shape_type_supershape)
- [`SHAPE_TYPE_HILBERT`](#constant-shape_type_hilbert)
- [`SHAPE_TYPE_CLOUD`](#constant-shape_type_cloud)
- [`SHAPE_TYPE_PENTAGON_R1`](#constant-shape_type_pentagon_r1)
- [`SHAPE_TYPE_PENTAGON_R2`](#constant-shape_type_pentagon_r2)
- [`SHAPE_TYPE_PENTAGON_R3`](#constant-shape_type_pentagon_r3)
- [`SHAPE_TYPE_PENTAGON_R4`](#constant-shape_type_pentagon_r4)
- [`SHAPE_TYPE_PENTAGON_R5`](#constant-shape_type_pentagon_r5)
- [`SHAPE_TYPE_PENTAGON_R6`](#constant-shape_type_pentagon_r6)
- [`SHAPE_TYPE_PENTAGON_R7`](#constant-shape_type_pentagon_r7)
- [`SHAPE_TYPE_PENTAGON_R8`](#constant-shape_type_pentagon_r8)
- [`SHAPE_TYPE_PENTAGON_R9`](#constant-shape_type_pentagon_r9)
- [`SHAPE_TYPE_PENTAGON_R10`](#constant-shape_type_pentagon_r10)
- [`SHAPE_TYPE_PENTAGON_R11`](#constant-shape_type_pentagon_r11)
- [`SHAPE_TYPE_PENTAGON_R12`](#constant-shape_type_pentagon_r12)
- [`SHAPE_TYPE_PENTAGON_R13`](#constant-shape_type_pentagon_r13)
- [`SHAPE_TYPE_PENTAGON_R14`](#constant-shape_type_pentagon_r14)
- [`SHAPE_TYPE_PENTAGON_R15`](#constant-shape_type_pentagon_r15)
- [`SHAPE_TYPE_LIZARD`](#constant-shape_type_lizard)
- [`SHAPE_TYPE_VORONOI`](#constant-shape_type_voronoi)
- [`SHAPE_TYPE_LEAF`](#constant-shape_type_leaf)
- [`SHAPE_TYPE_LEAF_VEINS`](#constant-shape_type_leaf_veins)
- [`SHAPE_TYPE_DROP`](#constant-shape_type_drop)
- [`SHAPE_TYPE_DELTOID_TRIHEXAGONAL`](#constant-shape_type_deltoid_trihexagonal)
- [`SHAPE_TYPE_DELTOID_TRIHEXAGONAL_KITE`](#constant-shape_type_deltoid_trihexagonal_kite)
- [`SHAPE_TYPE_HALF_REGULAR_HEXAGON`](#constant-shape_type_half_regular_hexagon)
- [`SHAPE_TYPE_RHOMBI_TRI_HEXAGONAL`](#constant-shape_type_rhombi_tri_hexagonal)
- [`SHAPE_TYPE_PENROSE_TILING_5`](#constant-shape_type_penrose_tiling_5)
- [`SHAPE_TYPE_PENROSE_TILING_7`](#constant-shape_type_penrose_tiling_7)
- [`SHAPE_TYPE_PEGASUS`](#constant-shape_type_pegasus)
- [`SHAPE_TYPE_GOOSE`](#constant-shape_type_goose)
- [`SHAPE_TYPE_CHICKEN`](#constant-shape_type_chicken)
- [`SHAPE_TYPE_SHEEP`](#constant-shape_type_sheep)
- [`SHAPE_TYPE_BIRD`](#constant-shape_type_bird)
- [`SHAPE_TYPE_FLYING_BIRD`](#constant-shape_type_flying_bird)
- [`CATCH_NONE`](#constant-catch_none)
- [`CATCH_SHORT`](#constant-catch_short)
- [`CATCH_LONG`](#constant-catch_long)
- [`CATCH_ALL`](#constant-catch_all)
- [`CATCH_BUMPS_SHORT`](#constant-catch_bumps_short)
- [`CATCH_BUMPS_LONG`](#constant-catch_bumps_long)
- [`LABEL_TYPE_FRAMED`](#constant-label_type_framed)
- [`LABEL_TYPE_FRAMED_SOLID`](#constant-label_type_framed_solid)
- [`LABEL_TYPE_FRAMED_SHORT`](#constant-label_type_framed_short)
- [`LABEL_TYPE_FRAMED_SHORT_SOLID`](#constant-label_type_framed_short_solid)
- [`LABEL_TYPE_FRAMELESS_ANGLE`](#constant-label_type_frameless_angle)
- [`LABEL_TYPE_FRAMELESS`](#constant-label_type_frameless)
- [`LABEL_TYPE_FRAMELESS_SHORT`](#constant-label_type_frameless_short)
- [`default_label_font`](#constant-default_label_font)
- [`default_label_solid_background`](#constant-default_label_solid_background)
- [`default_label_type`](#constant-default_label_type)
- [`DifferenceWithOffset()`](#module-differencewithoffset)


### Constant: m\_piece\_wiggle\_room

**Description:** 

How many mm to use as gaps for when things join.

---

### Constant: default\_lid\_thickness

**Description:** 

The default lid thickness for all boxes.

---

### Constant: default\_wall\_thickness

**Description:** 

The default wall thickness for all boxes.

---

### Constant: default\_floor\_thickness

**Description:** 

The default lid thickness for all boxes.

---

### Constant: default\_stackable\_thickness

**Description:** 

The default thickness of the stackable part of the box.

---

### Constant: default\_print\_in\_place\_offset

**Description:** 

The default offset to use when printing in place.

---

### Constant: default\_slicing\_layer\_height

---

### Constant: default\_hinge\_hole\_diameter

---

### Constant: default\_hinge\_pin\_slop

---

### Constant: default\_hinge\_thickness

---

### Constant: default\_voronoi\_seed

---

### Constant: default\_material\_colour

**Description:** 

The default colour to use for material when making boxes.

---

### Constant: default\_label\_colour

**Description:** 

The default colour to use for the label when making boxes.

---

### Constant: default\_label\_background\_colour

**Description:** 

The default colour to use for the label background when making boxes.

---

### Constant: default\_positive\_colour

**Description:** 

The default colour to use for postivie pieces.

---

### Function: DefaultValue()

**Description:** 

Figures out the value, uses the input if it is not undefined, default if it is undefined.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`input`              | input value to check, only used if not undefined
`default`            | default value to use, only used if the input is undefined.

---

### Constant: SHAPE\_TYPE\_DENSE\_HEX

**Description:** 

Creates a shape with a dense hexes, so they overlap.

---

### Constant: SHAPE\_TYPE\_DENSE\_TRIANGLE

**Description:** 

Creates a shape with a dense triangles, so they overlap.

---

### Constant: SHAPE\_TYPE\_CIRCLE

**Description:** 

Creates a shape with a circles.

---

### Constant: SHAPE\_TYPE\_HEX

**Description:** 

Creates a shape with a hexes.

---

### Constant: SHAPE\_TYPE\_OCTOGON

**Description:** 

Creates a shape with a octogons.

---

### Constant: SHAPE\_TYPE\_TRIANGLE

**Description:** 

Creates a shape with a triangle.

---

### Constant: SHAPE\_TYPE\_NONE

**Description:** 

Empty shape, no space filling.

---

### Constant: SHAPE\_TYPE\_SQUARE

**Description:** 

Layout a nice set of squares.

---

### Constant: SHAPE\_TYPE\_SUPERSHAPE

**Description:** 

Makes a nice [Superformula](https://en.wikipedia.org/wiki/Superformula) shape.

---

### Constant: SHAPE\_TYPE\_HILBERT

**Description:** 

Layout a nice hilbert curve.

---

### Constant: SHAPE\_TYPE\_CLOUD

**Description:** 

Makes a nice cloud shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R1

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R2

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R3

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R4

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R5

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R6

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R7

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R8

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R9

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R10

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R11

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R12

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R13

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R14

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_PENTAGON\_R15

**Description:** 

Makes a nice repeating pentagon shape.

---

### Constant: SHAPE\_TYPE\_LIZARD

**Description:** 

Makes a nice repeating lizard shape.

---

### Constant: SHAPE\_TYPE\_VORONOI

**Description:** 

Make a lid with a voronoi layout.

---

### Constant: SHAPE\_TYPE\_LEAF

**Description:** 

Make a lid with a voronoi layout.

---

### Constant: SHAPE\_TYPE\_LEAF\_VEINS

**Description:** 

Make a shape with leaf veins, use a wider shape for this it will take
forever to render.

---

### Constant: SHAPE\_TYPE\_DROP

**Description:** 

Make a shape that looks a bit like a drop and rendered as a tesselation.

---

### Constant: SHAPE\_TYPE\_DELTOID\_TRIHEXAGONAL

**Description:** 

Make a shape that is a deltoid trihexagon.

---

### Constant: SHAPE\_TYPE\_DELTOID\_TRIHEXAGONAL\_KITE

**Description:** 

Make a shape that is a deltoid trihexagon with kiting.

---

### Constant: SHAPE\_TYPE\_HALF\_REGULAR\_HEXAGON

**Description:** 

Make a shap0e that is a regular hexagon.

---

### Constant: SHAPE\_TYPE\_RHOMBI\_TRI\_HEXAGONAL

**Description:** 

Make a shape that is a rhombitrihexagon.

---

### Constant: SHAPE\_TYPE\_PENROSE\_TILING\_5

**Description:** 

Make a shape that is a penrose tiling.

---

### Constant: SHAPE\_TYPE\_PENROSE\_TILING\_7

**Description:** 

Make a shape that is a penrose tiling.

---

### Constant: SHAPE\_TYPE\_PEGASUS

**Description:** 

Make a shape that is a pegasus tesselation.

---

### Constant: SHAPE\_TYPE\_GOOSE

**Description:** 

Make a shape that is a goose tesselation.

---

### Constant: SHAPE\_TYPE\_CHICKEN

**Description:** 

Make a nice chicken shape.

---

### Constant: SHAPE\_TYPE\_SHEEP

**Description:** 

Make a nice sheep shape.

---

### Constant: SHAPE\_TYPE\_BIRD

**Description:** 

Make a nice bird shape.

---

### Constant: SHAPE\_TYPE\_FLYING\_BIRD

**Description:** 

Make a nice flying bird shape.

---

### Constant: CATCH\_NONE

**Description:** 

No catch associated with the lid.

---

### Constant: CATCH\_SHORT

**Description:** 

Catch on the shortest side, wedge style

---

### Constant: CATCH\_LONG

**Description:** 

Catch on the longest side, wedge style.

---

### Constant: CATCH\_ALL

**Description:** 

Catch on the all sides, wedge style.

---

### Constant: CATCH\_BUMPS\_SHORT

**Description:** 

Small bumbs on the side of the box to hold the lid in place, not a wedge.

---

### Constant: CATCH\_BUMPS\_LONG

**Description:** 

Small bumbs on the side of the box to hold the lid in place, not a wedge.

---

### Constant: LABEL\_TYPE\_FRAMED

**Description:** 

The label framed inside a box, with a striped background.

---

### Constant: LABEL\_TYPE\_FRAMED\_SOLID

**Description:** 

The label framed inside a box, with a solid background.

---

### Constant: LABEL\_TYPE\_FRAMED\_SHORT

**Description:** 

The label framed inside a box, with a stripedbackground
on the short length.

---

### Constant: LABEL\_TYPE\_FRAMED\_SHORT\_SOLID

**Description:** 

The label framed inside a box, with a solid background
on the short length.

---

### Constant: LABEL\_TYPE\_FRAMELESS\_ANGLE

**Description:** 

The label on an angle across the lid.

---

### Constant: LABEL\_TYPE\_FRAMELESS

**Description:** 

The label across the lid on the long lenfth.

---

### Constant: LABEL\_TYPE\_FRAMELESS\_SHORT

**Description:** 

The label across the lid on the short length.

---

### Constant: default\_label\_font

**Description:** 

The default font to use for labels

---

### Constant: default\_label\_solid\_background

**Description:** 

The default to use if the label should have a solid background or not.

---

### Constant: default\_label\_type

**Description:** 

The detault type of label to use for all the lids.

---

### Module: DifferenceWithOffset()

**Description:** 

Helper function that does an offset with the size inside the difference of the object
makes it easier for constructing outlines.  If the offset is 0 does a solid shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`offset`             | how much of an offset, -ve is inside the shape, +ve is outside the shape.

---

