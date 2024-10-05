# Types of lids

A few different types of lids that can be used with the system.

## Simple sliding lid

```openscad
include <boardgame_toolkit.scad>

SlidingLid(width = 100, length = 50);
```
![Figure 1](images/tutorials/lid_types_1.png)

## Sliding lid with label

```openscad
include <boardgame_toolkit.scad>

SlidingBoxLidWithLabel(
        width = 150, length = 50, lid_height = 3, text_width = 70,
        text_length = 20, text_str = "Happy Fluff", label_rotated = false);
```
![Figure 2](images/tutorials/lid_types_2.png)


## Simple tabbed lid

```openscad
include <boardgame_toolkit.scad>

InsetLidTabbed(width = 100, length = 50);
```
![Figure 3](images/tutorials/lid_types_3.png)


## Tabbed lid with label

```openscad
include <boardgame_toolkit.scad>

InsetLidTabbedWithLabel(
        width = 50, length = 150, lid_height = 3, text_width = 70,
        text_length = 20, text_str = "Happy Fluff", label_rotated = true);
```
![Figure 4](images/tutorials/lid_types_4.png)


## Sliding lid with map of australia

```openscad
include <boardgame_toolkit.scad>

SlidingBoxLidWithLabel(
        width = 50, length = 150, lid_height = 3, text_width = 70,
        text_length = 20, text_str = "Happy", label_rotated = true) {
        translate([ 45, 5, 0 ]) linear_extrude(height = 3) rotate([0,0,90]) scale(0.3) difference()
        {
            fill() import("svg/australia.svg");
            offset(-4) fill() import("svg/australia.svg");
        }
    };
```
![Figure 5](images/tutorials/lid_types_5.png)
