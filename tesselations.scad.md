# LibFile: tesselations.scad

This file has all the modules needed to make a variety of tesselations.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`LizardSingle()`](#module-lizardsingle)
- [`LizardTriangle()`](#functionmodule-lizardtriangle)
- [`HexagonalTesselationTriangle()`](#functionmodule-hexagonaltesselationtriangle)
- [`LizardSingleOutline()`](#module-lizardsingleoutline)
- [`LizardRepeatAtLocation()`](#functionmodule-lizardrepeatatlocation)
- [`LizardRepeat()`](#module-lizardrepeat)
- [`HexagonTesselationRepeatAtLocation()`](#functionmodule-hexagontesselationrepeatatlocation)
- [`HexagonTesselationRepeat()`](#module-hexagontesselationrepeat)
- [`TriangleTesselationRepeatAtLocation()`](#functionmodule-triangletesselationrepeatatlocation)
- [`TriangleTesselationRepeat()`](#module-triangletesselationrepeat)
- [`VoronoiPoints()`](#function-voronoipoints)
- [`NormalizeVector()`](#function-normalizevector)
- [`Vornonoi()`](#functionmodule-vornonoi)
- [`HexagonalTesselationGenerateEdge()`](#function-hexagonaltesselationgenerateedge)
- [`HexagonalTesselation()`](#functionmodule-hexagonaltesselation)
- [`SquareTesselation()`](#functionmodule-squaretesselation)
- [`LizardHexTesselation()`](#functionmodule-lizardhextesselation)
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
- [`TesselationGoose()`](#module-tesselationgoose)
- [`MakeTesselationKite()`](#function-maketesselationkite)
- [`MakeTesselationKiteHexagon()`](#module-maketesselationkitehexagon)
- [`TesselationChickenHex()`](#module-tesselationchickenhex)
- [`TesselationHexKiteAtLocation()`](#module-tesselationhexkiteatlocation)
- [`TesselationHexKiteArea()`](#module-tesselationhexkitearea)
- [`TesselationGooseBlock()`](#module-tesselationgooseblock)
- [`TesselationGooseGrid()`](#module-tesselationgoosegrid)
- [`TesselationGooseArea()`](#module-tesselationgoosearea)
- [`QuadrilateralCoords()`](#function-quadrilateralcoords)
- [`TesselationSideLine()`](#function-tesselationsideline)
- [`TesselationFromQuadradicPoints()`](#function-tesselationfromquadradicpoints)


### Module: LizardSingle()

**Description:** 

Creates a single  lizard.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the lizard

**Example 1:** 

<img align="left" alt="LizardSingle() Example 1" src="images/tesselations/lizardsingle.png" width="320" height="240">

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

<img align="left" alt="LizardTriangle() Example 1" src="images/tesselations/lizardtriangle.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardTriangle(size=20, thickness=2);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="LizardTriangle() Example 2" src="images/tesselations/lizardtriangle_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardTriangle(size=20, thickness=2, outer_offset=0.1);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="LizardTriangle() Example 3" src="images/tesselations/lizardtriangle_3.png" width="320" height="240">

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

<img align="left" alt="HexagonalTesselationTriangle() Example 1" src="images/tesselations/hexagonaltesselationtriangle.png" width="320" height="240">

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

<img align="left" alt="LizardSingleOutline() Example 1" src="images/tesselations/lizardsingleoutline.png" width="320" height="240">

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

<img align="left" alt="LizardRepeatAtLocation() Example 1" src="images/tesselations/lizardrepeatatlocation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardRepeatAtLocation(x=0, y=0, size=20, thickness=1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="LizardRepeatAtLocation() Example 2" src="images/tesselations/lizardrepeatatlocation_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    LizardRepeatAtLocation(x=0, y=0, size=20, thickness=1, outer_offset=0.1);

**Example 3:** 

<img align="left" alt="LizardRepeatAtLocation() Example 3" src="images/tesselations/lizardrepeatatlocation_3.png" width="320" height="240">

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

<img align="left" alt="LizardRepeat() Example 1" src="images/tesselations/lizardrepeat.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardRepeat(rows=4, cols=4, size=20, thickness=1);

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

**Example 2:** 

<img align="left" alt="Vornonoi() Example 2" src="images/tesselations/vornonoi_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(Voronoi(width=100, length=100, thickness=1.5));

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

<img align="left" alt="LizardHexTesselation() Example 1" src="images/tesselations/lizardhextesselation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    LizardHexTesselation(radius=29);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="LizardHexTesselation() Example 2" src="images/tesselations/lizardhextesselation_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    region(LizardHexTesselation(radius=29));

<br clear="all" /><br/>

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

### Module: TesselationGoose()

**Description:** 

The nice goose shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`flip`               | flip the tail end
`size`               | size of the hex
`thickness`          | thickness of the sides

**Example 1:** 

<img align="left" alt="TesselationGoose() Example 1" src="images/tesselations/tesselationgoose.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGoose(size=20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="TesselationGoose() Example 2" src="images/tesselations/tesselationgoose_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGoose(size=20, thickness=0.5);

<br clear="all" /><br/>

---

### Function: MakeTesselationKite()

**Description:** 

Make a kite tesselation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | length of the kite
`side1`              | the line for the one side, [-0.5, x] - [0.5, x]
`side2`              | the line for the one side, [-0.5, x] - [0.5, x]

**Example 1:** 

    include <boardgame_toolkit.scad>
    polygon(MakeTesselationKite(
      size=20,
      [[-0.5, 0], [0.3, 0.25], [0.5, 0]],
      [[-0.5, 0], [0.3, 0.25], [0.5, 0]]
    ))

<br clear="all" /><br/>

---

### Module: MakeTesselationKiteHexagon()

**Description:** 


**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | length of the kite
`side1`              | the line for the one side, [-0.5, x] - [0.5, x]
`side2`              | the line for the one side, [-0.5, x] - [0.5, x]

**Example 1:** 

<img align="left" alt="MakeTesselationKiteHexagon() Example 1" src="images/tesselations/maketesselationkitehexagon.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    MakeTesselationKiteHexagon(
      size=20,
      [[-0.5, 0], [0.3, 0.25], [0.5, 0]],
      [[-0.5, 0], [0.3, 0.25], [0.5, 0]],
      thickness=2,
      outer_offset=0.1
    );

<br clear="all" /><br/>

---

### Module: TesselationChickenHex()

**Description:** 

Make a chicken hex from a kite tesselation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | length of the chicken

**Example 1:** 

<img align="left" alt="TesselationChickenHex() Example 1" src="images/tesselations/tesselationchickenhex.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationChickenHex(size=20);

<br clear="all" /><br/>

---

### Module: TesselationHexKiteAtLocation()

**Description:** 

Show a tesselation kite hex at a specific location.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size of the hex
`x`                  | x location
`y`                  | y location

**Example 1:** 

<img align="left" alt="TesselationHexKiteAtLocation() Example 1" src="images/tesselations/tesselationhexkiteatlocation.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationHexKiteAtLocation(size=20, x=0, y=0)
      rotate(30)
        TesselationChickenHex(size=20);

<br clear="all" /><br/>

---

### Module: TesselationHexKiteArea()

**Description:** 

Show a tesselation kite hex at a specific location.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | size of the hex
`width`              | width of the space
`length`             | length of the space

**Example 1:** 

<img align="left" alt="TesselationHexKiteArea() Example 1" src="images/tesselations/tesselationhexkitearea.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationHexKiteArea(width=200, length=100, x=0, y=0)
      rotate(30)
        TesselationChickenHex(size=20);

<br clear="all" /><br/>

---

### Module: TesselationGooseBlock()

**Description:** 

The nice goose shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | the size of the goose
`thickness`          | the thickness of the goose

**Example 1:** 

<img align="left" alt="TesselationGooseBlock() Example 1" src="images/tesselations/tesselationgooseblock.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGooseBlock(size=30, thickness=1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="TesselationGooseBlock() Example 2" src="images/tesselations/tesselationgooseblock_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGooseBlock(size=20, thickness=0.5);

<br clear="all" /><br/>

---

### Module: TesselationGooseGrid()

**Description:** 

The nice goose shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`row`                | number of rows
`col`                | number of columns
`size`               | size of the goose
`thickness`          | thickness of the goose

**Example 1:** 

<img align="left" alt="TesselationGooseGrid() Example 1" src="images/tesselations/tesselationgoosegrid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGooseGrid(5, 5, size=30, thickness=1);

<br clear="all" /><br/>

---

### Module: TesselationGooseArea()

**Description:** 

The nice goose shape.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the space
`length`             | length of the space
`size`               | size of the goose
`thickness`          | thickness of the goose

**Example 1:** 

<img align="left" alt="TesselationGooseArea() Example 1" src="images/tesselations/tesselationgoosearea.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationGooseGrid(200, 100, size=30, thickness=2);

<br clear="all" /><br/>

---

### Function: QuadrilateralCoords()

**Description:** 

Computes the four 2-D vertices [P0, P1, P2, P3] of a quadrilateral given
its four interior angles and the length of one side.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`angles`             | Four interior angles [a0, a1, a2, a3] in degrees, one per
`vertex.  Must sum to 360.`
`side`               | Length of side P0→P1.
`side_ratio`         | Ratio of side P1→P2 to side P0→P1.  Adjusting this parameter
`slides through the family of valid quadrilaterals that share`
`the same four angles.  Default: 1 (equal adjacent sides).`

**Example 1:** 

    include <boardgame_toolkit.scad>
    polygon(QuadrilateralCoords(angles=[90, 90, 90, 90], side=20));

<br clear="all" /><br/>

**Example 2:** 

    include <boardgame_toolkit.scad>
    polygon(QuadrilateralCoords(angles=[70, 110, 70, 110], side=20));

<br clear="all" /><br/>

**Example 3:** 

    include <boardgame_toolkit.scad>
    polygon(QuadrilateralCoords(angles=[60, 120, 60, 120], side=20, side_ratio=1.5));

<br clear="all" /><br/>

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

### Function: TesselationFromQuadradicPoints()

**Description:** 

Make a nice tesselation from a set of points and sides.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`points`             | the quad points
`side1`              | the line for the one side, [-0.5, x] - [0.5, x]
`side2`              | the line for the one side, [-0.5, x] - [0.5, x]
`side3`              | the line for the one side, [-0.5, x] - [0.5, x]
`side4`              | the line for the one side, [-0.5, x] - [0.5, x]

---

