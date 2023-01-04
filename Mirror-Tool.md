![mirror-before](https://user-images.githubusercontent.com/64374645/187062485-dfef7b4f-d885-4875-93e6-77d65ff0e159.PNG)
![mirror-after](https://user-images.githubusercontent.com/64374645/187062487-2fa6996b-60a6-4282-9bd5-c9a34369ecfd.PNG)

While dragging a selections of parts that can be mirrored, use the keyboard keys `Q` and `E` to mirror the selection vertically (see the graphics above) and horizontally.
The axis of symmetry is the horizontal (or vertical) line of hexes that go through the hex dragged by the cursor.

All arms in the selection will have their 'Rotate' and 'Pivot' instructions reversed, although this change isn't visible until the parts are placed back down.

#### Note about Van Berlo Wheel, Glyph of Dispersion, and Glyph of Triplex Bonding

Due to asymmetry, these parts cannot be mirrored. However, the Mirror Tool will mirror them 'imperfectly' in the following way:
- The Van Berlo Wheel is positioned as if you mirrored it correctly, then swapped Air with Water and Earth with Fire (see the graphic above).
- Glyphs of Dispersion are positioned as if you mirrored only the footprint.
- Glyphs of Triplex Bonding are positioned so the footprint is correct and the monochrome bond is in the expected position.

## Public APIs: Mirror Rules for Custom Parts

FTSIGCTU includes public APIs for mod-makers to use so custom parts can be mirrored, too.

(Work in progress - list of APIs and how to use them coming eventually)