# Table of Contents

## List of Files

**Boxes:** 

- [cap\_box.scad](#2-cap_boxscad) ([docs](cap_box.scad))
Cap box pieces for the cap boxes.
- [hinge\_box.scad](#7-hinge_boxscad) ([docs](hinge_box.scad))
Hinge box pieces for the hinge boxes.
- [inset\_box.scad](#8-inset_boxscad) ([docs](inset_box.scad))
Various modules to generate board game inserts.
- [magnetic\_box.scad](#11-magnetic_boxscad) ([docs](magnetic_box.scad))
Magnetic box pieces for the magnetic boxes.
- [sliding\_box.scad](#15-sliding_boxscad) ([docs](sliding_box.scad))
Sliding box pieces for the sliding boxes.
- [sliding\_catch\_box.scad](#16-sliding_catch_boxscad) ([docs](sliding_catch_box.scad))
Sliding catch box pieces for the sliding catch boxes.
- [slipover\_box.scad](#17-slipover_boxscad) ([docs](slipover_box.scad))
Slipover box pieces for the slipover boxes.

**Basics:** 

- [base\_bgtk.scad](#3-base_bgtkscad) ([docs](base_bgtk.scad))
Basic pieces of the board game insert system.
- [components.scad](#4-componentsscad) ([docs](components.scad))
Various modules to generate board game inserts.
- [labels.scad](#9-labelsscad) ([docs](labels.scad))
Shared label pieces.
- [lids\_base.scad](#10-lids_basescad) ([docs](lids_base.scad))
Shared lid pieces for making lids.

**Shapes:** 

- [flags.scad](#5-flagsscad) ([docs](flags.scad))
Flags for a selection of countries.
- [shapes.scad](#12-shapesscad) ([docs](shapes.scad))
Shapes for all sorts of things.
- [shapes3d.scad](#13-shapes3dscad) ([docs](shapes3d.scad))
3d Shapes for all sorts of things.

**Dividers:** 

- [dividers.scad](#6-dividersscad) ([docs](dividers.scad))
Divider pieces for the dividers.

**Slicing:** 

- [slicing.scad](#14-slicingscad) ([docs](slicing.scad))
Pieces for slicing a model into sections to print on smaller print areas.

**Miscellaneous:** 

- [boardgame\_toolkit.scad](#1-boardgame_toolkitscad) ([docs](boardgame_toolkit.scad))
Various modules to generate board game inserts.
- [tesselations.scad](#18-tesselationsscad) ([docs](tesselations.scad))

- [pentagon\_tilings.scad](#19-pentagon_tilingsscad) ([docs](pentagon_tilings.scad))


## 1. [boardgame\_toolkit.scad](boardgame_toolkit.scad)

Various modules to generate board game inserts.  

## 2. [cap\_box.scad](cap_box.scad)

Cap box pieces for the cap boxes.  
- [CapLid](cap_box.scad#section-caplid)  
    - [`CapBoxDefaultCapHeight()`](cap_box.scad#function-capboxdefaultcapheight) Func
    - [`CapBoxDefaultFingerHoldHeight()`](cap_box.scad#function-capboxdefaultfingerholdheight) Func
    - [`CapBoxDefaultFingerHoldLen()`](cap_box.scad#function-capboxdefaultfingerholdlen) Func
    - [`CapBoxDefaultLidWallThickness()`](cap_box.scad#function-capboxdefaultlidwallthickness) Func
    - [`MakeBoxWithCapLid()`](cap_box.scad#module-makeboxwithcaplid) Mod
    - [`CapBoxLid()`](cap_box.scad#module-capboxlid) Mod
    - [`CapBoxLidWithLabelAndCustomShape()`](cap_box.scad#module-capboxlidwithlabelandcustomshape) Mod
    - [`CapBoxLidWithLabel()`](cap_box.scad#module-capboxlidwithlabel) Mod
    

## 3. [base\_bgtk.scad](base_bgtk.scad)

Basic pieces of the board game insert system.  
    - [`m_piece_wiggle_room`](base_bgtk.scad#constant-m_piece_wiggle_room) Const
    - [`default_lid_thickness`](base_bgtk.scad#constant-default_lid_thickness) Const
    - [`default_wall_thickness`](base_bgtk.scad#constant-default_wall_thickness) Const
    - [`default_floor_thickness`](base_bgtk.scad#constant-default_floor_thickness) Const
    - [`default_slicing_layer_height`](base_bgtk.scad#constant-default_slicing_layer_height) Const
    - [`default_voronoi_seed`](base_bgtk.scad#constant-default_voronoi_seed) Const
    - [`default_material_colour`](base_bgtk.scad#constant-default_material_colour) Const
    - [`default_label_colour`](base_bgtk.scad#constant-default_label_colour) Const
    - [`default_label_background_colour`](base_bgtk.scad#constant-default_label_background_colour) Const
    - [`DefaultValue()`](base_bgtk.scad#function-defaultvalue) Func
    - [`SHAPE_TYPE_DENSE_HEX`](base_bgtk.scad#constant-shape_type_dense_hex) Const
    - [`SHAPE_TYPE_DENSE_TRIANGLE`](base_bgtk.scad#constant-shape_type_dense_triangle) Const
    - [`SHAPE_TYPE_CIRCLE`](base_bgtk.scad#constant-shape_type_circle) Const
    - [`SHAPE_TYPE_HEX`](base_bgtk.scad#constant-shape_type_hex) Const
    - [`SHAPE_TYPE_OCTOGON`](base_bgtk.scad#constant-shape_type_octogon) Const
    - [`SHAPE_TYPE_TRIANGLE`](base_bgtk.scad#constant-shape_type_triangle) Const
    - [`SHAPE_TYPE_NONE`](base_bgtk.scad#constant-shape_type_none) Const
    - [`SHAPE_TYPE_SQUARE`](base_bgtk.scad#constant-shape_type_square) Const
    - [`SHAPE_TYPE_SUPERSHAPE`](base_bgtk.scad#constant-shape_type_supershape) Const
    - [`SHAPE_TYPE_HILBERT`](base_bgtk.scad#constant-shape_type_hilbert) Const
    - [`SHAPE_TYPE_CLOUD`](base_bgtk.scad#constant-shape_type_cloud) Const
    - [`SHAPE_TYPE_PENTAGON_R1`](base_bgtk.scad#constant-shape_type_pentagon_r1) Const
    - [`SHAPE_TYPE_PENTAGON_R2`](base_bgtk.scad#constant-shape_type_pentagon_r2) Const
    - [`SHAPE_TYPE_PENTAGON_R3`](base_bgtk.scad#constant-shape_type_pentagon_r3) Const
    - [`SHAPE_TYPE_PENTAGON_R4`](base_bgtk.scad#constant-shape_type_pentagon_r4) Const
    - [`SHAPE_TYPE_PENTAGON_R5`](base_bgtk.scad#constant-shape_type_pentagon_r5) Const
    - [`SHAPE_TYPE_PENTAGON_R6`](base_bgtk.scad#constant-shape_type_pentagon_r6) Const
    - [`SHAPE_TYPE_PENTAGON_R7`](base_bgtk.scad#constant-shape_type_pentagon_r7) Const
    - [`SHAPE_TYPE_PENTAGON_R8`](base_bgtk.scad#constant-shape_type_pentagon_r8) Const
    - [`SHAPE_TYPE_PENTAGON_R9`](base_bgtk.scad#constant-shape_type_pentagon_r9) Const
    - [`SHAPE_TYPE_PENTAGON_R10`](base_bgtk.scad#constant-shape_type_pentagon_r10) Const
    - [`SHAPE_TYPE_PENTAGON_R11`](base_bgtk.scad#constant-shape_type_pentagon_r11) Const
    - [`SHAPE_TYPE_PENTAGON_R12`](base_bgtk.scad#constant-shape_type_pentagon_r12) Const
    - [`SHAPE_TYPE_PENTAGON_R13`](base_bgtk.scad#constant-shape_type_pentagon_r13) Const
    - [`SHAPE_TYPE_PENTAGON_R14`](base_bgtk.scad#constant-shape_type_pentagon_r14) Const
    - [`SHAPE_TYPE_PENTAGON_R15`](base_bgtk.scad#constant-shape_type_pentagon_r15) Const
    - [`SHAPE_TYPE_ESCHER_LIZARD`](base_bgtk.scad#constant-shape_type_escher_lizard) Const
    - [`SHAPE_TYPE_VORONOI`](base_bgtk.scad#constant-shape_type_voronoi) Const
    - [`SHAPE_TYPE_LEAF`](base_bgtk.scad#constant-shape_type_leaf) Const
    - [`SHAPE_TYPE_LEAF_VEINS`](base_bgtk.scad#constant-shape_type_leaf_veins) Const
    - [`CATCH_NONE`](base_bgtk.scad#constant-catch_none) Const
    - [`CATCH_LENGTH`](base_bgtk.scad#constant-catch_length) Const
    - [`CATCH_WIDTH`](base_bgtk.scad#constant-catch_width) Const
    - [`LABEL_TYPE_FRAMED`](base_bgtk.scad#constant-label_type_framed) Const
    - [`LABEL_TYPE_FRAMED_SOLID`](base_bgtk.scad#constant-label_type_framed_solid) Const
    - [`LABEL_TYPE_FRAMED_SHORT`](base_bgtk.scad#constant-label_type_framed_short) Const
    - [`LABEL_TYPE_FRAMED_SHORT_SOLID`](base_bgtk.scad#constant-label_type_framed_short_solid) Const
    - [`LABEL_TYPE_FRAMELESS_ANGLE`](base_bgtk.scad#constant-label_type_frameless_angle) Const
    - [`LABEL_TYPE_FRAMELESS`](base_bgtk.scad#constant-label_type_frameless) Const
    - [`LABEL_TYPE_FRAMELESS`](base_bgtk.scad#constant-label_type_frameless) Const
    - [`default_label_font`](base_bgtk.scad#constant-default_label_font) Const
    - [`default_label_solid_background`](base_bgtk.scad#constant-default_label_solid_background) Const
    - [`default_label_type`](base_bgtk.scad#constant-default_label_type) Const
    - [`DifferenceWithOffset()`](base_bgtk.scad#module-differencewithoffset) Mod
    

## 4. [components.scad](components.scad)

Various modules to generate board game inserts.  
- [Components](components.scad#section-components)  
    - [`RoundedBoxOnLength()`](components.scad#module-roundedboxonlength) Mod
    - [`RoundedBoxAllSides()`](components.scad#module-roundedboxallsides) Mod
    - [`RoundedBoxGrid()`](components.scad#module-roundedboxgrid) Mod
    - [`RegularPolygon()`](components.scad#module-regularpolygon) Mod
    - [`CircleWithIndents()`](components.scad#module-circlewithindents) Mod
    - [`CuboidWithIndentsBottom()`](components.scad#module-cuboidwithindentsbottom) Mod
    - [`RegularPolygonGrid()`](components.scad#module-regularpolygongrid) Mod
    - [`RegularPolygonGridDense()`](components.scad#module-regularpolygongriddense) Mod
    - [`HexGridWithCutouts()`](components.scad#module-hexgridwithcutouts) Mod
    - [`FingerHoleBase()`](components.scad#module-fingerholebase) Mod
    
- [Curves](components.scad#section-curves)  
    - [`HilbertCurve()`](components.scad#module-hilbertcurve) Mod
    

## 5. [flags.scad](flags.scad)

Flags for a selection of countries.  
- [Flags](flags.scad#section-flags)  
    - [`FlagBackgroundAndBorder()`](flags.scad#module-flagbackgroundandborder) Mod
    - [`StAndrewsCross()`](flags.scad#module-standrewscross) Mod
    - [`StPatricksCross()`](flags.scad#module-stpatrickscross) Mod
    - [`StGeorgesCross()`](flags.scad#module-stgeorgescross) Mod
    - [`UnionJack()`](flags.scad#module-unionjack) Mod
    - [`AustralianFlag()`](flags.scad#module-australianflag) Mod
    - [`SwedenFlag()`](flags.scad#module-swedenflag) Mod
    - [`UnitedStatesFlag()`](flags.scad#module-unitedstatesflag) Mod
    

## 6. [dividers.scad](dividers.scad)

Divider pieces for the dividers.  
- [Dividers](dividers.scad#section-dividers)  
    - [`MakeDividerTab()`](dividers.scad#module-makedividertab) Mod
    - [`MakeDivider()`](dividers.scad#module-makedivider) Mod
    - [`MakeDividerWithText()`](dividers.scad#module-makedividerwithtext) Mod
    

## 7. [hinge\_box.scad](hinge_box.scad)

Hinge box pieces for the hinge boxes.  
- [Hinges](hinge_box.scad#section-hinges)  
    - [`HingeCone()`](hinge_box.scad#module-hingecone) Mod
    - [`HingeLine()`](hinge_box.scad#module-hingeline) Mod
    - [`HingeLineWithSpacingAndNum()`](hinge_box.scad#module-hingelinewithspacingandnum) Mod
    - [`InsetHinge()`](hinge_box.scad#module-insethinge) Mod
    - [`HingeBoxLidLabel()`](hinge_box.scad#module-hingeboxlidlabel) Mod
    - [`MakeBoxWithInsetHinge()`](hinge_box.scad#module-makeboxwithinsethinge) Mod
    

## 8. [inset\_box.scad](inset_box.scad)

Various modules to generate board game inserts.  
- [TabbedBox](inset_box.scad#section-tabbedbox)  
    - [`InsetLid()`](inset_box.scad#module-insetlid) Mod
    - [`InsetLidTabbed()`](inset_box.scad#module-insetlidtabbed) Mod
    - [`InsetLidTabbedWithLabelAndCustomShape()`](inset_box.scad#module-insetlidtabbedwithlabelandcustomshape) Mod
    - [`InsetLidTabbedWithLabel()`](inset_box.scad#module-insetlidtabbedwithlabel) Mod
    - [`MakeBoxWithInsetLidTabbed()`](inset_box.scad#module-makeboxwithinsetlidtabbed) Mod
    - [`InsetLidRabbitClip()`](inset_box.scad#module-insetlidrabbitclip) Mod
    - [`InsetLidRabbitClipWithLabelAndCustomShape()`](inset_box.scad#module-insetlidrabbitclipwithlabelandcustomshape) Mod
    - [`InsetLidRabbitClipWithLabel()`](inset_box.scad#module-insetlidrabbitclipwithlabel) Mod
    - [`MakeBoxWithInsetLidRabbitClip()`](inset_box.scad#module-makeboxwithinsetlidrabbitclip) Mod
    

## 9. [labels.scad](labels.scad)

Shared label pieces.  
- [Labels](labels.scad#section-labels)  
    - [`MakeStripedGrid()`](labels.scad#module-makestripedgrid) Mod
    - [`Make3dStripedGrid()`](labels.scad#module-make3dstripedgrid) Mod
    - [`MakeMainLidLabelSolid()`](labels.scad#module-makemainlidlabelsolid) Mod
    - [`MakeMainLidLabelStriped()`](labels.scad#module-makemainlidlabelstriped) Mod
    - [`MakeFramedLidLabel()`](labels.scad#module-makeframedlidlabel) Mod
    - [`MakeFramelessLidLabel()`](labels.scad#module-makeframelesslidlabel) Mod
    

## 10. [lids\_base.scad](lids_base.scad)

Shared lid pieces for making lids.  
- [Lid](lids_base.scad#section-lid)  
    - [`default_lid_shape_width`](lids_base.scad#constant-default_lid_shape_width) Const
    - [`default_lid_layout_width`](lids_base.scad#constant-default_lid_layout_width) Const
    - [`default_lid_aspect_ratio`](lids_base.scad#constant-default_lid_aspect_ratio) Const
    - [`default_lid_shape_thickness`](lids_base.scad#constant-default_lid_shape_thickness) Const
    - [`default_lid_shape_rounding`](lids_base.scad#constant-default_lid_shape_rounding) Const
    - [`default_lid_shape_type`](lids_base.scad#constant-default_lid_shape_type) Const
    - [`default_lid_supershape_m1`](lids_base.scad#constant-default_lid_supershape_m1) Const
    - [`default_lid_supershape_m2`](lids_base.scad#constant-default_lid_supershape_m2) Const
    - [`default_lid_supershape_n1`](lids_base.scad#constant-default_lid_supershape_n1) Const
    - [`default_lid_supershape_n2`](lids_base.scad#constant-default_lid_supershape_n2) Const
    - [`default_lid_supershape_n3`](lids_base.scad#constant-default_lid_supershape_n3) Const
    - [`default_lid_supershape_a`](lids_base.scad#constant-default_lid_supershape_a) Const
    - [`default_lid_supershape_b`](lids_base.scad#constant-default_lid_supershape_b) Const
    - [`IsDenseShapeType()`](lids_base.scad#function-isdenseshapetype) Func
    - [`DenseShapeEdges()`](lids_base.scad#function-denseshapeedges) Func
    - [`LidMeshDense()`](lids_base.scad#module-lidmeshdense) Mod
    - [`LidMeshHex()`](lids_base.scad#module-lidmeshhex) Mod
    - [`LidMeshRepeating()`](lids_base.scad#module-lidmeshrepeating) Mod
    - [`LidMeshBasic()`](lids_base.scad#module-lidmeshbasic) Mod
    - [`SlidingLidFingernail()`](lids_base.scad#module-slidinglidfingernail) Mod
    - [`MakeLidTab()`](lids_base.scad#module-makelidtab) Mod
    - [`MakeTabs()`](lids_base.scad#module-maketabs) Mod
    - [`MakeLidLabel()`](lids_base.scad#module-makelidlabel) Mod
    

## 11. [magnetic\_box.scad](magnetic_box.scad)

Magnetic box pieces for the magnetic boxes.  
- [MagneticLid](magnetic_box.scad#section-magneticlid)  
    - [`MakeBoxWithMagneticLid`](magnetic_box.scad#module-makeboxwithmagneticlid) Mod
    - [`MakeBoxWithMagneticLidInsideSpace()`](magnetic_box.scad#module-makeboxwithmagneticlidinsidespace) Mod
    - [`MagneticBoxLid()`](magnetic_box.scad#module-magneticboxlid) Mod
    - [`MagneticBoxLidWithLabelAndCustomShape()`](magnetic_box.scad#module-magneticboxlidwithlabelandcustomshape) Mod
    - [`MagneticBoxLidWithLabel()`](magnetic_box.scad#module-magneticboxlidwithlabel) Mod
    

## 12. [shapes.scad](shapes.scad)

Shapes for all sorts of things.  
- [Shapes](shapes.scad#section-shapes)  
    - [`Sword2d()`](shapes.scad#module-sword2d) Mod
    - [`Sword2dOutline()`](shapes.scad#module-sword2doutline) Mod
    - [`Crossbow2d()`](shapes.scad#module-crossbow2d) Mod
    - [`Crossbow2dOutline()`](shapes.scad#module-crossbow2doutline) Mod
    - [`Sledgehammer2d()`](shapes.scad#module-sledgehammer2d) Mod
    - [`Sledgehammer2dOutline()`](shapes.scad#module-sledgehammer2doutline) Mod
    - [`Shoe2d()`](shapes.scad#module-shoe2d) Mod
    - [`Shoe2dOutline()`](shapes.scad#module-shoe2doutline) Mod
    - [`Bag2d()`](shapes.scad#module-bag2d) Mod
    - [`Bag2dOutline()`](shapes.scad#module-bag2doutline) Mod
    - [`Torch2d()`](shapes.scad#module-torch2d) Mod
    - [`Torch2dOutline()`](shapes.scad#module-torch2doutline) Mod
    - [`Teapot2d()`](shapes.scad#module-teapot2d) Mod
    - [`Coin2d()`](shapes.scad#module-coin2d) Mod
    - [`CoinPile2d()`](shapes.scad#module-coinpile2d) Mod
    - [`australia_map_length`](shapes.scad#constant-australia_map_length) Const
    - [`australia_map_width`](shapes.scad#constant-australia_map_width) Const
    - [`AustraliaMapWidth()`](shapes.scad#function-australiamapwidth) Func
    - [`AustraliaMap2d()`](shapes.scad#module-australiamap2d) Mod
    - [`Rock2d()`](shapes.scad#module-rock2d) Mod
    - [`ruins_2d_length`](shapes.scad#constant-ruins_2d_length) Const
    - [`ruins_2d_width`](shapes.scad#constant-ruins_2d_width) Const
    - [`Ruins2dWidth()`](shapes.scad#function-ruins2dwidth) Func
    - [`Ruins2d()`](shapes.scad#module-ruins2d) Mod
    - [`RockWall2d()`](shapes.scad#module-rockwall2d) Mod
    - [`D20Outline2d()`](shapes.scad#module-d20outline2d) Mod
    - [`SawBlade2d()`](shapes.scad#module-sawblade2d) Mod
    - [`SawBlade2dOutline()`](shapes.scad#module-sawblade2doutline) Mod
    - [`Handshake2d()`](shapes.scad#module-handshake2d) Mod
    - [`Fist2d()`](shapes.scad#module-fist2d) Mod
    - [`Fist2dOutline()`](shapes.scad#module-fist2doutline) Mod
    - [`Leaf2d()`](shapes.scad#module-leaf2d) Mod
    - [`LaurelWreath2d()`](shapes.scad#module-laurelwreath2d) Mod
    - [`Anvil2d()`](shapes.scad#module-anvil2d) Mod
    - [`HalfEye2d()`](shapes.scad#module-halfeye2d) Mod
    - [`SideEye2d()`](shapes.scad#module-sideeye2d) Mod
    - [`CloudShape2d()`](shapes.scad#module-cloudshape2d) Mod
    - [`SingleLog2d()`](shapes.scad#module-singlelog2d) Mod
    - [`Tower2d()`](shapes.scad#module-tower2d) Mod
    - [`Sign2d()`](shapes.scad#module-sign2d) Mod
    - [`ShapeNeedsInnerControl()`](shapes.scad#function-shapeneedsinnercontrol) Func
    - [`ShapeByType()`](shapes.scad#module-shapebytype) Mod
    - [`PortugalCastle()`](shapes.scad#module-portugalcastle) Mod
    - [`TesselationLeaf()`](shapes.scad#module-tesselationleaf) Mod
    - [`TesselationLeafOutline()`](shapes.scad#module-tesselationleafoutline) Mod
    - [`TesselationLeafOutlineThree()`](shapes.scad#module-tesselationleafoutlinethree) Mod
    

## 13. [shapes3d.scad](shapes3d.scad)

3d Shapes for all sorts of things.  
- [Shapes3d](shapes3d.scad#section-shapes3d)  
    - [`Dodecahedron()`](shapes3d.scad#module-dodecahedron) Mod
    - [`Tetrahedron()`](shapes3d.scad#module-tetrahedron) Mod
    - [`Octahedron()`](shapes3d.scad#module-octahedron) Mod
    - [`Icosahedron()`](shapes3d.scad#module-icosahedron) Mod
    - [`Trapezohedron()`](shapes3d.scad#module-trapezohedron) Mod
    

## 14. [slicing.scad](slicing.scad)

Pieces for slicing a model into sections to print on smaller print areas.  
- [Slicing](slicing.scad#section-slicing)  
    - [`SplitBox()`](slicing.scad#module-splitbox) Mod
    - [`MakePuzzleJoin()`](slicing.scad#module-makepuzzlejoin) Mod
    

## 15. [sliding\_box.scad](sliding_box.scad)

Sliding box pieces for the sliding boxes.  
- [SlidingBox](sliding_box.scad#section-slidingbox)  
    - [`SlidingLid()`](sliding_box.scad#module-slidinglid) Mod
    - [`SlidingBoxLidWithLabelAndCustomShape()`](sliding_box.scad#module-slidingboxlidwithlabelandcustomshape) Mod
    - [`SlidingBoxLidWithLabel`](sliding_box.scad#module-slidingboxlidwithlabel) Mod
    - [`MakeBoxWithSlidingLid()`](sliding_box.scad#module-makeboxwithslidinglid) Mod
    

## 16. [sliding\_catch\_box.scad](sliding_catch_box.scad)

Sliding catch box pieces for the sliding catch boxes.  
- [SlidingCatch](sliding_catch_box.scad#section-slidingcatch)  
    - [`MakeBoxWithSlidingCatchLid()`](sliding_catch_box.scad#module-makeboxwithslidingcatchlid) Mod
    - [`SlidingCatchBoxLid()`](sliding_catch_box.scad#module-slidingcatchboxlid) Mod
    - [`SlidingCatchBoxLidWithLabelAndCustomShape()`](sliding_catch_box.scad#module-slidingcatchboxlidwithlabelandcustomshape) Mod
    - [`SlidingCatchBoxLidWithLabel()`](sliding_catch_box.scad#module-slidingcatchboxlidwithlabel) Mod
    

## 17. [slipover\_box.scad](slipover_box.scad)

Slipover box pieces for the slipover boxes.  
- [SlipBox](slipover_box.scad#section-slipbox)  
    - [`MakeBoxWithSlipoverLid()`](slipover_box.scad#module-makeboxwithslipoverlid) Mod
    - [`SlipoverBoxLid()`](slipover_box.scad#module-slipoverboxlid) Mod
    - [`SlipoverLidWithLabelAndCustomShape()`](slipover_box.scad#module-slipoverlidwithlabelandcustomshape) Mod
    - [`SlipoverLidWithLabel()`](slipover_box.scad#module-slipoverlidwithlabel) Mod
    

## 18. [tesselations.scad](tesselations.scad)

    - [`EscherLizardSingle()`](tesselations.scad#module-escherlizardsingle) Mod
    - [`EscherLizardTrangle()`](tesselations.scad#module-escherlizardtrangle) Mod
    - [`EscherLizardSingleOutline()`](tesselations.scad#module-escherlizardsingleoutline) Mod
    - [`EscherLizardRepeatAtLocation()`](tesselations.scad#module-escherlizardrepeatatlocation) Mod
    - [`EscherLizardRepeat()`](tesselations.scad#module-escherlizardrepeat) Mod
    - [`VoronoiPoints()`](tesselations.scad#function-voronoipoints) Func
    - [`NormalizeVector()`](tesselations.scad#function-normalizevector) Func
    - [`Vornonoi()`](tesselations.scad#module-vornonoi) Mod
    

## 19. [pentagon\_tilings.scad](pentagon_tilings.scad)

    - [`PentagonTesselation()`](pentagon_tilings.scad#module-pentagontesselation) Mod
    

