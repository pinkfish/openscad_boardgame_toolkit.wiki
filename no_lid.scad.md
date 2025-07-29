# LibFile: no\_lid.scad

The boxex which have no lids with them.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

- [`MakeBoxWithNoLid()`](#module-makeboxwithnolid)


### Module: MakeBoxWithNoLid()

**Description:** 

Makes a box with no lid, useful for spacers and other things in games.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | width of the box (outside width)
`length`             | length of the box (outside length)
`wall_thickness`     | thickness of the walls (default [default\_wall\_thickness](base_bgtk.scad#constant-default_wall_thickness))
`material_colour`    | the material colour to use (default [default\_material\_colour](base_bgtk.scad#constant-default_material_colour))
`size_spacing`       | the wiggle room in the lid generation (default [m\_piece\_wiggle\_room](base_bgtk.scad#constant-m_piece_wiggle_room))

**Example 1:** 

<img align="left" alt="MakeBoxWithNoLid() Example 1" src="images/no_lid/makeboxwithnolid.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    MakeBoxWithNoLid(width=100, length=50, height=20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="MakeBoxWithNoLid() Example 2" src="images/no_lid/makeboxwithnolid_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeBoxWithNoLid(width=100, length=50, height=20, hollow=true);

---

