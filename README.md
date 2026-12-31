# material3-blood 0.0.1 (unfinished, generated)

Material Design 3 for [Blood UI](https://blood-lang.org), generated from the Rust crate
[egui-material3 0.37.1](https://github.com/nikescar/egui-material3) by an automatic translation
pipeline. **This is not a working library yet.** Nothing here was written or fixed by hand; every
`.blood` file at the top level is pipeline output, and it will be replaced as the pipeline improves.

## Where it stands

| | Count |
| --- | --- |
| Components that render in Blood | **1 of 66** (divider) |
| Constants written | 6,175 |
| Functions written | 338 (the divider widget, the theme and colour scheme, colour maths, carousel, shapes, sliders ...) |
| Record types written | 226 (structs and enums) |
| Source functions and constants not written yet | 3,278 of 9,666 (reasons in `docs/gaps.json`) |

`blood check` passes on everything that is written (Blood 0.0.28; the package depends on Blood's
`ui` for colours, points and ids). What is not written is left out, never replaced by something
simpler. The most common reasons (one function can have several): closures (1,161), methods on
types whose fields Blood can't hold yet (1,084), locals whose type the model doesn't keep (760),
signatures with egui types (412), numbers without a type (371) and methods no concept answers yet (362).

How an egui widget becomes Blood: `Widget::ui(self, ui)` becomes `T.ui(this, mut v: ui.View<Msg>, ...)`;
the area egui allocates becomes one `v.canvas` node of that size, its painter the canvas; values egui
keeps in its context for the whole app (the theme) and the area the caller offers (`amb_avail`) are
passed in as parameters.

`docs/divider-side-by-side.png` shows the first component that renders: the original egui divider on
the left (egui's own drawing, rasterized on the CPU) and the Blood kitchen-sink slot on the right.
`docs/kitchen-sink-2.png` is the kitchen sink now, `docs/side-by-side-1.png` the first sheet of every
component (all empty then), and `docs/kitchen-sink/view.blood.txt` the generated kitchen-sink page.

## Licence

egui-material3 is dual-licensed MIT OR Apache-2.0. Its licence texts and credits are kept as
`LICENSE-MIT-ORIGINAL`, `LICENSE-Apache-2.0-ORIGINAL` and `CREDITS-ORIGINAL.md`; this port is under
the same terms. "Material Design" is Google's; this project is not affiliated with Google or with the
egui-material3 authors.
