# LibFile: tesselations.scad

This file has all the modules needed to make a variety of tesselations.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`EscherLizardSingle()`](#module-escherlizardsingle)
- [`EscherLizardTriangle()`](#functionmodule-escherlizardtriangle)
- [`HexagonalTesselationTriangle()`](#module-hexagonaltesselationtriangle)
- [`EscherLizardSingleOutline()`](#module-escherlizardsingleoutline)
- [`EscherLizardRepeatAtLocation()`](#functionmodule-escherlizardrepeatatlocation)
- [`EscherLizardRepeat()`](#module-escherlizardrepeat)
- [`HexagonTesselationRepeatAtLocation()`](#functionmodule-hexagontesselationrepeatatlocation)
- [`HexagonTesselationRepeat()`](#module-hexagontesselationrepeat)
- [`TriangleTesselationRepeatAtLocation()`](#module-triangletesselationrepeatatlocation)
- [`TriangleTesselationRepeat()`](#module-triangletesselationrepeat)
- [`VoronoiPoints()`](#function-voronoipoints)
- [`NormalizeVector()`](#function-normalizevector)
- [`Vornonoi()`](#functionmodule-vornonoi)
- [`HexagonalTesselationGenerateEdge()`](#function-hexagonaltesselationgenerateedge)
- [`HexagonalTesselation()`](#functionmodule-hexagonaltesselation)
- [`SquareTesselation()`](#functionmodule-squaretesselation)
- [`EscherLizardHexTesselation()`](#function-escherlizardhextesselation)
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


### Module: EscherLizardSingle()

**Description:** 

Creates a single escher lizard.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the lizard

**Example 1:** 

<img align="left" alt="EscherLizardSingle() Example 1" src="images/tesselations/escherlizardsingle.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardSingle(size=20);

<br clear="all" /><br/>

---

### Function/Module: EscherLizardTriangle()

**Description:** 

Makes the triangle that can be used to fill in the escher lizard
tesselation in a wider group.  This will not need to be
rotated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size the hex
`outer_offset`       | how much padding on the outside

**Example 1:** 

<img align="left" alt="EscherLizardTriangle() Example 1" src="images/tesselations/escherlizardtriangle.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardTriangle(size=20, thickness=2);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="EscherLizardTriangle() Example 2" src="images/tesselations/escherlizardtriangle_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardTriangle(size=20, thickness=2, outer_offset=0.1);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="EscherLizardTriangle() Example 3" src="images/tesselations/escherlizardtriangle_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardTriangle(size=20);

<br clear="all" /><br/>

---

### Module: HexagonalTesselationTriangle()

**Description:** 

Makes the triangle that can be used to fill in the hexagonal
tesselation in a wider group.  This will not need to be
rotated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size the hex

---

### Module: EscherLizardSingleOutline()

**Description:** 

Creates a single escher lizard with an outline.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the lizard
`thickness`          | the thickness to use

**Example 1:** 

<img align="left" alt="EscherLizardSingleOutline() Example 1" src="images/tesselations/escherlizardsingleoutline.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardSingleOutline(size=20, thickness=1);

<br clear="all" /><br/>

---

### Function/Module: EscherLizardRepeatAtLocation()

**Description:** 

Used to create an escher lizard at a specific spot in a grid given an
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

<img align="left" alt="EscherLizardRepeatAtLocation() Example 1" src="images/tesselations/escherlizardrepeatatlocation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardRepeatAtLocation(x=0, y=0, size=20, thickness=1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="EscherLizardRepeatAtLocation() Example 2" src="images/tesselations/escherlizardrepeatatlocation_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    EscherLizardRepeatAtLocation(x=0, y=0, size=20, thickness=1, outer_offset=0.1);

---

### Module: EscherLizardRepeat()

**Description:** 

Creates an escher lizard blob that can be repeated.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`rows`               | number of rows to generate
`cols`               | number of columns to generate
`size`               | the size of the lizard
`thickness`          | the thickness of the lines
`outer_offset`       | offset for the outer edge

**Example 1:** 

<img align="left" alt="EscherLizardRepeat() Example 1" src="images/tesselations/escherlizardrepeat.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    EscherLizardRepeat(rows=4, cols=4, size=20, thickness=1);

<br clear="all" /><br/>

---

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

**Example 1:** 

<img align="left" alt="HexagonTesselationRepeatAtLocation() Example 1" src="images/tesselations/hexagontesselationrepeatatlocation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    HexagonTesselationRepeatAtLocation(x=0, y=0, size=20,
       pts=EscherLizardTriangle(size=20, thickness=1));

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
        EscherLizardTriangle(size=20, thickness=1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="HexagonTesselationRepeat() Example 2" src="images/tesselations/hexagontesselationrepeat_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    HexagonTesselationRepeat(rows=4, cols=4, size=20)
        RhombiTriHexagonal(40); // need to double this since not using a triangle

---

### Module: TriangleTesselationRepeatAtLocation()

**Description:** 

Used to create a triangle tesselation at a specific spot in a grid given an
x and a y location.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`x`                  | the x location to generate at
`y`                  | the y location to generate at
`size`               | the size of the triangle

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

### Function: VoronoiPoints()

**Description:** 

Generates a set of Voronoi points to use in the system to make
the nice voronoi pattern.

---

### Function: NormalizeVector()

**Description:** 

Normalizes the vector to a size of 1, but keeps the relative sizes.

---

### Function/Module: Vornonoi()

**Description:** 

Creates a voronoi pattern to use on lids (and elsewhere).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the space to fill
`length`             | length of the space to fill
`thickness`          | thickness of the gaps between the shapes
`corner_size`        | how much rounding to use in the corners
`cellsize`           | the size of the cells in the space
`seed`               | the seed to use for the random number (degault [default\_voronoi\_seed](base_bgtk.scad#constant-default_voronoi_seed))
`allowable`          | how much space to randomize within the cell

**Example 1:** 

<img align="left" alt="Vornonoi() Example 1" src="images/tesselations/vornonoi.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    Voronoi(width=100, length=100, thickness=1.5);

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

---

### Function: EscherLizardHexTesselation()

**Description:** 

A hex tesselation of the esched lizard, this can be rotated and used
to fill in hex spaces when doing tesselations.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`thickness`          | thickness of the lines
`outer_offset`       | extra space to put around the shape
`radius`             | the radius of the hex to use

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

---

