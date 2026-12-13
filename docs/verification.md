# Checking the math and animation port

A passing replay means that the selected Rust functions returned the recorded
JavaScript values on these inputs. It says nothing about the rest of the
1,317-export inventory, the renderer, or future inputs. For images, use the
[official grader](grader.md) and the [Metal comparison](metal.md).

## Reproduce the comparison

Use the [pinned three.js checkout](../README.md#building), Node 24, Rust 1.97 or
newer with rustfmt and Clippy, and
[Rust Anything](https://github.com/erkamyaman/rust-anything) with the
`contract` command. The check builds a local N-API adapter. It requires
no GPU, npm installation in three.js, subscription or hosted service.

```sh
# In a separate rust-anything checkout, build the CLI with cargo build --locked.
export RUST_ANYTHING=/absolute/path/to/rust-anything/target/debug/rust-anything
export THREE_JS_DIR="$HOME/src/vendor/three.js"
tools/verify/run.sh
```

The script checks three.js commit `5f610f5` and copies five unchanged JS
files into a new directory under `target/verify-*/`. The [adapter](../tools/verify/sample.js)
calls the upstream `BezierInterpolant` with a unit time interval and two
control points. Its constructor takes plain arrays, so the sampler uses JS
Number precision. Fourteen deterministic `MathUtils` exports are checked
directly. The random helpers, UUIDs, quaternion mutation and typed-array
conversions are outside this comparison.

Each run saves three reports in the printed directory.

| File | What to check |
| --- | --- |
| `original.json` | Digest and export list recorded before building the port. The script also checks that every explicit input survived and every call returned. |
| `math-gate.json` | The gate on the four production source files for math, interval search, linear fallback and Bézier interpolation, with a minimal module tree. Includes held-out inputs. |
| `full-replay.json` | The same adapter rebuilt against this workspace's complete `three-rs` crate, replayed against the original digest. |

Running the static gate on the entire dependency also scans the renderer,
examples in nested crates and the Node image grader. It flags size, file
access and subprocesses. The isolated gate and full replay answer different
questions. The full library has no passing static gate here.

## A green result that missed a bug

In a disposable build we made a wrong shortcut return `t` whenever the two
handles coincide and `0 < t < 1`. It passed all 4,308 initial calls. Only 33
of the 449 curve calls landed inside the segment. None of those 33 exercised
the shortcut.

The script adds 63 interior times for each of eight shapes. At
`t = 0.015625` and handles `[0, 1, 0, 1]`, Three returns
`0.5781250002259539`. The shortcut returns `0.015625`.

| Build tested locally | Mismatches in 4,812 recorded calls |
| --- | ---: |
| Always use linear interpolation | 542 |
| Swap time and value coordinates | 466 |
| Linearize coincident handles | 63 |
| Unchanged production implementation | 0 |

The local run had 4,809 distinct function and argument combinations. Of 953
curve calls, 537 sampled the interior. The math gate additionally compared
383 fresh and 592 perturbed inputs with seed 187. The comparison was exact.
These counts describe this run and can change with the CLI's generator.

## Play a clip

Run `cargo run --locked --example bezier_clip` to play a one-second hop.
[The example](../examples/bezier_clip.rs) uses `SceneResolver` and
`AnimationMixer` to move a `Group` without opening a window. Halfway through,
the node reaches `(0.778953, 0.750000, 0.000000)`. At one second the loop
starts over. The five printed positions match the JS mixer to six decimals.

`AnimationClip::parse` reads interpolation mode `2303`. In each tangent
array, supply one `[time, value]` pair per key and component, flattened in
key order. The handle times are absolute. The track uses a linear fallback
when a tangent array is missing. A pair of arrays with incorrect lengths or
nonnumeric coordinates is an error.

```rust
use three_rs::animation::AnimationClip;

let clip = AnimationClip::parse(&serde_json::json!({
    "name": "ease", "fps": 30, "tracks": [{
        "name": ".weight", "type": "number", "interpolation": 2303,
        "times": [0, 30], "values": [0, 1],
        "settings": {
            "inTangents": [0, 0, 8, 1],
            "outTangents": [7, 0, 30, 1]
        }
    }]
})).unwrap();
let mut sampler = clip.tracks[0].create_interpolant(None).unwrap();
assert!((sampler.evaluate(0.5)[0] - 0.7789532807934993).abs() < 1e-12);
```

`cargo test -p three-rs --test animation_keyframe_track --test animation_animation_mixer bezier`
covers the clip boundary separately. Parsed Bézier keys and handles round
through `Float32Array` precision before and after conversion from frames.
The mixer test uses three independently timed channels and reverse seeks.

**Editing differs intentionally from the pinned JS revision.** This implementation
keeps handles aligned during trim, shift, subclip extraction and conversion
to additive animation. Optimization preserves keys with handles because equal
endpoints can still describe a moving curve. The JS editing methods can leave
old handle positions attached to new keys or discard such curves. The
sampling checks above do not claim equivalence for these editing operations.
