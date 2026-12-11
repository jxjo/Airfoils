<!-- PROJECT LOGO -->
![JX-MT-100](images/JX-MT-100.png)

# JX-MT

JX-MT is a **strak**: a family of airfoils that changes from root to tip along the wing. It was designed for small, fast slope gliders of the 60-inch class and suits wings with a span of roughly 100 to 200 cm and a wing loading of 25 to 55 g/dm².

To make full use of its potential, the wing should be cambered with flaps, either as a two-flap or a four-flap wing. Because of the relatively thin airfoils, carbon-fiber construction is recommended. For wooden construction there is the [JX-MTW "Wood Edition"](#jx-mtw---the-wood-edition) with a straight lower surface in the rear part.

The airfoils were designed with [Xoptfoil2](https://github.com/jxjo/Xoptfoil2), using [AirfoilEditor](https://github.com/jxjo/AirfoilEditor) as the workbench.


## Design goals

The airfoils are designed for these goals:

- Good performance at low Reynolds numbers and across a broad operating range
- Low minimum drag around a lift coefficient (cl) of 0.15
- Optimized drag at cl = 0.0 for good high-speed performance
- High maximum glide ratio with a balanced maximum lift coefficient (cl_max)

In short: a family for fast, versatile fun on the slope.

## Download

The [ZIP archive with the JX-MT airfoil files](JX-MT.zip) contains the four airfoils of the family, the blended intermediate airfoils and the airfoils of the Wood Edition JX-MTW.

## The airfoil family

The family comprises four airfoils, each optimized for its own Reynolds-number range. Together they provide a harmonious progression of aerodynamic characteristics along the wing.

<img src="images/JX-MT_family.png"  width="700">

| Airfoil | Thickness | Camber | Use |
| :--- | :---: | :---: | :--- |
| JX-MT-30 | 6.9% at 21% | 1.8% at 35% | Wing tip |
| JX-MT-70 | 6.9% at 25% | 1.7% at 38% | For lower Reynolds numbers |
| **JX-MT-100** | 7.0% at 27% | 1.7% at 39% | **Main airfoil** |
| JX-MT-130 | 7.4% at 28% | 1.7% at 40% | For higher Reynolds numbers |


The airfoils, scaled to their chord, at their suggested positions along the wing:

<img src="images/JX-MT_family_scaled.png"  width="700">


### Naming and intermediate airfoils

The number at the end of the airfoil name indicates where along the wing the airfoil is used, relative to the root airfoil. If JX-MT-100 sits at the root, JX-MT-70 is used where the chord is 70% of the root chord.

Once the root airfoil is chosen, the other airfoils and their positions follow directly from the numbers. How to choose the root airfoil is described in [Choosing the root airfoil](#choosing-the-root-airfoil).

Intermediate airfoils are created by blending two neighboring base airfoils (the four airfoils of the family). The number in the name gives the blend directly: JX-MT-90, for example, consists of two thirds (67%) JX-MT-100 and one third (33%) JX-MT-70. You can blend airfoils in [AirfoilEditor](https://github.com/jxjo/AirfoilEditor), which also helps determine the blend percentages.

The [blended](blended) folder already contains ready-made intermediate airfoils from JX-MT-30 to JX-MT-130 in steps of 10.


### Choosing the root airfoil

The simplest way to choose the right airfoil is to determine Re·√Cl at the wing root. Re·√Cl combines chord and wing loading in a single figure. It belongs to the Type 2 polar (constant lift polar) and therefore describes steady glide.

#### Determining Re·√Cl

You can calculate Re·√Cl with a simple approximation formula:

`Re·√Cl = 900 · l · √WL` where `l` = chord [cm] and `WL` = wing loading [g/dm²]

The following table gives Re·√Cl in thousands, depending on the root chord (in cm, horizontal) and the wing loading (in g/dm², vertical):

| g/dm² ↓ &nbsp; cm → | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|  :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 25 | 50 | 54 | 59 | 63 | 68 | 72 | 77 | 81 | 86 | 90 |
| 30 | 54 | 59 | 64 | 69 | 74 | 79 | 84 | 89 | 94 | 99 |
| 35 | 59 | 64 | 69 | 75 | 80 | 85 | 91 | 96 | 101 | 106 |
| 40 | 63 | 68 | 74 | 80 | 85 | 91 | 97 | 102 | 108 | 114 |
| 45 | 66 | 72 | 78 | 85 | 91 | 97 | 103 | 109 | 115 | 121 |
| 50 | 70 | 76 | 83 | 89 | 95 | 102 | 108 | 115 | 121 | 127 |
| 55 | 73 | 80 | 87 | 93 | 100 | 107 | 113 | 120 | 127 | 133 |

For flights with ballast, use the wing loading halfway between unballasted and fully ballasted. If most of your flying clearly falls on one side, lean toward the wing loading you fly most often.

#### Root airfoil

Each base airfoil is designed for a range of Re·√Cl:

| Base airfoil | Re·√Cl range | Middle |
| :--- | :---: | :---: |
| JX-MT-30 | up to 30k | 30k |
| JX-MT-70 | 60k – 80k | 70k |
| JX-MT-100 | 80k – 100k | 90k |
| JX-MT-130 | 120k – 140k | 130k |

The table only assigns the base airfoils. If the middle of the Re·√Cl range at the root falls in between, an intermediate airfoil from the [blended](blended) folder fits, with a number roughly equal to that value. At 80k this is JX-MT-80 or JX-MT-90, at 110k JX-MT-110 or JX-MT-120. A more exact choice is not necessary, because neighboring intermediate airfoils differ only slightly.

#### Airfoils along the wing

Example: With a root chord of 17 cm and a wing loading of 30 g/dm², Re·√Cl is 84k. JX-MT-90 from the [blended](blended) folder is used at the root.

The position of the other airfoils follows from the ratio of their number to the number of the root airfoil. JX-MT-70 sits at 70/90 ≈ 78% of the root chord, about 13 cm. With JX-MT-100 at the root, JX-MT-70 would sit at 70% of the root chord.

JX-MT-30, the wing tip airfoil, is always used at 30k, the middle of its range, at the very outer end. In the example this corresponds to 30/90 ≈ 33% of the root chord, about 5.7 cm.

The example, shown in [PlanformCreator2](https://github.com/jxjo/PlanformCreator2):

<img src="images/JX-MT_example_wing.png"  width="700">

Three airfoils are usually enough for a harmonious progression: the root airfoil, one airfoil at about 70 to 80% of the root chord and JX-MT-30 at the wing tip. Once the root airfoil is chosen, the airfoils for the whole wing are settled in no time.


## Airfoil design

Small gliders have small chords. The airfoils therefore operate at low Reynolds numbers, toward the wing tip at 100k and below.

At these low Reynolds numbers, laminar separation bubbles become increasingly influential. The upper-surface pressure recovery therefore uses a gentle "bubble ramp": a relatively forward position of maximum thickness and an only slightly curved rear upper surface make the pressure recovery less aggressive. This reduces sensitivity to laminar separation bubbles and improves low-speed behavior and acceleration. At higher Reynolds numbers, the price is slightly reduced glide performance.

The lower surface has a curvature reversal and is concave in the rear part. This rear-loading supports lift at medium and high angles of attack. Rear-loading can move boundary-layer transition forward at low lift and slightly increase drag in that regime. In the design, the lift gain from rear-loading therefore has to be balanced against good acceleration and high-speed performance.

The airfoils were optimized at a "design Reynolds number" (Type 1 polar, constant speed) and a second Reynolds number at about 60 to 75% of it, to secure performance at lower speeds. The values for the four airfoils:

| Airfoil | Design Re | Second Re | Use |
| :--- | :---: | :---: | :--- |
| JX-MT-30 | 100k | 60k | Wing tip |
| JX-MT-70 | 200k | 120k | For lower Reynolds numbers |
| JX-MT-100 | 300k | 200k | Main airfoil |
| JX-MT-130 | 400k | 300k | For higher Reynolds numbers |

Polars of the four airfoils at their design Reynolds number:

![Drag and glide polars of the JX-MT airfoils](images/JX-MT_polars_drag_glide.png)


## JX-MTW - The Wood Edition

When building a wing on the JX-MT strak in wood, the concave lower surface is hard to reproduce cleanly. For wood construction there is therefore a "Wood Edition" with a straight lower surface from about 50% of the chord. As a side effect, the airfoil thickness in the rear part increases, which makes flaps easier to build.

The wing tip airfoil JX-MTW-30 ("W" stands for "Wood") shows the difference to the original JX-MT-30 particularly clearly:

![Comparison of JX-MT-30 and JX-MTW-30](images/JX-MTW-30.png)

The straight lower surface slightly reduces glide performance at higher cl, but lowers drag near cl = 0.0. When it comes to acceleration, the wood builders can at least show their carbon colleagues what is possible in wood. :smiley:

## License

Unless otherwise noted, these files are licensed under the Creative Commons [Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) license (CC BY-SA 4.0).
