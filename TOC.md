# Table of Contents

## List of Files

**Boxes:** 

- [cap\_box.scad](#2-cap_boxscad) ([docs](cap_box.scad))
Cap box pieces for the cap boxes.
- [cap\_box\_polygon.scad](#3-cap_box_polygonscad) ([docs](cap_box_polygon.scad))
Cap box pieces for the cap boxes with polygon outline.
- [filament\_hinge\_box.scad](#7-filament_hinge_boxscad) ([docs](filament_hinge_box.scad))
Filament hinge box pieces for the hinge boxes.
- [hinge\_box.scad](#9-hinge_boxscad) ([docs](hinge_box.scad))
Hinge box pieces for the hinge boxes.
- [inset\_box.scad](#10-inset_boxscad) ([docs](inset_box.scad))
Various modules to generate board game inserts.
- [magnetic\_box.scad](#14-magnetic_boxscad) ([docs](magnetic_box.scad))
Magnetic box pieces for the magnetic boxes.
- [no\_lid.scad](#15-no_lidscad) ([docs](no_lid.scad))
Boxes with no lids.
- [sliding\_box.scad](#20-sliding_boxscad) ([docs](sliding_box.scad))
Sliding box pieces for the sliding boxes.
- [sliding\_catch\_box.scad](#21-sliding_catch_boxscad) ([docs](sliding_catch_box.scad))
Sliding catch box pieces for the sliding catch boxes.
- [slipover\_box.scad](#22-slipover_boxscad) ([docs](slipover_box.scad))
Slipover box pieces for the slipover boxes.
- [slipover\_path\_box.scad](#23-slipover_path_boxscad) ([docs](slipover_path_box.scad))
Slipover box pieces for the slipover boxes with polygon outline.

**Basics:** 

- [base\_bgtk.scad](#4-base_bgtkscad) ([docs](base_bgtk.scad))
Basic pieces of the board game insert system.
- [components.scad](#5-componentsscad) ([docs](components.scad))
Various modules to generate board game inserts.
- [labels.scad](#11-labelsscad) ([docs](labels.scad))
Shared label pieces.
- [lids\_base.scad](#12-lids_basescad) ([docs](lids_base.scad))
Shared lid pieces for making lids.
- [lids\_base.scad](#13-lids_basescad) ([docs](lids_base.scad))
Shared lid pieces for making lids.

**Dividers:** 

- [dividers.scad](#6-dividersscad) ([docs](dividers.scad))
Divider pieces for the dividers.

**Shapes:** 

- [flags.scad](#8-flagsscad) ([docs](flags.scad))
Flags for a selection of countries.
- [shapes.scad](#17-shapesscad) ([docs](shapes.scad))
Shapes for all sorts of things.
- [shapes3d.scad](#18-shapes3dscad) ([docs](shapes3d.scad))
3d Shapes for all sorts of things.
- [shape\_type.scad](#27-shape_typescad) ([docs](shape_type.scad))
Shapes for all sorts of things.

**Slicing:** 

- [slicing.scad](#19-slicingscad) ([docs](slicing.scad))
Pieces for slicing a model into sections to print on smaller print areas.

**CardLibrary:** 

- [card\_library.scad](#25-card_libraryscad) ([docs](card_library.scad))
A special card library box for card heavy games.

**Miscellaneous:** 

- [boardgame\_toolkit.scad](#1-boardgame_toolkitscad) ([docs](boardgame_toolkit.scad))
Various modules to generate board game inserts.
- [pentagon\_tilings.scad](#16-pentagon_tilingsscad) ([docs](pentagon_tilings.scad))

- [tesselations.scad](#24-tesselationsscad) ([docs](tesselations.scad))

- [penrose\_tilings.scad](#26-penrose_tilingsscad) ([docs](penrose_tilings.scad))

- [chicken.scad](#28-chickenscad) ([docs](chicken.scad))

- [goose.scad](#29-goosescad) ([docs](goose.scad))

- [hex\_tesselations.scad](#30-hex_tesselationsscad) ([docs](hex_tesselations.scad))

- [kite\_tesselations.scad](#31-kite_tesselationsscad) ([docs](kite_tesselations.scad))

- [lizard.scad](#32-lizardscad) ([docs](lizard.scad))

- [pentagons.scad](#33-pentagonsscad) ([docs](pentagons.scad))

- [quad\_tesselations.scad](#34-quad_tesselationsscad) ([docs](quad_tesselations.scad))

- [voronoi.scad](#35-voronoiscad) ([docs](voronoi.scad))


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
    - [`CapBoxLidWithCustomShape()`](cap_box.scad#module-capboxlidwithcustomshape) Mod
    - [`CapBoxLidWithLabelAndCustomShape()`](cap_box.scad#module-capboxlidwithlabelandcustomshape) Mod
    - [`CapBoxLidWithLabel()`](cap_box.scad#module-capboxlidwithlabel) Mod
    - [`CapBoxLidWithShape()`](cap_box.scad#module-capboxlidwithshape) Mod
    

## 3. [cap\_box\_polygon.scad](cap_box_polygon.scad)

Cap box pieces for the cap boxes with polygon outline.  
    - [`FingerHoleSegmentCutout()`](cap_box_polygon.scad#module-fingerholesegmentcutout) Mod
    - [`PolygonBoxLidCatch()`](cap_box_polygon.scad#module-polygonboxlidcatch) Mod
    - [`MakePathBoxWithCapLid()`](cap_box_polygon.scad#module-makepathboxwithcaplid) Mod
    - [`CapPathBoxLid()`](cap_box_polygon.scad#module-cappathboxlid) Mod
    - [`CapPathBoxLidWithLabelAndCustomShape()`](cap_box_polygon.scad#module-cappathboxlidwithlabelandcustomshape) Mod
    - [`CapPathBoxLidWithLabel()`](cap_box_polygon.scad#module-cappathboxlidwithlabel) Mod
    

## 4. [base\_bgtk.scad](base_bgtk.scad)

Basic pieces of the board game insert system.  
    - [`m_piece_wiggle_room`](base_bgtk.scad#constant-m_piece_wiggle_room) Const
    - [`default_lid_thickness`](base_bgtk.scad#constant-default_lid_thickness) Const
    - [`default_wall_thickness`](base_bgtk.scad#constant-default_wall_thickness) Const
    - [`default_floor_thickness`](base_bgtk.scad#constant-default_floor_thickness) Const
    - [`default_stackable_thickness`](base_bgtk.scad#constant-default_stackable_thickness) Const
    - [`default_print_in_place_offset`](base_bgtk.scad#constant-default_print_in_place_offset) Const
    - [`default_slicing_layer_height`](base_bgtk.scad#constant-default_slicing_layer_height) Const
    - [`default_hinge_hole_diameter`](base_bgtk.scad#constant-default_hinge_hole_diameter) Const
    - [`default_hinge_pin_slop`](base_bgtk.scad#constant-default_hinge_pin_slop) Const
    - [`default_hinge_thickness`](base_bgtk.scad#constant-default_hinge_thickness) Const
    - [`default_voronoi_seed`](base_bgtk.scad#constant-default_voronoi_seed) Const
    - [`default_material_colour`](base_bgtk.scad#constant-default_material_colour) Const
    - [`default_label_colour`](base_bgtk.scad#constant-default_label_colour) Const
    - [`default_label_background_colour`](base_bgtk.scad#constant-default_label_background_colour) Const
    - [`default_positive_colour`](base_bgtk.scad#constant-default_positive_colour) Const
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
    - [`SHAPE_TYPE_LIZARD`](base_bgtk.scad#constant-shape_type_lizard) Const
    - [`SHAPE_TYPE_VORONOI`](base_bgtk.scad#constant-shape_type_voronoi) Const
    - [`SHAPE_TYPE_LEAF`](base_bgtk.scad#constant-shape_type_leaf) Const
    - [`SHAPE_TYPE_LEAF_VEINS`](base_bgtk.scad#constant-shape_type_leaf_veins) Const
    - [`SHAPE_TYPE_DROP`](base_bgtk.scad#constant-shape_type_drop) Const
    - [`SHAPE_TYPE_DELTOID_TRIHEXAGONAL`](base_bgtk.scad#constant-shape_type_deltoid_trihexagonal) Const
    - [`SHAPE_TYPE_DELTOID_TRIHEXAGONAL_KITE`](base_bgtk.scad#constant-shape_type_deltoid_trihexagonal_kite) Const
    - [`SHAPE_TYPE_HALF_REGULAR_HEXAGON`](base_bgtk.scad#constant-shape_type_half_regular_hexagon) Const
    - [`SHAPE_TYPE_RHOMBI_TRI_HEXAGONAL`](base_bgtk.scad#constant-shape_type_rhombi_tri_hexagonal) Const
    - [`SHAPE_TYPE_PENROSE_TILING_5`](base_bgtk.scad#constant-shape_type_penrose_tiling_5) Const
    - [`SHAPE_TYPE_PENROSE_TILING_7`](base_bgtk.scad#constant-shape_type_penrose_tiling_7) Const
    - [`SHAPE_TYPE_PEGASUS`](base_bgtk.scad#constant-shape_type_pegasus) Const
    - [`SHAPE_TYPE_GOOSE`](base_bgtk.scad#constant-shape_type_goose) Const
    - [`SHAPE_TYPE_CHICKEN`](base_bgtk.scad#constant-shape_type_chicken) Const
    - [`SHAPE_TYPE_SHEEP`](base_bgtk.scad#constant-shape_type_sheep) Const
    - [`SHAPE_TYPE_BIRD`](base_bgtk.scad#constant-shape_type_bird) Const
    - [`SHAPE_TYPE_FLYING_BIRD`](base_bgtk.scad#constant-shape_type_flying_bird) Const
    - [`CATCH_NONE`](base_bgtk.scad#constant-catch_none) Const
    - [`CATCH_SHORT`](base_bgtk.scad#constant-catch_short) Const
    - [`CATCH_LONG`](base_bgtk.scad#constant-catch_long) Const
    - [`CATCH_ALL`](base_bgtk.scad#constant-catch_all) Const
    - [`CATCH_BUMPS_SHORT`](base_bgtk.scad#constant-catch_bumps_short) Const
    - [`CATCH_BUMPS_LONG`](base_bgtk.scad#constant-catch_bumps_long) Const
    - [`LABEL_TYPE_FRAMED`](base_bgtk.scad#constant-label_type_framed) Const
    - [`LABEL_TYPE_FRAMED_SOLID`](base_bgtk.scad#constant-label_type_framed_solid) Const
    - [`LABEL_TYPE_FRAMED_SHORT`](base_bgtk.scad#constant-label_type_framed_short) Const
    - [`LABEL_TYPE_FRAMED_SHORT_SOLID`](base_bgtk.scad#constant-label_type_framed_short_solid) Const
    - [`LABEL_TYPE_FRAMELESS_ANGLE`](base_bgtk.scad#constant-label_type_frameless_angle) Const
    - [`LABEL_TYPE_FRAMELESS`](base_bgtk.scad#constant-label_type_frameless) Const
    - [`LABEL_TYPE_FRAMELESS_SHORT`](base_bgtk.scad#constant-label_type_frameless_short) Const
    - [`default_label_font`](base_bgtk.scad#constant-default_label_font) Const
    - [`default_label_solid_background`](base_bgtk.scad#constant-default_label_solid_background) Const
    - [`default_label_type`](base_bgtk.scad#constant-default_label_type) Const
    - [`DifferenceWithOffset()`](base_bgtk.scad#module-differencewithoffset) Mod
    

## 5. [components.scad](components.scad)

Various modules to generate board game inserts.  
- [Components](components.scad#section-components)  
    - [`HexBoxDivisions()`](components.scad#module-hexboxdivisions) Mod
    - [`RoundedBoxOnLength()`](components.scad#module-roundedboxonlength) Mod
    - [`RoundedBoxAllSides()`](components.scad#module-roundedboxallsides) Mod
    - [`RoundedBoxGrid()`](components.scad#module-roundedboxgrid) Mod
    - [`PolygonRadiusFromApothem()`](components.scad#function-polygonradiusfromapothem) Func
    - [`PolygonApothemFromRadius()`](components.scad#function-polygonapothemfromradius) Func
    - [`RegularPolygon()`](components.scad#module-regularpolygon) Mod
    - [`CircleWithIndents()`](components.scad#module-circlewithindents) Mod
    - [`HoleToPosition()`](components.scad#function-holetoposition) Func
    - [`CuboidWithIndentsBottom()`](components.scad#module-cuboidwithindentsbottom) Mod
    - [`RegularPolygonGrid()`](components.scad#module-regularpolygongrid) Mod
    - [`RegularPolygonGridDense()`](components.scad#module-regularpolygongriddense) Mod
    - [`HexGridWithCutouts()`](components.scad#module-hexgridwithcutouts) Mod
    - [`FingerHoleWall()`](components.scad#module-fingerholewall) Mod
    - [`CornerCatch()`](components.scad#module-cornercatch) Mod
    - [`FingerHoleBase()`](components.scad#module-fingerholebase) Mod
    
- [Curves](components.scad#section-curves)  
    - [`HilbertCurve()`](components.scad#module-hilbertcurve) Mod
    
- [Magnets](components.scad#section-magnets)  
    - [`MAGNET_SLOT_TYPE_NONE`](components.scad#constant-magnet_slot_type_none) Const
    - [`MAGNET_SLOT_TYPE_ROUND`](components.scad#constant-magnet_slot_type_round) Const
    - [`MAGNET_SLOT_TYPE_RECT`](components.scad#constant-magnet_slot_type_rect) Const
    - [`MagnetSlot`](components.scad#module-magnetslot) Mod
    

## 6. [dividers.scad](dividers.scad)

Divider pieces for the dividers.  
- [Dividers](dividers.scad#section-dividers)  
    - [`MakeDividerTab()`](dividers.scad#module-makedividertab) Mod
    - [`MakeDivider()`](dividers.scad#module-makedivider) Mod
    - [`MakeDividerWithText()`](dividers.scad#module-makedividerwithtext) Mod
    

## 7. [filament\_hinge\_box.scad](filament_hinge_box.scad)

Filament hinge box pieces for the hinge boxes.  
    - [`HingeOptions()`](filament_hinge_box.scad#function-hingeoptions) Func
    - [`MakeBoxWithFilamentHingeLid()`](filament_hinge_box.scad#module-makeboxwithfilamenthingelid) Mod
    - [`FilamentBoxInsideMask()`](filament_hinge_box.scad#module-filamentboxinsidemask) Mod
    - [`MakeLidForFilamentBox()`](filament_hinge_box.scad#module-makelidforfilamentbox) Mod
    - [`FilamentHingeBoxLidWithCustomShape()`](filament_hinge_box.scad#module-filamenthingeboxlidwithcustomshape) Mod
    - [`FilamentHingeBoxLidWithLabelAndCustomShape()`](filament_hinge_box.scad#module-filamenthingeboxlidwithlabelandcustomshape) Mod
    - [`FilamentHingeBoxLidWithShape()`](filament_hinge_box.scad#module-filamenthingeboxlidwithshape) Mod
    - [`FilamentHingeBoxLidWithLabel()`](filament_hinge_box.scad#module-filamenthingeboxlidwithlabel) Mod
    

## 8. [flags.scad](flags.scad)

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
    - [`PortugeseFlag()`](flags.scad#module-portugeseflag) Mod
    

## 9. [hinge\_box.scad](hinge_box.scad)

Hinge box pieces for the hinge boxes.  
- [Hinges](hinge_box.scad#section-hinges)  
    - [`HingeCone()`](hinge_box.scad#module-hingecone) Mod
    - [`HingeLine()`](hinge_box.scad#module-hingeline) Mod
    - [`HingeLineWithSpacingAndNum()`](hinge_box.scad#module-hingelinewithspacingandnum) Mod
    - [`InsetHinge()`](hinge_box.scad#module-insethinge) Mod
    - [`HingeBoxLidLabel()`](hinge_box.scad#module-hingeboxlidlabel) Mod
    - [`MakeBoxWithInsetHinge()`](hinge_box.scad#module-makeboxwithinsethinge) Mod
    

## 10. [inset\_box.scad](inset_box.scad)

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
    

## 11. [labels.scad](labels.scad)

Shared label pieces.  
- [Labels](labels.scad#section-labels)  
    - [`MakeLabelOptions()`](labels.scad#function-makelabeloptions) Func
    - [`MakeStripedGrid()`](labels.scad#module-makestripedgrid) Mod
    - [`Make3dStripedGrid()`](labels.scad#module-make3dstripedgrid) Mod
    - [`MakeMainLidLabelSolid()`](labels.scad#module-makemainlidlabelsolid) Mod
    - [`MakeMainLidLabelStriped()`](labels.scad#module-makemainlidlabelstriped) Mod
    - [`MakeFramedLidLabel()`](labels.scad#module-makeframedlidlabel) Mod
    - [`MakeFramelessLidLabel()`](labels.scad#module-makeframelesslidlabel) Mod
    

## 12. [lids\_base.scad](lids_base.scad)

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
    - [`default_lid_catch_type`](lids_base.scad#constant-default_lid_catch_type) Const
    - [`IsDenseShapeType()`](lids_base.scad#function-isdenseshapetype) Func
    - [`DenseShapeEdges()`](lids_base.scad#function-denseshapeedges) Func
    - [`LidMeshDense()`](lids_base.scad#module-lidmeshdense) Mod
    - [`LidMeshHex()`](lids_base.scad#module-lidmeshhex) Mod
    - [`LidMeshRepeating()`](lids_base.scad#module-lidmeshrepeating) Mod
    - [`LidMeshBasic()`](lids_base.scad#module-lidmeshbasic) Mod
    - [`internal_build_lid()`](lids_base.scad#module-internal_build_lid) Mod
    - [`SlidingLidFingernail()`](lids_base.scad#module-slidinglidfingernail) Mod
    - [`MakeLidTab()`](lids_base.scad#module-makelidtab) Mod
    - [`MakeTabs()`](lids_base.scad#module-maketabs) Mod
    - [`MakeLidLabel()`](lids_base.scad#module-makelidlabel) Mod
    

## 13. [lids\_base.scad](lids_base.scad)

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
    - [`default_lid_catch_type`](lids_base.scad#constant-default_lid_catch_type) Const
    - [`IsDenseShapeType()`](lids_base.scad#function-isdenseshapetype) Func
    - [`DenseShapeEdges()`](lids_base.scad#function-denseshapeedges) Func
    - [`LidMeshDense()`](lids_base.scad#module-lidmeshdense) Mod
    - [`LidMeshHex()`](lids_base.scad#module-lidmeshhex) Mod
    - [`LidMeshRepeating()`](lids_base.scad#module-lidmeshrepeating) Mod
    - [`LidMeshBasic()`](lids_base.scad#module-lidmeshbasic) Mod
    - [`internal_build_lid()`](lids_base.scad#module-internal_build_lid) Mod
    - [`SlidingLidFingernail()`](lids_base.scad#module-slidinglidfingernail) Mod
    - [`MakeLidTab()`](lids_base.scad#module-makelidtab) Mod
    - [`MakeTabs()`](lids_base.scad#module-maketabs) Mod
    - [`MakeLidLabel()`](lids_base.scad#module-makelidlabel) Mod
    

## 14. [magnetic\_box.scad](magnetic_box.scad)

Magnetic box pieces for the magnetic boxes.  
- [MagneticLid](magnetic_box.scad#section-magneticlid)  
    - [`MakeBoxWithMagneticLid`](magnetic_box.scad#module-makeboxwithmagneticlid) Mod
    - [`MakeBoxWithMagneticLidInsideSpace()`](magnetic_box.scad#module-makeboxwithmagneticlidinsidespace) Mod
    - [`MagneticBoxLid()`](magnetic_box.scad#module-magneticboxlid) Mod
    - [`MagneticBoxLidWithLabelAndCustomShape()`](magnetic_box.scad#module-magneticboxlidwithlabelandcustomshape) Mod
    - [`MagneticBoxLidWithLabel()`](magnetic_box.scad#module-magneticboxlidwithlabel) Mod
    

## 15. [no\_lid.scad](no_lid.scad)

Boxes with no lids.  
    - [`STACKABLE_TYPE_NONE`](no_lid.scad#constant-stackable_type_none) Const
    - [`STACKABLE_TYPE_INSIDE`](no_lid.scad#constant-stackable_type_inside) Const
    - [`STACKABLE_TYPE_OUTSIDE`](no_lid.scad#constant-stackable_type_outside) Const
    - [`QuicksortExtraFloors()`](no_lid.scad#function-quicksortextrafloors) Func
    - [`MakeBoxWithNoLid()`](no_lid.scad#module-makeboxwithnolid) Mod
    - [`MakePathBoxWithNoLid()`](no_lid.scad#module-makepathboxwithnolid) Mod
    - [`MakePolygonBoxWithNoLid()`](no_lid.scad#module-makepolygonboxwithnolid) Mod
    

## 16. [pentagon\_tilings.scad](pentagon_tilings.scad)

    - [`PentagonTesselationArea()`](pentagon_tilings.scad#functionmodule-pentagontesselationarea) Func/Mod
    - [`PentagonTesselation()`](pentagon_tilings.scad#functionmodule-pentagontesselation) Func/Mod
    

## 17. [shapes.scad](shapes.scad)

Shapes for all sorts of things.  
- [Shapes](shapes.scad#section-shapes)  
    - [`MakeShapeObject()`](shapes.scad#function-makeshapeobject) Func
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
    - [`PortugalCastle()`](shapes.scad#module-portugalcastle) Mod
    - [`TrainOutline()`](shapes.scad#module-trainoutline) Mod
    - [`WagonOutline()`](shapes.scad#module-wagonoutline) Mod
    

## 18. [shapes3d.scad](shapes3d.scad)

3d Shapes for all sorts of things.  
- [Shapes3d](shapes3d.scad#section-shapes3d)  
    - [`Dodecahedron()`](shapes3d.scad#module-dodecahedron) Mod
    - [`Tetrahedron()`](shapes3d.scad#module-tetrahedron) Mod
    - [`Octahedron()`](shapes3d.scad#module-octahedron) Mod
    - [`Icosahedron()`](shapes3d.scad#module-icosahedron) Mod
    - [`Trapezohedron()`](shapes3d.scad#module-trapezohedron) Mod
    

## 19. [slicing.scad](slicing.scad)

Pieces for slicing a model into sections to print on smaller print areas.  
- [Slicing](slicing.scad#section-slicing)  
    - [`SplitBox()`](slicing.scad#module-splitbox) Mod
    - [`MakePuzzleJoin()`](slicing.scad#module-makepuzzlejoin) Mod
    

## 20. [sliding\_box.scad](sliding_box.scad)

Sliding box pieces for the sliding boxes.  
- [SlidingBox](sliding_box.scad#section-slidingbox)  
    - [`MakeSlidingLidOptions()`](sliding_box.scad#function-makeslidinglidoptions) Func
    - [`SlidingLid()`](sliding_box.scad#module-slidinglid) Mod
    - [`SlidingBoxLidWithCustomShape()`](sliding_box.scad#module-slidingboxlidwithcustomshape) Mod
    - [`SlidingBoxLidWithLabelAndCustomShape()`](sliding_box.scad#module-slidingboxlidwithlabelandcustomshape) Mod
    - [`SlidingBoxLidWithLabel`](sliding_box.scad#module-slidingboxlidwithlabel) Mod
    - [`SlidingBoxLidWithShape`](sliding_box.scad#module-slidingboxlidwithshape) Mod
    - [`MakeBoxWithSlidingLid()`](sliding_box.scad#module-makeboxwithslidinglid) Mod
    

## 21. [sliding\_catch\_box.scad](sliding_catch_box.scad)

Sliding catch box pieces for the sliding catch boxes.  
- [SlidingCatch](sliding_catch_box.scad#section-slidingcatch)  
    - [`MakeBoxWithSlidingCatchLid()`](sliding_catch_box.scad#module-makeboxwithslidingcatchlid) Mod
    - [`SlidingCatchBoxLid()`](sliding_catch_box.scad#module-slidingcatchboxlid) Mod
    - [`SlidingCatchBoxLidWithLabelAndCustomShape()`](sliding_catch_box.scad#module-slidingcatchboxlidwithlabelandcustomshape) Mod
    - [`SlidingCatchBoxLidWithLabel()`](sliding_catch_box.scad#module-slidingcatchboxlidwithlabel) Mod
    

## 22. [slipover\_box.scad](slipover_box.scad)

Slipover box pieces for the slipover boxes.  
- [SlipBox](slipover_box.scad#section-slipbox)  
    - [`MakeBoxWithSlipoverLid()`](slipover_box.scad#module-makeboxwithslipoverlid) Mod
    - [`SlipoverBoxLid()`](slipover_box.scad#module-slipoverboxlid) Mod
    - [`SlipoverBoxLidWithLabelAndCustomShape()`](slipover_box.scad#module-slipoverboxlidwithlabelandcustomshape) Mod
    - [`SlipoverBoxLidWithLabel()`](slipover_box.scad#module-slipoverboxlidwithlabel) Mod
    

## 23. [slipover\_path\_box.scad](slipover_path_box.scad)

Slipover box pieces for the slipover boxes with polygon outline.  
    - [`FingerHoleWallSegmentCutout()`](slipover_path_box.scad#module-fingerholewallsegmentcutout) Mod
    - [`MakePathBoxWithSlipoverLid()`](slipover_path_box.scad#module-makepathboxwithslipoverlid) Mod
    - [`SlipoverPathBoxLid()`](slipover_path_box.scad#module-slipoverpathboxlid) Mod
    - [`SlipoverPathBoxLidWithLabelAndCustomShape()`](slipover_path_box.scad#module-slipoverpathboxlidwithlabelandcustomshape) Mod
    - [`SlipoverPathBoxLidWithLabel()`](slipover_path_box.scad#module-slipoverpathboxlidwithlabel) Mod
    

## 24. [tesselations.scad](tesselations.scad)

    - [`HexagonTesselationRepeatAtLocation()`](tesselations.scad#functionmodule-hexagontesselationrepeatatlocation) Func/Mod
    - [`HexagonTesselationRepeat()`](tesselations.scad#module-hexagontesselationrepeat) Mod
    - [`TriangleTesselationRepeatAtLocation()`](tesselations.scad#functionmodule-triangletesselationrepeatatlocation) Func/Mod
    - [`TriangleTesselationRepeat()`](tesselations.scad#module-triangletesselationrepeat) Mod
    - [`HexagonalTesselationGenerateEdge()`](tesselations.scad#function-hexagonaltesselationgenerateedge) Func
    - [`HexagonalTesselation()`](tesselations.scad#functionmodule-hexagonaltesselation) Func/Mod
    - [`SquareTesselation()`](tesselations.scad#functionmodule-squaretesselation) Func/Mod
    - [`TESSELATION_LINE_NORMAL`](tesselations.scad#constant-tesselation_line_normal) Const
    - [`TESSELATION_LINE_FLIPPED`](tesselations.scad#constant-tesselation_line_flipped) Const
    - [`TESSELATION_LINE_SYMETRIC`](tesselations.scad#constant-tesselation_line_symetric) Const
    - [`TesselationSideLine()`](tesselations.scad#function-tesselationsideline) Func
    - [`TesselationPolygon()`](tesselations.scad#function-tesselationpolygon) Func
    - [`TesselationDrop()`](tesselations.scad#functionmodule-tesselationdrop) Func/Mod
    - [`TesselationLeaf()`](tesselations.scad#module-tesselationleaf) Mod
    - [`TesselationLeafOutline()`](tesselations.scad#functionmodule-tesselationleafoutline) Func/Mod
    - [`TesselationLeafOutlineMakePolygon()`](tesselations.scad#function-tesselationleafoutlinemakepolygon) Func
    - [`TesselationLeafOutlineMakeVeins()`](tesselations.scad#function-tesselationleafoutlinemakeveins) Func
    - [`TesselationLeafOutlineThree()`](tesselations.scad#functionmodule-tesselationleafoutlinethree) Func/Mod
    - [`DeltoidTrihexagonalTiling()`](tesselations.scad#functionmodule-deltoidtrihexagonaltiling) Func/Mod
    - [`DeltoidTrihexagonalTilingGetPoints()`](tesselations.scad#function-deltoidtrihexagonaltilinggetpoints) Func
    - [`DeltoidTrihexagonalTilingInnerParts()`](tesselations.scad#function-deltoidtrihexagonaltilinginnerparts) Func
    - [`HalfRegularHexagon()`](tesselations.scad#functionmodule-halfregularhexagon) Func/Mod
    - [`RhombiTriHexagonal()`](tesselations.scad#functionmodule-rhombitrihexagonal) Func/Mod
    - [`TesselationPegasus()`](tesselations.scad#module-tesselationpegasus) Mod
    

## 25. [card\_library.scad](card_library.scad)

A special card library box for card heavy games.  
    - [`MakeCardSize()`](card_library.scad#function-makecardsize) Func
    - [`sumVec()`](card_library.scad#function-sumvec) Func
    - [`TotalCards()`](card_library.scad#function-totalcards) Func
    - [`sumCardsTo()`](card_library.scad#function-sumcardsto) Func
    - [`InternalBarriers()`](card_library.scad#function-internalbarriers) Func
    - [`SleeveSizeWidth()`](card_library.scad#function-sleevesizewidth) Func
    - [`SleeveSize()`](card_library.scad#function-sleevesize) Func
    - [`CardLibrarySize()`](card_library.scad#function-cardlibrarysize) Func
    - [`MakeCardLibraryBox()`](card_library.scad#module-makecardlibrarybox) Mod
    - [`SlidingChannel()`](card_library.scad#module-slidingchannel) Mod
    - [`SlidingLatch()`](card_library.scad#module-slidinglatch) Mod
    - [`CardLibraryBoxLid()`](card_library.scad#module-cardlibraryboxlid) Mod
    - [`CardLibraryBoxLidWithCustomShape()`](card_library.scad#module-cardlibraryboxlidwithcustomshape) Mod
    - [`CardLibraryBoxLidWithShape()`](card_library.scad#module-cardlibraryboxlidwithshape) Mod
    - [`CardLibraryBoxLidWithLabel()`](card_library.scad#module-cardlibraryboxlidwithlabel) Mod
    - [`CardSleeveForLibrary()`](card_library.scad#module-cardsleeveforlibrary) Mod
    - [`MakeAllSleeves()`](card_library.scad#module-makeallsleeves) Mod
    

## 26. [penrose\_tilings.scad](penrose_tiling.scad)

    - [`PenroseTriangles()`](penrose_tiling.scad#function-penrosetriangles) Func
    - [`PenroseTrianglesDivision()`](penrose_tiling.scad#function-penrosetrianglesdivision) Func
    - [`r2d()`](penrose_tiling.scad#function-r2d) Func
    - [`PenroseTiling()`](penrose_tiling.scad#functionmodule-penrosetiling) Func/Mod
    

## 27. [shape\_type.scad](shape_type.scad)

Shapes for all sorts of things.  
- [Shapes](shape_type.scad#section-shapes)  
    - [`ShapeNeedsInnerControl()`](shape_type.scad#function-shapeneedsinnercontrol) Func
    - [`ShapeByType()`](shape_type.scad#module-shapebytype) Mod
    

## 28. [chicken.scad](tesselations/chicken.scad)

    - [`TesselationChickenHex()`](tesselations/chicken.scad#module-tesselationchickenhex) Mod
    

## 29. [goose.scad](tesselations/goose.scad)

    - [`TesselationGoose()`](tesselations/goose.scad#module-tesselationgoose) Mod
    - [`TesselationGooseBlock()`](tesselations/goose.scad#module-tesselationgooseblock) Mod
    - [`TesselationGooseGrid()`](tesselations/goose.scad#module-tesselationgoosegrid) Mod
    - [`TesselationGooseArea()`](tesselations/goose.scad#module-tesselationgoosearea) Mod
    

## 30. [hex\_tesselations.scad](tesselations/hex_tesselation.scad)

    - [`generate_hexagon()`](tesselations/hex_tesselation.scad#function-generate_hexagon) Func
    - [`FlyingBirdTesselation()`](tesselations/hex_tesselation.scad#functionmodule-flyingbirdtesselation) Func/Mod
    - [`TesselationFlyingBirdGrid()`](tesselations/hex_tesselation.scad#module-tesselationflyingbirdgrid) Mod
    - [`TesselationFlyingBirdArea()`](tesselations/hex_tesselation.scad#module-tesselationflyingbirdarea) Mod
    

## 31. [kite\_tesselations.scad](tesselations/kite_tesselation.scad)

    - [`MakeTesselationKite()`](tesselations/kite_tesselation.scad#function-maketesselationkite) Func
    - [`MakeTesselationKiteHexagon()`](tesselations/kite_tesselation.scad#module-maketesselationkitehexagon) Mod
    - [`TesselationHexKiteAtLocation()`](tesselations/kite_tesselation.scad#module-tesselationhexkiteatlocation) Mod
    - [`TesselationHexKiteArea()`](tesselations/kite_tesselation.scad#module-tesselationhexkitearea) Mod
    

## 32. [lizard.scad](tesselations/lizard.scad)

    - [`LizardSingle()`](tesselations/lizard.scad#module-lizardsingle) Mod
    - [`LizardTriangle()`](tesselations/lizard.scad#functionmodule-lizardtriangle) Func/Mod
    - [`HexagonalTesselationTriangle()`](tesselations/lizard.scad#functionmodule-hexagonaltesselationtriangle) Func/Mod
    - [`LizardSingleOutline()`](tesselations/lizard.scad#module-lizardsingleoutline) Mod
    - [`LizardRepeatAtLocation()`](tesselations/lizard.scad#functionmodule-lizardrepeatatlocation) Func/Mod
    - [`LizardRepeat()`](tesselations/lizard.scad#module-lizardrepeat) Mod
    - [`LizardHexTesselation()`](tesselations/lizard.scad#functionmodule-lizardhextesselation) Func/Mod
    

## 33. [pentagons.scad](tesselations/pentagons.scad)

    - [`SheepTesselation()`](tesselations/pentagons.scad#functionmodule-sheeptesselation) Func/Mod
    - [`SheepTesselationArea()`](tesselations/pentagons.scad#module-sheeptesselationarea) Mod
    

## 34. [quad\_tesselations.scad](tesselations/quad_tesselation.scad)

    - [`QuadrilateralCoords()`](tesselations/quad_tesselation.scad#function-quadrilateralcoords) Func
    - [`TesselationFromQuadradicPoints()`](tesselations/quad_tesselation.scad#function-tesselationfromquadradicpoints) Func
    - [`TesselationBird()`](tesselations/quad_tesselation.scad#module-tesselationbird) Mod
    - [`TesselationBirdBlock()`](tesselations/quad_tesselation.scad#module-tesselationbirdblock) Mod
    - [`TesselationBirdGrid()`](tesselations/quad_tesselation.scad#module-tesselationbirdgrid) Mod
    - [`TesselationBirdArea()`](tesselations/quad_tesselation.scad#module-tesselationbirdarea) Mod
    

## 35. [voronoi.scad](tesselations/voronoi.scad)

    - [`VoronoiPoints()`](tesselations/voronoi.scad#function-voronoipoints) Func
    - [`NormalizeVector()`](tesselations/voronoi.scad#function-normalizevector) Func
    - [`Vornonoi()`](tesselations/voronoi.scad#functionmodule-vornonoi) Func/Mod
    

