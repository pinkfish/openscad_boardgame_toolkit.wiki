# BoardGame Insert Cheat Sheet

## LibFile: boardgame\_toolkit.scad

### Section: 

Constants: [`m_piece_wiggle_room`](boardgame_toolkit.scad#constant-m_piece_wiggle_room) [`SHAPE_TYPE_DENSE_HEX`](boardgame_toolkit.scad#constant-shape_type_dense_hex) [`SHAPE_TYPE_DENSE_TRIANGLE`](boardgame_toolkit.scad#constant-shape_type_dense_triangle) [`SHAPE_TYPE_CIRCLE`](boardgame_toolkit.scad#constant-shape_type_circle) [`SHAPE_TYPE_HEX`](boardgame_toolkit.scad#constant-shape_type_hex) [`SHAPE_TYPE_OCTOGON`](boardgame_toolkit.scad#constant-shape_type_octogon) [`SHAPE_TYPE_TRIANGLE`](boardgame_toolkit.scad#constant-shape_type_triangle) [`SHAPE_TYPE_NONE`](boardgame_toolkit.scad#constant-shape_type_none) [`SHAPE_TYPE_SQUARE`](boardgame_toolkit.scad#constant-shape_type_square) [`SHAPE_TYPE_ROUNDED_SQUARE`](boardgame_toolkit.scad#constant-shape_type_rounded_square) [`SHAPE_TYPE_HILBERT`](boardgame_toolkit.scad#constant-shape_type_hilbert)

### Section: Components

><code>[RoundedBoxOnLength](boardgame_toolkit.scad#module-roundedboxonlength)(100, 50, 10, 5);</code>  

><code>[RoundedBoxAllSides](boardgame_toolkit.scad#module-roundedboxallsides)(30,20,10,5);</code>  

><code>[RoundedBoxGrid](boardgame_toolkit.scad#module-roundedboxgrid)(20,20,10,5, rows=2, cols=1);</code>  

><code>[RegularPolygon](boardgame_toolkit.scad#module-regularpolygon)(10, 5, 6);</code>  

><code>[RegularPolygonGrid](boardgame_toolkit.scad#module-regularpolygongrid)(10, 2, 1, 2)</code>  

><code>[RegularPolygonGridDense](boardgame_toolkit.scad#module-regularpolygongriddense)(10, 2, 1)</code>  

><code>[HexGridWithCutouts](boardgame_toolkit.scad#module-hexgridwithcutouts)(rows = 4, cols = 3, height = 10, spacing = 0, push\_block\_height = 1, tile\_width = 29);</code>  


### Section: Labels

><code>[MakeStripedGrid](boardgame_toolkit.scad#module-makestripedgrid)(20,50);</code>  

><code>[Make3dStripedGrid](boardgame_toolkit.scad#module-make3dstripedgrid)(20,50);</code>  

><code>[MakeStripedLidLabel](boardgame_toolkit.scad#module-makestripedlidlabel)(20, 80, 2, label="Australia", border = 2, offset = 4);</code>  


### Section: Lid

><code>[LidMeshDense](boardgame_toolkit.scad#module-lidmeshdense)(width = 70, length = 50, lid\_thickness = 3, boundary = 10, radius = 5, shape\_thickness = 2,</code>  
><code>shape\_edges = 6);</code>  

><code>[LidMeshHex](boardgame_toolkit.scad#module-lidmeshhex)(width = 70, length = 50, lid\_thickness = 3, boundary = 10, radius = 5, shape\_thickness = 2);</code>  

><code>[LidMeshRepeating](boardgame_toolkit.scad#module-lidmeshrepeating)(50, 20, 3, 5, 10);</code>  

><code>[SlidingLidFingernail](boardgame_toolkit.scad#module-slidinglidfingernail)(radius = 10, lid\_thickness = 3);</code>  

><code>[MakeLidTab](boardgame_toolkit.scad#module-makelidtab)(5, 10, 2);</code>  

><code>[MakeTabs](boardgame_toolkit.scad#module-maketabs)(50, 100, wall\_thickness = 2, lid\_thickness = 2);</code>  


### Section: SlidingBox

><code>[SlidingLid](boardgame_toolkit.scad#module-slidinglid)(width=10, length=30, lid\_thickness=3, wall\_thickness = 2, lid\_size\_spacing = 0.2);</code>  

><code>[SlidingBoxLidWithLabel](boardgame_toolkit.scad#module-slidingboxlidwithlabel)(width = 100, length = 100, lid\_thickness = 3, text\_width = 60, text\_height = 30, text\_str</code>  
><code>= "Trains", label\_rotated = false);</code>  

><code>[MakeHexBoxWithSlidingLid](boardgame_toolkit.scad#module-makehexboxwithslidinglid)(5, 7, 19, 1, 29);</code>  

><code>[SlidingLidForHexBox](boardgame_toolkit.scad#module-slidinglidforhexbox)(5, 7, 29);</code>  

><code>[SlidingLidWithLabelForHexBox](boardgame_toolkit.scad#module-slidinglidwithlabelforhexbox)(rows = 3, cols = 4, tile\_width = 29, lid\_thickness = 3, text\_width = 60, text\_height</code>  
><code>= 30, text\_str = "Trains", label\_rotated = false);</code>  

><code>[MakeBoxWithSlidingLid](boardgame_toolkit.scad#module-makeboxwithslidinglid)(50,100,20);</code>  


### Section: TabbedBox

><code>[InsetLid](boardgame_toolkit.scad#module-insetlid)(50, 100);</code>  

><code>[InsetLidTabbed](boardgame_toolkit.scad#module-insetlidtabbed)(30, 100);</code>  

><code>[InsetLidTabbedWithLabel](boardgame_toolkit.scad#module-insetlidtabbedwithlabel)(width = 100, length = 100, lid\_thickness = 3, text\_width = 60, text\_height = 30, text\_str</code>  
><code>= "Trains", label\_rotated = false);</code>  

><code>[InsetLidTabbedForHexBox](boardgame_toolkit.scad#module-insetlidtabbedforhexbox)(5, 7, 29);</code>  

><code>[InsetLidTabbedWithLabelForHexBox](boardgame_toolkit.scad#module-insetlidtabbedwithlabelforhexbox)(rows = 3, cols = 4, tile\_width = 29, lid\_thickness = 3, text\_width = 60,</code>  
><code>text\_height = 30, text\_str = "Trains", label\_rotated = false);</code>  

><code>[MakeBoxWithInsetLidTabbed](boardgame_toolkit.scad#module-makeboxwithinsetlidtabbed)(width = 30, length = 100, height = 20);</code>  

><code>[InsetLidRabbitClip](boardgame_toolkit.scad#module-insetlidrabbitclip)(30, 100);</code>  

><code>[InsetLidRabbitWithLabel](boardgame_toolkit.scad#module-insetlidrabbitwithlabel)(width = 100, length = 100, lid\_thickness = 3, text\_width = 60, text\_height = 30, text\_str</code>  
><code>= "Trains", label\_rotated = false);</code>  

><code>[MakeBoxWithInsetLidRabbitClip](boardgame_toolkit.scad#module-makeboxwithinsetlidrabbitclip)(width = 30, length = 100, height = 20);</code>  

><code>MakeHexBoxWithInsetTabbedBox, TabbedLid(rows = 4, cols = 3, height = 15, push\_block\_height = 1, tile\_width =</code>  
><code>29);</code>  


