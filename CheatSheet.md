# BoardGame Insert Cheat Sheet

## LibFile: cap\_box\_polygon.scad

### Section: 

><code>label\_options=MakeLabelOptions( text\_length=50, label\_diff=[20, -20]));</code>  

><code>label\_options=MakeLabelOptions(text\_length=50, label\_diff=[20, -20]));</code>  


## LibFile: base\_bgtk.scad

### Section: 

Constants: [`m_piece_wiggle_room`](base_bgtk.scad#constant-m_piece_wiggle_room) [`default_lid_thickness`](base_bgtk.scad#constant-default_lid_thickness) [`default_wall_thickness`](base_bgtk.scad#constant-default_wall_thickness) [`default_floor_thickness`](base_bgtk.scad#constant-default_floor_thickness) [`default_stackable_thickness`](base_bgtk.scad#constant-default_stackable_thickness) [`default_print_in_place_offset`](base_bgtk.scad#constant-default_print_in_place_offset) [`default_slicing_layer_height`](base_bgtk.scad#constant-default_slicing_layer_height) [`default_hinge_hole_diameter`](base_bgtk.scad#constant-default_hinge_hole_diameter) [`default_hinge_pin_slop`](base_bgtk.scad#constant-default_hinge_pin_slop) [`default_hinge_thickness`](base_bgtk.scad#constant-default_hinge_thickness) [`default_voronoi_seed`](base_bgtk.scad#constant-default_voronoi_seed) [`default_material_colour`](base_bgtk.scad#constant-default_material_colour) [`default_label_colour`](base_bgtk.scad#constant-default_label_colour) [`default_label_background_colour`](base_bgtk.scad#constant-default_label_background_colour) [`default_positive_colour`](base_bgtk.scad#constant-default_positive_colour) [`SHAPE_TYPE_DENSE_HEX`](base_bgtk.scad#constant-shape_type_dense_hex) [`SHAPE_TYPE_DENSE_TRIANGLE`](base_bgtk.scad#constant-shape_type_dense_triangle) [`SHAPE_TYPE_CIRCLE`](base_bgtk.scad#constant-shape_type_circle) [`SHAPE_TYPE_HEX`](base_bgtk.scad#constant-shape_type_hex) [`SHAPE_TYPE_OCTOGON`](base_bgtk.scad#constant-shape_type_octogon) [`SHAPE_TYPE_TRIANGLE`](base_bgtk.scad#constant-shape_type_triangle) [`SHAPE_TYPE_NONE`](base_bgtk.scad#constant-shape_type_none) [`SHAPE_TYPE_SQUARE`](base_bgtk.scad#constant-shape_type_square) [`SHAPE_TYPE_SUPERSHAPE`](base_bgtk.scad#constant-shape_type_supershape) [`SHAPE_TYPE_HILBERT`](base_bgtk.scad#constant-shape_type_hilbert) [`SHAPE_TYPE_CLOUD`](base_bgtk.scad#constant-shape_type_cloud) [`SHAPE_TYPE_PENTAGON_R1`](base_bgtk.scad#constant-shape_type_pentagon_r1) [`SHAPE_TYPE_PENTAGON_R2`](base_bgtk.scad#constant-shape_type_pentagon_r2) [`SHAPE_TYPE_PENTAGON_R3`](base_bgtk.scad#constant-shape_type_pentagon_r3) [`SHAPE_TYPE_PENTAGON_R4`](base_bgtk.scad#constant-shape_type_pentagon_r4) [`SHAPE_TYPE_PENTAGON_R5`](base_bgtk.scad#constant-shape_type_pentagon_r5) [`SHAPE_TYPE_PENTAGON_R6`](base_bgtk.scad#constant-shape_type_pentagon_r6) [`SHAPE_TYPE_PENTAGON_R7`](base_bgtk.scad#constant-shape_type_pentagon_r7) [`SHAPE_TYPE_PENTAGON_R8`](base_bgtk.scad#constant-shape_type_pentagon_r8) [`SHAPE_TYPE_PENTAGON_R9`](base_bgtk.scad#constant-shape_type_pentagon_r9) [`SHAPE_TYPE_PENTAGON_R10`](base_bgtk.scad#constant-shape_type_pentagon_r10) [`SHAPE_TYPE_PENTAGON_R11`](base_bgtk.scad#constant-shape_type_pentagon_r11) [`SHAPE_TYPE_PENTAGON_R12`](base_bgtk.scad#constant-shape_type_pentagon_r12) [`SHAPE_TYPE_PENTAGON_R13`](base_bgtk.scad#constant-shape_type_pentagon_r13) [`SHAPE_TYPE_PENTAGON_R14`](base_bgtk.scad#constant-shape_type_pentagon_r14) [`SHAPE_TYPE_PENTAGON_R15`](base_bgtk.scad#constant-shape_type_pentagon_r15) [`SHAPE_TYPE_LIZARD`](base_bgtk.scad#constant-shape_type_lizard) [`SHAPE_TYPE_VORONOI`](base_bgtk.scad#constant-shape_type_voronoi) [`SHAPE_TYPE_LEAF`](base_bgtk.scad#constant-shape_type_leaf) [`SHAPE_TYPE_LEAF_VEINS`](base_bgtk.scad#constant-shape_type_leaf_veins) [`SHAPE_TYPE_DROP`](base_bgtk.scad#constant-shape_type_drop) [`SHAPE_TYPE_DELTOID_TRIHEXAGONAL`](base_bgtk.scad#constant-shape_type_deltoid_trihexagonal) [`SHAPE_TYPE_DELTOID_TRIHEXAGONAL_KITE`](base_bgtk.scad#constant-shape_type_deltoid_trihexagonal_kite) [`SHAPE_TYPE_HALF_REGULAR_HEXAGON`](base_bgtk.scad#constant-shape_type_half_regular_hexagon) [`SHAPE_TYPE_RHOMBI_TRI_HEXAGONAL`](base_bgtk.scad#constant-shape_type_rhombi_tri_hexagonal) [`SHAPE_TYPE_PENROSE_TILING_5`](base_bgtk.scad#constant-shape_type_penrose_tiling_5) [`SHAPE_TYPE_PENROSE_TILING_7`](base_bgtk.scad#constant-shape_type_penrose_tiling_7) [`SHAPE_TYPE_PEGASUS`](base_bgtk.scad#constant-shape_type_pegasus) [`SHAPE_TYPE_GOOSE`](base_bgtk.scad#constant-shape_type_goose) [`SHAPE_TYPE_CHICKEN`](base_bgtk.scad#constant-shape_type_chicken) [`SHAPE_TYPE_SHEEP`](base_bgtk.scad#constant-shape_type_sheep) [`SHAPE_TYPE_BIRD`](base_bgtk.scad#constant-shape_type_bird) [`SHAPE_TYPE_FLYING_BIRD`](base_bgtk.scad#constant-shape_type_flying_bird) [`CATCH_NONE`](base_bgtk.scad#constant-catch_none) [`CATCH_SHORT`](base_bgtk.scad#constant-catch_short) [`CATCH_LONG`](base_bgtk.scad#constant-catch_long) [`CATCH_ALL`](base_bgtk.scad#constant-catch_all) [`CATCH_BUMPS_SHORT`](base_bgtk.scad#constant-catch_bumps_short) [`CATCH_BUMPS_LONG`](base_bgtk.scad#constant-catch_bumps_long) [`LABEL_TYPE_FRAMED`](base_bgtk.scad#constant-label_type_framed) [`LABEL_TYPE_FRAMED_SOLID`](base_bgtk.scad#constant-label_type_framed_solid) [`LABEL_TYPE_FRAMED_SHORT`](base_bgtk.scad#constant-label_type_framed_short) [`LABEL_TYPE_FRAMED_SHORT_SOLID`](base_bgtk.scad#constant-label_type_framed_short_solid) [`LABEL_TYPE_FRAMELESS_ANGLE`](base_bgtk.scad#constant-label_type_frameless_angle) [`LABEL_TYPE_FRAMELESS`](base_bgtk.scad#constant-label_type_frameless) [`LABEL_TYPE_FRAMELESS_SHORT`](base_bgtk.scad#constant-label_type_frameless_short) [`default_label_font`](base_bgtk.scad#constant-default_label_font) [`default_label_solid_background`](base_bgtk.scad#constant-default_label_solid_background) [`default_label_type`](base_bgtk.scad#constant-default_label_type)

## LibFile: components.scad

### Section: Components

><code>[HexBoxDivisions](components.scad#module-hexboxdivisions)([100, 50, 10], 5);</code>  

><code>[RoundedBoxOnLength](components.scad#module-roundedboxonlength)([100, 50, 10], 5);</code>  

><code>[RoundedBoxAllSides](components.scad#module-roundedboxallsides)([30,20,10],5);</code>  

><code>[RoundedBoxGrid](components.scad#module-roundedboxgrid)(20,20,10,5, rows=2, cols=1);</code>  

><code>[RegularPolygon](components.scad#module-regularpolygon)(10, 5, 6);</code>  

><code>[RegularPolygonGrid](components.scad#module-regularpolygongrid)(10, 2, 1, 2)</code>  

><code>[RegularPolygonGridDense](components.scad#module-regularpolygongriddense)(10, 2, 1)</code>  

><code>[HexGridWithCutouts](components.scad#module-hexgridwithcutouts)(rows = 4, cols = 3, height = 10, spacing = 0, push\_block\_height = 1, tile\_width = 29);</code>  


### Section: Magnets

Constants: [`MAGNET_SLOT_TYPE_NONE`](components.scad#constant-magnet_slot_type_none) [`MAGNET_SLOT_TYPE_ROUND`](components.scad#constant-magnet_slot_type_round) [`MAGNET_SLOT_TYPE_RECT`](components.scad#constant-magnet_slot_type_rect)

## LibFile: inset\_box.scad

### Section: TabbedBox

><code>[InsetLid](inset_box.scad#module-insetlid)(50, 100);</code>  

><code>[InsetLidTabbed](inset_box.scad#module-insetlidtabbed)([30, 100]);</code>  

><code>[InsetLidTabbedWithLabel](inset_box.scad#module-insetlidtabbedwithlabel)(size = [100, 100], lid\_thickness = 3, text\_str = "Trains");</code>  

><code>[MakeBoxWithInsetLidTabbed](inset_box.scad#module-makeboxwithinsetlidtabbed)(size = [30, 100, 20]);</code>  

><code>[InsetLidRabbitClipWithLabel](inset_box.scad#module-insetlidrabbitclipwithlabel)(size = [100, 100], lid\_thickness = 3, text\_str = "Trains");</code>  

><code>[MakeBoxWithInsetLidRabbitClip](inset_box.scad#module-makeboxwithinsetlidrabbitclip)(width = 30, length = 100, height = 20);</code>  


## LibFile: labels.scad

### Section: Labels

><code>[MakeStripedGrid](labels.scad#module-makestripedgrid)([20,50]);</code>  

><code>[Make3dStripedGrid](labels.scad#module-make3dstripedgrid)([20,50]);</code>  

><code>[MakeMainLidLabelSolid](labels.scad#module-makemainlidlabelsolid)(size = [20, 80], lid\_thickness = 2, label="Australia", options=MakeLabelOptions());</code>  

><code>[MakeMainLidLabelStriped](labels.scad#module-makemainlidlabelstriped)(20, 80, 2, label="Australia", border = 2, offset = 4);</code>  

><code>[MakeFramedLidLabel](labels.scad#module-makeframedlidlabel)(20, 80, 2, label="Australia", border = 2, offset = 4);</code>  

><code>[MakeFramelessLidLabel](labels.scad#module-makeframelesslidlabel)(20, 80, 2, "Australia");</code>  


## LibFile: lids\_base.scad

### Section: Lid

Constants: [`default_lid_shape_width`](lids_base.scad#constant-default_lid_shape_width) [`default_lid_layout_width`](lids_base.scad#constant-default_lid_layout_width) [`default_lid_aspect_ratio`](lids_base.scad#constant-default_lid_aspect_ratio) [`default_lid_shape_thickness`](lids_base.scad#constant-default_lid_shape_thickness) [`default_lid_shape_rounding`](lids_base.scad#constant-default_lid_shape_rounding) [`default_lid_shape_type`](lids_base.scad#constant-default_lid_shape_type) [`default_lid_supershape_m1`](lids_base.scad#constant-default_lid_supershape_m1) [`default_lid_supershape_m2`](lids_base.scad#constant-default_lid_supershape_m2) [`default_lid_supershape_n1`](lids_base.scad#constant-default_lid_supershape_n1) [`default_lid_supershape_n2`](lids_base.scad#constant-default_lid_supershape_n2) [`default_lid_supershape_n3`](lids_base.scad#constant-default_lid_supershape_n3) [`default_lid_supershape_a`](lids_base.scad#constant-default_lid_supershape_a) [`default_lid_supershape_b`](lids_base.scad#constant-default_lid_supershape_b) [`default_lid_catch_type`](lids_base.scad#constant-default_lid_catch_type)
><code>[LidMeshDense](lids_base.scad#module-lidmeshdense)(path=square([100,50]), lid\_thickness = 3, boundary = 10, radius = 5, shape\_edges = 6);</code>  

><code>[LidMeshHex](lids_base.scad#module-lidmeshhex)(size = [70, 50], lid\_thickness = 3, boundary = 10, radius = 5);</code>  

><code>[LidMeshRepeating](lids_base.scad#module-lidmeshrepeating)(square([50,20]), 3, 5, 10);</code>  

><code>[SlidingLidFingernail](lids_base.scad#module-slidinglidfingernail)(radius = 10, lid\_thickness = 3);</code>  

><code>[MakeLidTab](lids_base.scad#module-makelidtab)(5, 10, 2);</code>  

><code>[MakeTabs](lids_base.scad#module-maketabs)(50, 100, wall\_thickness = 2, lid\_thickness = 2);</code>  


## LibFile: lids\_base.scad

### Section: Lid

Constants: [`default_lid_shape_width`](lids_base.scad#constant-default_lid_shape_width) [`default_lid_layout_width`](lids_base.scad#constant-default_lid_layout_width) [`default_lid_aspect_ratio`](lids_base.scad#constant-default_lid_aspect_ratio) [`default_lid_shape_thickness`](lids_base.scad#constant-default_lid_shape_thickness) [`default_lid_shape_rounding`](lids_base.scad#constant-default_lid_shape_rounding) [`default_lid_shape_type`](lids_base.scad#constant-default_lid_shape_type) [`default_lid_supershape_m1`](lids_base.scad#constant-default_lid_supershape_m1) [`default_lid_supershape_m2`](lids_base.scad#constant-default_lid_supershape_m2) [`default_lid_supershape_n1`](lids_base.scad#constant-default_lid_supershape_n1) [`default_lid_supershape_n2`](lids_base.scad#constant-default_lid_supershape_n2) [`default_lid_supershape_n3`](lids_base.scad#constant-default_lid_supershape_n3) [`default_lid_supershape_a`](lids_base.scad#constant-default_lid_supershape_a) [`default_lid_supershape_b`](lids_base.scad#constant-default_lid_supershape_b) [`default_lid_catch_type`](lids_base.scad#constant-default_lid_catch_type)
><code>[LidMeshDense](lids_base.scad#module-lidmeshdense)(path=square([100,50]), lid\_thickness = 3, boundary = 10, radius = 5, shape\_edges = 6);</code>  

><code>[LidMeshHex](lids_base.scad#module-lidmeshhex)(size = [70, 50], lid\_thickness = 3, boundary = 10, radius = 5);</code>  

><code>[LidMeshRepeating](lids_base.scad#module-lidmeshrepeating)(square([50,20]), 3, 5, 10);</code>  

><code>[SlidingLidFingernail](lids_base.scad#module-slidinglidfingernail)(radius = 10, lid\_thickness = 3);</code>  

><code>[MakeLidTab](lids_base.scad#module-makelidtab)(5, 10, 2);</code>  

><code>[MakeTabs](lids_base.scad#module-maketabs)(50, 100, wall\_thickness = 2, lid\_thickness = 2);</code>  


## LibFile: no\_lid.scad

### Section: 

Constants: [`STACKABLE_TYPE_NONE`](no_lid.scad#constant-stackable_type_none) [`STACKABLE_TYPE_INSIDE`](no_lid.scad#constant-stackable_type_inside) [`STACKABLE_TYPE_OUTSIDE`](no_lid.scad#constant-stackable_type_outside)

## LibFile: shapes.scad

### Section: Shapes

Constants: [`australia_map_length`](shapes.scad#constant-australia_map_length) [`australia_map_width`](shapes.scad#constant-australia_map_width) [`ruins_2d_length`](shapes.scad#constant-ruins_2d_length) [`ruins_2d_width`](shapes.scad#constant-ruins_2d_width)

## LibFile: sliding\_box.scad

### Section: SlidingBox

><code>[SlidingLid](sliding_box.scad#module-slidinglid)(size=[10, 30], lid\_thickness=3, wall\_thickness = 2, size\_spacing = 0.2);</code>  

><code>[SlidingBoxLidWithLabel](sliding_box.scad#module-slidingboxlidwithlabel)(size = [100, 100], lid\_thickness = 3, text\_str</code>  
><code>= "Trains");</code>  

><code>[SlidingBoxLidWithShape](sliding_box.scad#module-slidingboxlidwithshape)(size = [100, 100], lid\_thickness = 3);</code>  

><code>[MakeBoxWithSlidingLid](sliding_box.scad#module-makeboxwithslidinglid)([50, 100, 20]);</code>  


## LibFile: tesselations.scad

### Section: 

Constants: [`TESSELATION_LINE_NORMAL`](tesselations.scad#constant-tesselation_line_normal) [`TESSELATION_LINE_FLIPPED`](tesselations.scad#constant-tesselation_line_flipped) [`TESSELATION_LINE_SYMETRIC`](tesselations.scad#constant-tesselation_line_symetric)

