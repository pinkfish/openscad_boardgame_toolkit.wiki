# LibFile: flags.scad

This file has all the modules needed to make some fun flags.

To use, add the following lines to the beginning of your file:

    include <boardgame_toolkit.scad>

## File Contents

1. [Section: Flags](#section-flags)
    - [`FlagBackgroundAndBorder()`](#module-flagbackgroundandborder)
    - [`StAndrewsCross()`](#module-standrewscross)
    - [`StPatricksCross()`](#module-stpatrickscross)
    - [`StGeorgesCross()`](#module-stgeorgescross)
    - [`UnionJack()`](#module-unionjack)
    - [`AustralianFlag()`](#module-australianflag)
    - [`SwedenFlag()`](#module-swedenflag)
    - [`UnitedStatesFlag()`](#module-unitedstatesflag)
    - [`PortugeseFlag()`](#module-portugeseflag)


## Section: Flags


### Module: FlagBackgroundAndBorder()

**Topics:** [Flags](Topics#flags)

**Description:** 

Makes a background to the flag with the specified border.  The first child is used to subtract
from the background while the second child renders the inside of the flag.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the background
`height`             | height of the background
`background_color`   | color of the background
`width`              | width of background (default length/2)
`background`         | generate the background (default true)
`border`             | size of border to generate (default 0)
`solid_background`   | generate a solid background for MMU (default false)
`grid_spacing`       | spacing for the striped grid (default 1.5)

---

### Module: StAndrewsCross()

**Topics:** [Flags](Topics#flags)

**Description:** 

Flag of the St Andrews Cross to use for anything.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the flag
`height`             | height of the cross

**Example 1:** 

<img align="left" alt="StAndrewsCross() Example 1" src="images/flags/standrewscross.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    StAndrewsCross(100, 4);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="StAndrewsCross() Example 2" src="images/flags/standrewscross_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    StAndrewsCross(100, 4);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="StAndrewsCross() Example 3" src="images/flags/standrewscross_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    StAndrewsCross(100, 4);

<br clear="all" /><br/>

---

### Module: StPatricksCross()

**Topics:** [Flags](Topics#flags)

**Description:** 

Flag of the St Patricks Cross to use for anything.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the flag
`height`             | height of the cross

**Example 1:** 

<img align="left" alt="StPatricksCross() Example 1" src="images/flags/stpatrickscross.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    StPatricksCross(100, 5);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="StPatricksCross() Example 2" src="images/flags/stpatrickscross_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    StPatricksCross(100, 4);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="StPatricksCross() Example 3" src="images/flags/stpatrickscross_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    StPatricksCross(100, 4);

<br clear="all" /><br/>

---

### Module: StGeorgesCross()

**Topics:** [Flags](Topics#flags)

**Description:** 

Flag of the St Georges Cross to use for anything.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the flag
`white_height`       | height of the white parts
`red_height`         | height of the red parts

**Example 1:** 

<img align="left" alt="StGeorgesCross() Example 1" src="images/flags/stgeorgescross.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    StGeorgesCross(100, 5, 4);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="StGeorgesCross() Example 2" src="images/flags/stgeorgescross_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    StGeorgesCross(100, 5, 4);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="StGeorgesCross() Example 3" src="images/flags/stgeorgescross_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    StGeorgesCross(100, 5, 4);

<br clear="all" /><br/>

---

### Module: UnionJack()

**Topics:** [Flags](Topics#flags)

**Description:** 

Flag of Great Britan to use for anything.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the flag
`white_height`       | height of the white parts
`red_height`         | height of the red parts
`background`         | put in a blue background with stripes (default true)
`border`             | border to put on the flag (this goes outside the length) (default 0)

**Example 1:** 

<img align="left" alt="UnionJack() Example 1" src="images/flags/unionjack.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    UnionJack(100, 5, 4);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="UnionJack() Example 2" src="images/flags/unionjack_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    UnionJack(100, 5, 4, border = 1);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="UnionJack() Example 3" src="images/flags/unionjack_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    UnionJack(100, 5, 4, background = false);

<br clear="all" /><br/>

---

### Module: AustralianFlag()

**Topics:** [Flags](Topics#flags)

**Description:** 

Flag of Australia to use for anything.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the flag
`white_height`       | height of the white parts
`red_height`         | height of the red parts
`blue_height`        | height of the blue parts
`border`             | border to put on the flag (this goes outside the length) (default 0)
`background`         | put in a blue background with stripes (default true)
`solid_background`   | generate the flag for an mmu, solid background (default false)

**Example 1:** 

<img align="left" alt="AustralianFlag() Example 1" src="images/flags/australianflag.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    AustralianFlag(100, 5, 4, 1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="AustralianFlag() Example 2" src="images/flags/australianflag_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    AustralianFlag(100, 5, 4, 1, border = 1);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="AustralianFlag() Example 3" src="images/flags/australianflag_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    AustralianFlag(100, 5, 4, 1, background = false);

<br clear="all" /><br/>

**Example 4:** 

<img align="left" alt="AustralianFlag() Example 4" src="images/flags/australianflag_4.png" width="320" height="240">

<br clear="all" />

    include <boardgame_toolkit.scad>
    AustralianFlag(100, 5, 4, 1, border = 1, solid_background = true);

---

### Module: SwedenFlag()

**Topics:** [Flags](Topics#flags)

**Description:** 

Flag of Sweden to use for anything.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the flag
`height`             | height of the flag
`background`         | put in a blue background with stripes (default true)
`border`             | border to put on the flag (this goes outside the length) (default 0)
`solid_background`   | generate a solid background for MMU (default 0)
`layer_thickness`    | thickness of layers for MMU (default default_slicing_layer_height)

**Example 1:** 

<img align="left" alt="SwedenFlag() Example 1" src="images/flags/swedenflag.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    SwedenFlag(100, 4);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="SwedenFlag() Example 2" src="images/flags/swedenflag_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    SwedenFlag(100, 4, border = 1);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="SwedenFlag() Example 3" src="images/flags/swedenflag_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    SwedenFlag(100, 4, background = false);

<br clear="all" /><br/>

---

### Module: UnitedStatesFlag()

**Topics:** [Flags](Topics#flags)

**Description:** 

Flag of the united states to use for anything.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the flag
`white_height`       | height of the white parts
`red_height`         | height of the red parts
`blue_height`        | height of the blue parts
`background`         | put in a blue background with stripes (default true)
`border`             | border to put on the flag (this goes outside the length) (default 0)
`solid_background`   | a solid background (setup for mmu)
`layer_thickness`    | thickness of layers for MMU (default default_slicing_layer_height)

**Example 1:** 

<img align="left" alt="UnitedStatesFlag() Example 1" src="images/flags/unitedstatesflag.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    UnitedStatesFlag(100, 4, 2, 1);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="UnitedStatesFlag() Example 2" src="images/flags/unitedstatesflag_2.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    UnitedStatesFlag(100, 4, 2, 1, border = 1);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="UnitedStatesFlag() Example 3" src="images/flags/unitedstatesflag_3.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    UnitedStatesFlag(100, 4, 2, 1, background = false);

<br clear="all" /><br/>

---

### Module: PortugeseFlag()

**Topics:** [Flags](Topics#flags)

**Description:** 

Flag of Portugal to use for anything.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | length of the flag
`height`             | height of the flag
`background`         | put in a green/red background with stripes (default true)
`border`             | border to put on the flag (this goes outside the length) (default 0)

**Example 1:** 

<img align="left" alt="PortugeseFlag() Example 1" src="images/flags/portugeseflag.png" width="320" height="240">

    include <boardgame_toolkit.scad>
    PortugeseFlag(100, 5);

<br clear="all" /><br/>

---

