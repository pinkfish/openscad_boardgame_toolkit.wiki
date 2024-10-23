# Table of Contents

## List of Files

**Miscellaneous:** 

- [boardgame\_toolkit.scad](#1-boardgame_toolkitscad) ([docs](boardgame_toolkit.scad))
Various modules to generate board game inserts.

## 1. [boardgame\_toolkit.scad](boardgame_toolkit.scad)

Various modules to generate board game inserts.  
    - [`m_piece_wiggle_room`](boardgame_toolkit.scad#constant-m_piece_wiggle_room) Const
    - [`SHAPE_TYPE_DENSE_HEX`](boardgame_toolkit.scad#constant-shape_type_dense_hex) Const
    - [`SHAPE_TYPE_DENSE_TRIANGLE`](boardgame_toolkit.scad#constant-shape_type_dense_triangle) Const
    - [`SHAPE_TYPE_CIRCLE`](boardgame_toolkit.scad#constant-shape_type_circle) Const
    - [`SHAPE_TYPE_HEX`](boardgame_toolkit.scad#constant-shape_type_hex) Const
    - [`SHAPE_TYPE_OCTOGON`](boardgame_toolkit.scad#constant-shape_type_octogon) Const
    - [`SHAPE_TYPE_TRIANGLE`](boardgame_toolkit.scad#constant-shape_type_triangle) Const
    - [`SHAPE_TYPE_NONE`](boardgame_toolkit.scad#constant-shape_type_none) Const
    - [`SHAPE_TYPE_SQUARE`](boardgame_toolkit.scad#constant-shape_type_square) Const
    - [`SHAPE_TYPE_ROUNDED_SQUARE`](boardgame_toolkit.scad#constant-shape_type_rounded_square) Const
    - [`SHAPE_TYPE_HILBERT`](boardgame_toolkit.scad#constant-shape_type_hilbert) Const
    
- [Components](boardgame_toolkit.scad#section-components)  
    - [`RoundedBoxOnLength()`](boardgame_toolkit.scad#module-roundedboxonlength) Mod
    - [`RoundedBoxAllSides()`](boardgame_toolkit.scad#module-roundedboxallsides) Mod
    - [`RoundedBoxGrid()`](boardgame_toolkit.scad#module-roundedboxgrid) Mod
    - [`RegularPolygon()`](boardgame_toolkit.scad#module-regularpolygon) Mod
    - [`RegularPolygonGrid()`](boardgame_toolkit.scad#module-regularpolygongrid) Mod
    - [`RegularPolygonGridDense()`](boardgame_toolkit.scad#module-regularpolygongriddense) Mod
    - [`HexGridWithCutouts()`](boardgame_toolkit.scad#module-hexgridwithcutouts) Mod
    
- [Labels](boardgame_toolkit.scad#section-labels)  
    - [`MakeStripedGrid()`](boardgame_toolkit.scad#module-makestripedgrid) Mod
    - [`Make3dStripedGrid()`](boardgame_toolkit.scad#module-make3dstripedgrid) Mod
    - [`MakeStripedLidLabel()`](boardgame_toolkit.scad#module-makestripedlidlabel) Mod
    - [`FingerHoleBase()`](boardgame_toolkit.scad#module-fingerholebase) Mod
    
- [Lid](boardgame_toolkit.scad#section-lid)  
    - [`LidMeshDense()`](boardgame_toolkit.scad#module-lidmeshdense) Mod
    - [`LidMeshHex()`](boardgame_toolkit.scad#module-lidmeshhex) Mod
    - [`LidMeshRepeating()`](boardgame_toolkit.scad#module-lidmeshrepeating) Mod
    - [`LidMeshBasic()`](boardgame_toolkit.scad#module-lidmeshbasic) Mod
    - [`SlidingLidFingernail()`](boardgame_toolkit.scad#module-slidinglidfingernail) Mod
    - [`MakeLidTab()`](boardgame_toolkit.scad#module-makelidtab) Mod
    - [`MakeTabs()`](boardgame_toolkit.scad#module-maketabs) Mod
    
- [SlidingBox](boardgame_toolkit.scad#section-slidingbox)  
    - [`SlidingLid()`](boardgame_toolkit.scad#module-slidinglid) Mod
    - [`SlidingBoxLidWithLabel`](boardgame_toolkit.scad#module-slidingboxlidwithlabel) Mod
    - [`MakeHexBoxWithSlidingLid()`](boardgame_toolkit.scad#module-makehexboxwithslidinglid) Mod
    - [`SlidingLidForHexBox()`](boardgame_toolkit.scad#module-slidinglidforhexbox) Mod
    - [`SlidingLidWithLabelForHexBox()`](boardgame_toolkit.scad#module-slidinglidwithlabelforhexbox) Mod
    - [`MakeBoxWithSlidingLid()`](boardgame_toolkit.scad#module-makeboxwithslidinglid) Mod
    
- [TabbedBox](boardgame_toolkit.scad#section-tabbedbox)  
    - [`InsetLid()`](boardgame_toolkit.scad#module-insetlid) Mod
    - [`InsetLidTabbed()`](boardgame_toolkit.scad#module-insetlidtabbed) Mod
    - [`InsetLidTabbedWithLabel()`](boardgame_toolkit.scad#module-insetlidtabbedwithlabel) Mod
    - [`InsetLidTabbedForHexBox()`](boardgame_toolkit.scad#module-insetlidtabbedforhexbox) Mod
    - [`InsetLidTabbedWithLabelForHexBox()`](boardgame_toolkit.scad#module-insetlidtabbedwithlabelforhexbox) Mod
    - [`MakeBoxWithInsetLidTabbed()`](boardgame_toolkit.scad#module-makeboxwithinsetlidtabbed) Mod
    - [`InsetLidRabbitClip()`](boardgame_toolkit.scad#module-insetlidrabbitclip) Mod
    - [`InsetLidRabbitWithLabel()`](boardgame_toolkit.scad#module-insetlidrabbitwithlabel) Mod
    - [`MakeBoxWithInsetLidRabbitClip()`](boardgame_toolkit.scad#module-makeboxwithinsetlidrabbitclip) Mod
    - [`MakeHexBoxWithInsetTabbedLid()`](boardgame_toolkit.scad#module-makehexboxwithinsettabbedlid) Mod
    
- [SlipBox](boardgame_toolkit.scad#section-slipbox)  
    - [`MakeBoxWithSlipoverLid()`](boardgame_toolkit.scad#module-makeboxwithslipoverlid) Mod
    - [`SlipoverBoxLid()`](boardgame_toolkit.scad#module-slipoverboxlid) Mod
    - [`SlipoverLidWithLabel()`](boardgame_toolkit.scad#module-slipoverlidwithlabel) Mod
    
- [CapLid](boardgame_toolkit.scad#section-caplid)  
    - [`MakeCapLidBox()`](boardgame_toolkit.scad#module-makecaplidbox) Mod
    - [`CapBoxLid()`](boardgame_toolkit.scad#module-capboxlid) Mod
    - [`CapBoxLidWithLabel()`](boardgame_toolkit.scad#module-capboxlidwithlabel) Mod
    
- [SlidingCatch](boardgame_toolkit.scad#section-slidingcatch)  
    - [`MakeBoxWithSlidingCatchLid()`](boardgame_toolkit.scad#module-makeboxwithslidingcatchlid) Mod
    - [`SlidingCatchBoxLid()`](boardgame_toolkit.scad#module-slidingcatchboxlid) Mod
    - [`SlidingCatchBoxLidWithLabel()`](boardgame_toolkit.scad#module-slidingcatchboxlidwithlabel) Mod
    
- [MagneticLid](boardgame_toolkit.scad#section-magneticlid)  
    - [`MakeBoxWithMagneticLid`](boardgame_toolkit.scad#module-makeboxwithmagneticlid) Mod
    - [`MakeBoxWithMagneticLidInsideSpace()`](boardgame_toolkit.scad#module-makeboxwithmagneticlidinsidespace) Mod
    - [`MagneticBoxLid()`](boardgame_toolkit.scad#module-magneticboxlid) Mod
    - [`MagneticBoxLidWithLabel()`](boardgame_toolkit.scad#module-magneticboxlidwithlabel) Mod
    
- [Dividers](boardgame_toolkit.scad#section-dividers)  
    - [`MakeDividerTab()`](boardgame_toolkit.scad#module-makedividertab) Mod
    - [`MakeDivider()`](boardgame_toolkit.scad#module-makedivider) Mod
    - [`MakeDividerWithText()`](boardgame_toolkit.scad#module-makedividerwithtext) Mod
    
- [Curves](boardgame_toolkit.scad#section-curves)  
    - [`HilbertCurve()`](boardgame_toolkit.scad#module-hilbertcurve) Mod
    
- [Slicing](boardgame_toolkit.scad#section-slicing)  
    - [`SplitBox()`](boardgame_toolkit.scad#module-splitbox) Mod
    - [`MakePuzzleJoin()`](boardgame_toolkit.scad#module-makepuzzlejoin) Mod
    
- [Hinges](boardgame_toolkit.scad#section-hinges)  
    - [`HingeCone()`](boardgame_toolkit.scad#module-hingecone) Mod
    - [`HingeLine()`](boardgame_toolkit.scad#module-hingeline) Mod
    - [`HingeLineWithSpacingAndNum()`](boardgame_toolkit.scad#module-hingelinewithspacingandnum) Mod
    - [`InsetHinge()`](boardgame_toolkit.scad#module-insethinge) Mod
    - [`MakeBoxWithInsetHinge()`](boardgame_toolkit.scad#module-makeboxwithinsethinge) Mod
    

