# openscad_boardgame_toolkit

This toolkit is based partly on this original 
[boardgame insert toolkit](https://github.com/dppdppd/The-Boardgame-Insert-Toolkit), 
I wanted something that was a bit more geared towards openscad so it was easier
to do changes and modifications on top of the generated models.  This toolkit
is openscad native feeling, so you can compose your objects by building them up
and using normal difference/union/intersection operations on them.

This also uses code from https://www.thingiverse.com/thing:1008750/files for generating tesselations of pentagons.

## Requirements

* [OpenSCAD dev version](https://openscad.org/downloads.html)
*     Used for fontmetrics()
*     fill()
* fontmetrics() enabled
* [BOSL2](https://github.com/BelfrySCAD/BOSL2/wiki)

## API

### Boxes

* [cap_box.scad](cap_box.scad)
* [cap_box_polygon.scad](cap_box_polygon.scad)
* [hinge_box.scad](hinge_box.scad)
* [inset_box.scad](inset_box.scad)
* [magnetic_box.scad](magnetic_box.scad)
* [no_lid.scad](no_list.scad)
* [sliding_box.scad](sliding_box.scad)
* [sliding_catch_box.scad](sliding_catch_box.scad)
* [slipover_box.scad](slipover_box.scad)

### Dividers

* [dividers.scad](dividers.scad)

### Building Blocks

* [base_bgtk.scad](base_bgtk.scad)
* [components.scad](components.scad)
* [labels.scad](labels.scad)
* [lids_base.scad](lids_base.scad)
* [slicing.scad](slicing.scad) - divides a model up into sections and applies a join for it.


### Shapes

* [flags.scad](flags.scad)
* [shapes.scad](shapes.scad)
* [shapes3d.scad](shapes3d.scad)
* [pentagon_tilings.scad](pentagon_tilings.scad)
* [tesselations.scad](tesselations.scad)

## Lids/labels

* [labels.scad](labels.scad)
* [lids_base.cad](lids_base.scad)

## Tutorials

* [Simple boxes](Tutorial-simple_boxes)
* [Composite boxes](Tutorial-composite_boxes)

## Published inserts

### Railways of the World

* [github](https://github.com/pinkfish/openscad_boardgame_toolkit/blob/main/examples/railways_of_the_world.scad)
* [Printables](https://www.printables.com/model/1027566-railways-of-the-world-game-insert)

### Cascadero

* [github](https://github.com/pinkfish/openscad_boardgame_toolkit/blob/main/examples/cascadero.scad)
* [Printables](https://www.printables.com/model/1027375-cascadero-board-game-insert)

### Modern Art

* [github](https://github.com/pinkfish/openscad_boardgame_toolkit/blob/main/examples/modern_art.scad)
* [Printables](https://www.printables.com/model/1138318-modern-art-insert)

### Canvas

* [github](https://github.com/pinkfish/openscad_boardgame_toolkit/blob/main/examples/canvas.scad)
* [Printables](https://www.printables.com/model/1031545-canvas-insert-with-sliding-lid-boxes)

### Explorers of Navoria

* [github](https://github.com/pinkfish/openscad_boardgame_toolkit/blob/main/examples/explorers_of_navoria.scad)
* [Printables](https://www.printables.com/model/1136698-insert-for-explorers-of-navoria)

### Isle of trains

* [github](https://github.com/pinkfish/openscad_boardgame_toolkit/blob/main/examples/isle_of_trains.scad)
* [Printables](https://www.printables.com/model/1136893-isle-of-trains-board-game-insert)
