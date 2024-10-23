# LibFile: dividers.scad

This file has all the modules needed to generate dividers.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: Dividers](#section-dividers)
    - [`MakeDividerTab()`](#module-makedividertab)
    - [`MakeDivider()`](#module-makedivider)
    - [`MakeDividerWithText()`](#module-makedividerwithtext)


## Section: Dividers


### Module: MakeDividerTab()

**Topics:** [Dividers](Topics#dividers)

**Usage:** MakeDividerTab(10, 20, 1);


**Description:** 

Makes a divider tab tab section with nice curves in and out of the tab.  Any children to this are
diffed out of the tab.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`tab_height`         | height of the tab

**Example 1:** 

<img align="left" alt="MakeDividerTab() Example 1" src="images/dividers/makedividertab.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    MakeDividerTab(10, 20, 1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="MakeDividerTab() Example 2" src="images/dividers/makedividertab_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    // Divider tab with a svg image in it.
    MakeDividerTab(10, 20, 1)  translate([ 6, 5, -2 ]) mirror([ 0, 1, 0 ])
        linear_extrude(height = 4) offset(delta = 0.001) scale(0.04) import("svg/australia.svg");

---

### Module: MakeDivider()

**Topics:** [Dividers](Topics#dividers)

**Usage:** MakeDivider(10, 20, 1, 5, 3, 0);


**Description:** 

Makes a divider with a tab section up the top.  First child is a diff to the tab, the rest is a diff to
the main body of the tab.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`tab_height`         | height of the tab

**Example 1:** 

<img align="left" alt="MakeDivider() Example 1" src="images/dividers/makedivider.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeDivider(width = 40, length = 70, thickness = 1, tab_height = 10, num_tabs = 3, tab_position = 0, tab_radius
    = 2);

**Example 2:** 

<img align="left" alt="MakeDivider() Example 2" src="images/dividers/makedivider_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeDivider(width = 40, length = 70, thickness = 1, tab_height = 10, num_tabs = 3, tab_position = 1, tab_radius
    = 2);

**Example 3:** 

<img align="left" alt="MakeDivider() Example 3" src="images/dividers/makedivider_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeDivider(width = 80, length = 70, thickness = 1, tab_height = 10, num_tabs = 3, tab_position = 1, tab_radius
    = 2);

**Example 4:** 

<img align="left" alt="MakeDivider() Example 4" src="images/dividers/makedivider_4.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    // Divider with a svg image in it.
    MakeDivider(70, 50, 1, tab_height = 5, tab_position = 0, num_tabs = 3)  translate([ 6, 5, -2 ]) mirror([ 0, 1,
    0 ])
        linear_extrude(height = 4) offset(delta = 0.001) scale(0.04) import("svg/australia.svg");

---

### Module: MakeDividerWithText()

**Topics:** [Dividers](Topics#dividers)

**Usage:** MakeDividerWithText(10, 20, 1, 5, 3, 0);


**Description:** 

Makes a divider with a tab section up the top.  First child is a diff to the tab, the rest is a diff to
the main body of the tab.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`tab_height`         | height of the tab

**Example 1:** 

<img align="left" alt="MakeDividerWithText() Example 1" src="images/dividers/makedividerwithtext.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeDividerWithText(width = 40, length = 70, thickness = 1, tab_height = 10, num_tabs = 3, tab_position = 0,
    text_str = "Frog");

**Example 2:** 

<img align="left" alt="MakeDividerWithText() Example 2" src="images/dividers/makedividerwithtext_2.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeDividerWithText(width = 40, length = 70, thickness = 1, tab_height = 10, num_tabs = 3, tab_position = 1,
    text_str = "Bing");

**Example 3:** 

<img align="left" alt="MakeDividerWithText() Example 3" src="images/dividers/makedividerwithtext_3.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    MakeDividerWithText(width = 40, length = 70, thickness = 1, tab_height = 10, num_tabs = 3, tab_position = 2,
    text_str = "Croak", text_depth=0.5);

---

