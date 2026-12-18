# Build notes

All dimensions are in millimetres. The [cut list](cut-list.csv) gives rectangular blanks before shaping. Match the variant name to the layout below. Each layout covers one table.

## Original top

For square plates, use the [Kmart solid ends](#kmart-solid-ends) dimensions below.

| Feature | Dimension |
|---|---:|
| Overall width × length × height | 852 × 806 × 585 |
| Pine thickness | 18 |
| Two plate bays | 290 × 770 each |
| Six baseplates including studs | 287 × 255 × 5 each |
| Deck top above floor | 580 |
| Inside well | 200 × 770 × 156 |
| Well floor top / underside above floor | 429 / 411 |

The width combines two 290 decks, a 200 well and four 18 walls. The ends add 36 to the 770 run. The rectangular well holds 24.024 litres to the rim. The well is the only storage compartment. There is no lid or raised collar.

Check the actual baseplates before cutting. Join three across the seams with bricks to establish the right spacing. The plates sit loose. A brick attached near a corner gives a grip for lifting them out.

## Bases and cuts

### L legs

[Two-panel layout](l-legs.svg) · [Extra-stock layout](l-legs-extra-stock.svg)

Both pieces of each leg stand 411 high. A 150 face and 90 return form a 150 × 108 corner. The four 174 aprons finish level with the bottom of the well. Leave 590 between the returns at the seating sides. On the second panel, the strips and three 4 mm saw cuts use the full 600 width. Check the usable width before choosing this layout.

### Solid ends

[Panel and rail layout](solid-ends.svg) · [Foot template](solid-ends-template.svg)

Start with two 852 × 585 panels. Mark the lower edge 185 from each end. Each transition rises 50 over 70 using two tangent R37 arcs. Join the shoulders with a 342 horizontal line to leave a 482 wide opening. Flip the template for the second shoulder.

For both side rails, use one 1800 × 64 × 19 length of dressed pine. Crosscut two 770 lengths, leaving 252 after two 4 mm cuts before any end trimming. Rip each to 50 wide and plane the thickness to 18 to match the panels. Keep the finished rails at 770 × 50 × 18 so both plate bays stay 290 wide and the outer faces sit flush with the ends.

### Kmart solid ends

[SolidCraft model](../models/solid-ends-kmart.sc) · [Panel and rail layout](solid-ends-kmart.svg) · [Tracing jig](#reversible-tracing-jig)

Use the **Solid ends Kmart** rows in the cut list. Cut two 806 × 585 ends, two 770 × 258 decks and one 770 × 218 well floor. All other timber blanks match the original solid ends. The 218 × 770 × 156 well holds 26.2 litres to the rim. Use the outer jig hole 185 from each end and join the two curves with a **296 mm flat**.

The top measures 806 × 806. In SolidCraft, `WellWidth` follows `Depth - 2 * Bay - 4 * Stock` to keep the top square.

The model uses six 255 × 255 plates with a 6 mm recess. Set the deck tops 579 above the floor. Each 258 × 770 bay allows 1.5 on each edge and 1 between plates. [Kmart SKU 42883760](https://www.kmart.com.au/product/5-pack-base-plates-42883760/) lists 255 × 256 × 6. If yours measure 256 across, orient that edge across the 258 deck for 1 mm clearance per side. Keep the 255 edge along the row.

Test three plates joined with bricks before cutting. Measure the height including studs and change `PlateHeight` in SolidCraft if needed. The deck and its supports move with it. Colours in the render are illustrative.

### Hairpins

[Narrow-panel layout](hairpin.svg) · [Two large panels](hairpin-large-panels.svg) · [Shoulder template](hairpin-template.svg)

Keep the 852 end aprons straight. Shape only the 770 player sides. Start 167 from each end of the blank. The two 70 transitions leave a 296 centre flat. The apron depth changes from 185 at the ends to 135 in the middle.

Each of the four [Taskmaster 400 × 12 mm steel hairpins](https://www.bunnings.com.au/taskmaster-400-x-12mm-black-steel-hairpin-2-leg_p0226629) mounts beneath a 154 square pad. Two 144 high webs bridge from each pad to the underside of the deck. This puts the mounting face 400 above the floor.

The 400 height and 12 rod diameter follow the listing. The plate, holes, bends and splay are estimates from product photos. Use the actual hardware as the drilling template. The timber is undrilled in the model.

### Wide legs

[Panel layout](wide-legs.svg) · [Top view and end elevations](plan-and-elevations.svg)

The original flat legs are 150 wide and 450 high. Fit a 236 × 39 strip below each end apron to close the well. The dashed collar in the elevation is a future lid option, excluded from the models and cut list.

## Reversible tracing jig

[Print-ready STL](../exports/tracing-jig.stl) · [SolidCraft model](../models/tracing-jig.sc) · [STEP](../exports/tracing-jig.step)

Print the STL once at **100% in mm**. Keep the diagonal layout. The guide and all three pins occupy 223.1 × 223.2 mm on a 250 × 250 mm bed. The guide lies flat and the pins print with their wide heads on the bed. Suggested starting settings are PLA, 0.2 mm layers, three walls, 20% infill and no supports.

![Two bottom pins locate the guide. The outer end hole sets the panel offset and the inner hole sets the apron offset.](tracing-jig.svg)

1. Remove any first-layer lip from the tracing edge and pin holes. Check that the 8 mm pins slip through the 8.4 mm holes from either face. The stems should extend 10 mm below the guide.
2. Lay the uncut board flat with its bottom edge towards you. Insert both bottom pins from above. Put the third pin in the **outer hole for solid ends** or the **inner hole for hairpin sides**. Leave the other hole empty.
3. Seat the pins against the bottom and end of the board. Hold the plate flat and trace the orange edge with a sharp pencil, including the 20 mm straight section. Check the first mark against the dimensions below before cutting.
4. Remove the pins, turn the guide over left to right, and refit them from above in the same holes. Trace the other end on the same face of the board. Use a straightedge to connect the two short flats, parallel to the bottom.

| Blank | Curve starts from each end | Flat starts from each end | Full centre flat |
|---|---:|---:|---:|
| Solid end, 852 × 585 | 185 | 255 | 342 |
| Kmart solid end, 806 × 585 | 185 | 255 | 296 |
| Hairpin side, 770 × 185 | 167 | 237 | 296 |

Both curves rise 50 over 70 with two tangent R37 arcs. Leave the 852 mm hairpin end aprons straight. This is a pencil guide. Remove it before cutting.

## CAD checks

The [comparison](../models/side-by-side.sc) uses A for L legs, B for solid ends and C for hairpins. Change `ComparisonGap` to adjust their spacing. The separate Wide Legs model is the earlier flat-leg option. Changing `WellWidth` or `WellDepth` requires revisiting the cutting layout. On solid ends, `FootLift`, `FootWidth` and `FootRun` control the lower opening.

| SolidCraft file | Closed solids | Overlaps | Unchecked |
|---|---:|---:|---:|
| [L legs](../models/l-legs.sc) | 39 | 0 | 0 |
| [Solid ends](../models/solid-ends.sc) | 27 | 0 | 0 |
| [Kmart solid ends](../models/solid-ends-kmart.sc) | 27 | 0 | 0 |
| [Hairpin](../models/hairpin.sc) | 39 | 0 | 0 |
| [Side by side](../models/side-by-side.sc) | 105 | 0 | 0 |
| [Wide legs](../models/wide-legs.sc) | 37 | 0 | 0 |

The well rebuilt at 166 deep and returned to 156. The solid-end foot cutouts rebuilt at 40 high and returned to 50. All 39 L-leg bodies matched the comparison in bounding dimensions and volume.

These are geometric checks. Confirm physical plate fit, joint strength, fastening details, stability and seated comfort before use.
