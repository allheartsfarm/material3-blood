# material3-blood 0.0.1 (unfinished, generated)

Material Design 3 for [Blood UI](https://blood-lang.org), generated from the Rust crate
[egui-material3 0.37.1](https://github.com/nikescar/egui-material3) by an automatic translation
pipeline. **This is not a working library yet.** Nothing here was written or fixed by hand; every
`.blood` file at the top level is pipeline output, and it will be replaced as the pipeline improves.

## Where it stands

| | Count |
| --- | --- |
| Components that render in Blood | **0 of 66** |
| Constants written | 6,154 |
| Functions written | 75 (colour maths, carousel, shapes, sliders, time picker helpers ...) |
| Record types written | 217 (structs and enums) |
| Source functions and constants not written yet | 3,437 of 9,666 (reasons in `docs/gaps.json`) |

`blood check` passes on everything that is written (Blood 0.0.28; the package depends on Blood's
`ui` for colours, points and ids). What is not written is left out, never replaced by something
simpler. The most common reasons (one function can have several): methods on types whose fields
Blood can't hold yet (1,111), closures (1,089), locals whose type the model doesn't keep (953),
signatures with egui types (492), pattern matches (434) and panics (407).

`docs/side-by-side-1.png` shows every component: the original crate's own egui test picture on the
left, the Blood kitchen-sink slot on the right (all empty today). `docs/kitchen-sink/view.blood` is
the generated kitchen-sink page.

## Licence

egui-material3 is dual-licensed MIT OR Apache-2.0. Its licence texts and credits are kept as
`LICENSE-MIT-ORIGINAL`, `LICENSE-Apache-2.0-ORIGINAL` and `CREDITS-ORIGINAL.md`; this port is under
the same terms. "Material Design" is Google's; this project is not affiliated with Google or with the
egui-material3 authors.
