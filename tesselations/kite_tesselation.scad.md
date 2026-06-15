# LibFile: kite\_tesselations.scad

This file has all the modules needed to make a variety of tesselations.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`MakeTesselationKite()`](#function-maketesselationkite)
- [`MakeTesselationKiteHexagon()`](#module-maketesselationkitehexagon)
- [`TesselationHexKiteAtLocation()`](#module-tesselationhexkiteatlocation)
- [`TesselationHexKiteArea()`](#module-tesselationhexkitearea)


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

<img align="left" alt="MakeTesselationKiteHexagon() Example 1" src="images/kite_tesselation/maketesselationkitehexagon.png" width="320" height="240">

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

<img align="left" alt="TesselationHexKiteAtLocation() Example 1" src="images/kite_tesselation/tesselationhexkiteatlocation.png" width="320" height="240">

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

<img align="left" alt="TesselationHexKiteArea() Example 1" src="images/kite_tesselation/tesselationhexkitearea.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    TesselationHexKiteArea(width=200, length=100, size=20)
      rotate(30)
        TesselationChickenHex(size=20);

<br clear="all" /><br/>

---

