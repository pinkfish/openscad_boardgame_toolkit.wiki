# LibFile: tesselations.scad

This file has all the modules needed to make a variety of tesselations.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`HexagonTesselationRepeatAtLocation()`](#functionmodule-hexagontesselationrepeatatlocation)
- [`HexagonTesselationRepeat()`](#module-hexagontesselationrepeat)
- [`TriangleTesselationRepeatAtLocation()`](#functionmodule-triangletesselationrepeatatlocation)
- [`TriangleTesselationRepeat()`](#module-triangletesselationrepeat)
- [`HexagonalTesselationGenerateEdge()`](#function-hexagonaltesselationgenerateedge)
- [`HexagonalTesselation()`](#functionmodule-hexagonaltesselation)
- [`SquareTesselation()`](#functionmodule-squaretesselation)
- [`TESSELATION_LINE_NORMAL`](#constant-tesselation_line_normal)
- [`TESSELATION_LINE_FLIPPED`](#constant-tesselation_line_flipped)
- [`TESSELATION_LINE_SYMETRIC`](#constant-tesselation_line_symetric)
- [`TesselationSideLine()`](#function-tesselationsideline)
- [`TesselationPolygon()`](#function-tesselationpolygon)
- [`TesselationDrop()`](#functionmodule-tesselationdrop)
- [`TesselationLeaf()`](#module-tesselationleaf)
- [`TesselationLeafOutline()`](#functionmodule-tesselationleafoutline)
- [`TesselationLeafOutlineMakePolygon()`](#function-tesselationleafoutlinemakepolygon)
- [`TesselationLeafOutlineMakeVeins()`](#function-tesselationleafoutlinemakeveins)
- [`TesselationLeafOutlineThree()`](#functionmodule-tesselationleafoutlinethree)
- [`DeltoidTrihexagonalTiling()`](#functionmodule-deltoidtrihexagonaltiling)
- [`DeltoidTrihexagonalTilingGetPoints()`](#function-deltoidtrihexagonaltilinggetpoints)
- [`DeltoidTrihexagonalTilingInnerParts()`](#function-deltoidtrihexagonaltilinginnerparts)
- [`HalfRegularHexagon()`](#functionmodule-halfregularhexagon)
- [`RhombiTriHexagonal()`](#functionmodule-rhombitrihexagonal)
- [`TesselationPegasus()`](#module-tesselationpegasus)


### Function/Module: HexagonTesselationRepeatAtLocation()

**Description:** 

Used to create a hexagonal tesselation at a specific spot in a grid given an
x and a y location.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`x`                  | the x location to generate at
`y`                  | the y location to generate at
`size`               | the size of the hex
`pts`                | the points (function only)

**Example 1:** 

<img align="left" alt="HexagonTesselationRepeatAtLocation() Example 1" src="images/tesselations/hexagontesselationrepeatatlocation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    HexagonTesselationRepeatAtLocation(x=0, y=0, size=20)
       LizardTriangle(size=20, thickness=1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="HexagonTesselationRepeatAtLocation() Example 2" src="images/tesselations/hexagontesselationrepeatatlocation_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(HexagonTesselationRepeatAtLocation(x=0, y=0, size=20,
       pts=LizardTriangle(size=20, thickness=1)));

<br clear="all" /><br/>

---

### Module: HexagonTesselationRepeat()

**Description:** 

Creates any hexagonal tesselation spaced correctly, using the triangle layout.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`rows`               | number of rows to generate
`cols`               | number of columns to generate
`size`               | the size of the tesselation

**Example 1:** 

<img align="left" alt="HexagonTesselationRepeat() Example 1" src="images/tesselations/hexagontesselationrepeat.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    HexagonTesselationRepeat(rows=4, cols=4, size=20)
        LizardTriangle(size=20, thickness=1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="HexagonTesselationRepeat() Example 2" src="images/tesselations/hexagontesselationrepeat_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    HexagonTesselationRepeat(rows=4, cols=4, size=20)
        RhombiTriHexagonal(40); // need to double this since not using a triangle

---

### Function/Module: TriangleTesselationRepeatAtLocation()

**Description:** 

Creates any hexagonal tesselation spaced correctly, using the triangle layout.
x = the x location to generate at
y = the y location to generate at
size = the size of the triangle

**Example 1:** 

<img align="left" alt="TriangleTesselationRepeatAtLocation() Example 1" src="images/tesselations/triangletesselationrepeatatlocation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TriangleTesselationRepeatAtLocation(x=0, y=0, size=20)
        LizardTriangle(size=20, thickness=1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="TriangleTesselationRepeatAtLocation() Example 2" src="images/tesselations/triangletesselationrepeatatlocation_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(TriangleTesselationRepeatAtLocation(x=0, y=0, size=20,
        pts=LizardTriangle(size=20, thickness=1)));

<br clear="all" /><br/>

---

### Module: TriangleTesselationRepeat()

**Description:** 

Creates any triangle tesselation spaced correctly.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`rows`               | number of rows to generate
`cols`               | number of columns to generate
`size`               | the size of the tesselation

**Example 1:** 

<img align="left" alt="TriangleTesselationRepeat() Example 1" src="images/tesselations/triangletesselationrepeat.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TriangleTesselationRepeat(rows=4, cols=4, size=20)
        HalfRegularHexagon(20);

<br clear="all" /><br/>

---

### Function: HexagonalTesselationGenerateEdge()

**Description:** 

Internal helper for the hexagonal tesselation generation to setup an edge.

---

### Function/Module: HexagonalTesselation()

**Description:** 

Make a tessealation around a hex.  It will distort the sides using
the input sets for each side.  Each goes from -0.5 - 0.5 in the x
direction using the set of points to create the line.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`points`             | set of three lines to use as points on the hex.
`radius`             | the radius of the hex.

**Example 1:** 

<img align="left" alt="HexagonalTesselation() Example 1" src="images/tesselations/hexagonaltesselation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    HexagonalTesselation(
      points=[
        [[-0.5, 0], [0, 0.2], [0.5, 0]],
        [[-0.5, 0], [0, -0.2], [0.5, 0]],
        [[-0.5, 0], [0.3, 0.2], [0.5, 0]],
      ]
    );

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="HexagonalTesselation() Example 2" src="images/tesselations/hexagonaltesselation_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(HexagonalTesselation(
      points=[
        [[-0.5, 0], [0, 0.2], [0.5, 0]],
        [[-0.5, 0], [0, -0.2], [0.5, 0]],
        [[-0.5, 0], [0.3, 0.2], [0.5, 0]],
      ]
    ));

<br clear="all" /><br/>

---

### Function/Module: SquareTesselation()

**Description:** 

Make a tessealation around a square.  It will distort the sides using
the input sets this only needs two sides.  Each goes from -0.5 - 0.5 in the x
direction using the set of points to create the line.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`points`             | set of two lines to use as points on the square.
`size`               | the size of the square (width, length).
`thickness`          | the thickness of the outline, if non-0 adds an outline.
`outer_offset`       | how much to offset the edge by so it overlaps in a pattern, added to the outside.

**Example 1:** 

<img align="left" alt="SquareTesselation() Example 1" src="images/tesselations/squaretesselation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    SquareTesselation(
      points=[
        [[-0.5, 0], [0, 0.2], [0.5, 0]],
        [[-0.5, 0], [0, -0.2], [0.5, 0]],
      ],
      size=[20,20]
    );

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="SquareTesselation() Example 2" src="images/tesselations/squaretesselation_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    linear_extrude(height = 2)
    RegularPolygonGrid(
      width=20, rows=5, cols=5, spacing=0,
      shape_edges=4, aspect_ratio=1.0,
      space_width=20, space_length=20
    )
      SquareTesselation(
        points=[
          [[-0.5, 0], [0.2, 0.3], [0.5, 0]],
          [[-0.5, 0], [0.1, 0.2], [0.5, 0]],
        ],
        size=[20, 20], thickness=1, outer_offset=0.1
      );

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="SquareTesselation() Example 3" src="images/tesselations/squaretesselation_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(SquareTesselation(
      points=[
        [[-0.5, 0], [0, 0.2], [0.5, 0]],
        [[-0.5, 0], [0, -0.2], [0.5, 0]],
      ],
      size=[20,20]
    ));

<br clear="all" /><br/>

---

### Constant: TESSELATION\_LINE\_NORMAL

**Description:** 

Nothing changed with the line.

---

### Constant: TESSELATION\_LINE\_FLIPPED

**Description:** 

The line is flipped over.

---

### Constant: TESSELATION\_LINE\_SYMETRIC

**Description:** 

The line is flipped over half way through so each side matches.

---

### Function: TesselationSideLine()

**Description:** 

Do the tesselation from a side line.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`path`               | the path to point the side on
`side`               | the pattern to do with the side

---

### Function: TesselationPolygon()

**Description:** 

Do the tesselation for a whole polygon given lines and indexes.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`path`               | the path to point the side on
`side`               | the pattern to do with the side

---

### Function/Module: TesselationDrop()

**Description:** 

Creates a drop tesselation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the drop ([x,y])
`arc_offset`         | how wide the arc should be.
`thickness`          | the thickness of the wall (if non 0)
`outer_offset`       | the amount to add to the outside of the shape for layout
`arc_points`         | how many points on the arc

**Example 1:** 

<img align="left" alt="TesselationDrop() Example 1" src="images/tesselations/tesselationdrop.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationDrop(size = [20,20]);

<br clear="all" /><br/>

---

### Module: TesselationLeaf()

**Description:** 

A solid leaf for use with tesselations.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size of the leaf

**Example 1:** 

<img align="left" alt="TesselationLeaf() Example 1" src="images/tesselations/tesselationleaf.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationLeaf(40);

<br clear="all" /><br/>

---

### Function/Module: TesselationLeafOutline()

**Description:** 

A leaf outline for use with tesselations.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size of the leaf
`thickness`          | thickness of the sides
`with_veins`         | show veins in the leaf
`vein_thickness`     | how thick to make the veins in the leaf

**Example 1:** 

<img align="left" alt="TesselationLeafOutline() Example 1" src="images/tesselations/tesselationleafoutline.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationLeafOutline(40);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="TesselationLeafOutline() Example 2" src="images/tesselations/tesselationleafoutline_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationLeafOutline(40, with_veins=true);

<br clear="all" /><br/>

---

### Function: TesselationLeafOutlineMakePolygon()

**Description:** 

The internal piece to make a boundary for the leaf.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`section_height`     | height of the section
`section`            | the section

---

### Function: TesselationLeafOutlineMakeVeins()

**Description:** 

Make the veins for the leaf.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`calc_thickness`     | the thickness of the leaf
`section_height`     | height of the section
`section`            | the section
`calc_vein_thickness` | how thick to make the veins in the leaf

---

### Function/Module: TesselationLeafOutlineThree()

**Description:** 

A leaf outline for use with tesselations, this groups into three
to make layout a lot easier.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size of the leaf
`thickness`          | thickness of the sides
`with_veins`         | show veins in the leaf
`vein_thickness`     | how thick the veins in the lid are

**Example 1:** 

<img align="left" alt="TesselationLeafOutlineThree() Example 1" src="images/tesselations/tesselationleafoutlinethree.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationLeafOutlineThree(40);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="TesselationLeafOutlineThree() Example 2" src="images/tesselations/tesselationleafoutlinethree_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationLeafOutlineThree(40, with_veins=true);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="TesselationLeafOutlineThree() Example 3" src="images/tesselations/tesselationleafoutlinethree_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationLeafOutlineThree(40, thickness=2, with_veins=true);

<br clear="all" /><br/>

---

### Function/Module: DeltoidTrihexagonalTiling()

**Description:** 

A tesselation to use with the layout to make nice triangle layout hex
pattern.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size of the hex
`thickness`          | thickness of the sides
`outer_offset`       | how much to offset the outside edge
`kite`               | do a kite tiling

**Example 1:** 

<img align="left" alt="DeltoidTrihexagonalTiling() Example 1" src="images/tesselations/deltoidtrihexagonaltiling.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    DeltoidTrihexagonalTiling(20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="DeltoidTrihexagonalTiling() Example 2" src="images/tesselations/deltoidtrihexagonaltiling_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    DeltoidTrihexagonalTiling(20, kite=true);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="DeltoidTrihexagonalTiling() Example 3" src="images/tesselations/deltoidtrihexagonaltiling_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(DeltoidTrihexagonalTiling(20));

<br clear="all" /><br/>

---

### Function: DeltoidTrihexagonalTilingGetPoints()

**Description:** 

A interl part of the deltoid tesslation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`pts`                | the points to mess with
`thickness`          | thickness of the sides
`kite`               | do a kite tiling

---

### Function: DeltoidTrihexagonalTilingInnerParts()

**Description:** 

A interl part of the deltoid tesslation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`pts`                | the points to mess with
`thickness`          | thickness of the sides
`kite`               | do a kite tiling

---

### Function/Module: HalfRegularHexagon()

**Description:** 

A half regular hexagon to use with the layout to make nice layout.
This is actually based on a triangle tesselation with rotations

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size of the hex
`thickness`          | thickness of the sides
`outer_offset`       | how much to offset the outside edge

**Example 1:** 

<img align="left" alt="HalfRegularHexagon() Example 1" src="images/tesselations/halfregularhexagon.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    HalfRegularHexagon(20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="HalfRegularHexagon() Example 2" src="images/tesselations/halfregularhexagon_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(HalfRegularHexagon(20));

<br clear="all" /><br/>

---

### Function/Module: RhombiTriHexagonal()

**Description:** 

A rhombitrihexagon layout, which makes a nifty tesselation.
This is actually based on a triangle tesselation with rotations

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size of the hex
`thickness`          | thickness of the sides
`outer_offset`       | how much to offset the outside edge

**Example 1:** 

<img align="left" alt="RhombiTriHexagonal() Example 1" src="images/tesselations/rhombitrihexagonal.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    RhombiTriHexagonal(20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="RhombiTriHexagonal() Example 2" src="images/tesselations/rhombitrihexagonal_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(RhombiTriHexagonal(20));

<br clear="all" /><br/>

---

### Module: TesselationPegasus()

**Description:** 

Pegasus tesselation to use on the lids.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size of the hex
`thickness`          | thickness of the sides
`outer_offset`       | how much to offset the outside edge

**Example 1:** 

<img align="left" alt="TesselationPegasus() Example 1" src="images/tesselations/tesselationpegasus.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationPegasus(size=[20, 20]);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="TesselationPegasus() Example 2" src="images/tesselations/tesselationpegasus_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationPegasus(size=[30, 20], thickness=0.5);

<br clear="all" /><br/>

---

