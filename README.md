# yoga

An Ard port of [Yoga](https://github.com/facebook/yoga), Meta's flexbox
layout engine, translated from Yoga revision `8ba025e`. It was extracted from
Cooper's `core/layout` so that Cooper (terminal UIs) and Nanotech (native GUIs)
can share it.

## Use

```ard
use yoga
use yoga/style
use yoga/visitor

let root = yoga::new()
root.apply(style::new(flex_direction: style::FlexDirection::row, gap: style::points(8.0)), 0.0)

let child = yoga::new()
child.apply(style::new(flex_grow: 1.0), 0.0)
root.insert(child, 0)

// Lay out in an 800×600 point viewport, snapping edges to a 2× pixel grid.
let _ = visitor::calculate(root, 800.0, 600.0, 2.0)
child.local    // border box relative to the parent, in points
child.content  // content box relative to the node's border box
```

- **Units.** Lengths are points, an abstract unit the host gives meaning to:
  Cooper reads one point as one terminal cell, Nanotech as one display point.
- **Grid.** `calculate` snaps each absolute edge once to a grid of `1/scale`
  points, rounding exact half ties toward positive infinity. Equal ideal edges
  snap to equal grid edges, so tiled siblings stay contiguous (Cooper ADR 0020).
  Use scale 1 for whole points and the display scale for device pixels.
- **Border.** `apply(style, border)` takes the border width in points, the same
  on every side. Border appearance is the host's business.
- **Measure.** Leaves with content (text, images) set a measure callback with
  `set_measure`; the engine calls it with Yoga's measure modes.
- **Deviations.** Where the port departs from Yoga on purpose, comments say so
  and name the Cooper policy that motivated it.
- **Intrinsic sizing.** `max_content`, `fit_content` and `stretch` lengths
  follow Cooper ADR 0016.

## Layout

```text
yoga.ard          Node, Rect, apply/insert/remove, projection to the grid
style.ard         layout style: lengths, edges, flex and alignment properties
visitor.ard       calculate: the recursive layout entry point
cache.ard         Yoga's measurement cache
measure.ard       leaf measurement and measure modes
basis.ard, flex.ard, redistribute.ard, children.ard, position.ard,
absolute.ard, length.ard, numeric.ard
                  translated phases of Yoga's CalculateLayout.cpp
test/             unit tests (`ard test`) and the numeric reference program
```

`test/numeric_reference.ard` and `test/numeric_reference.cpp` print the same
numeric cases from this port and from native Yoga, for comparing the two
bit for bit. The driver that built and compared them lives in Cooper's
`test/compare_layout.py` and is not yet ported here.

## License

The port is Apache-2.0 (`LICENSE`). Yoga is MIT-licensed by Meta Platforms,
Inc. and affiliates (`LICENSE.yoga`); translated sources say so in their
headers.
