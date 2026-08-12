# BRKSYNTH_modal

**Compact physical-modeling synth core for BRKTRK and other hosts.**  
Modified GPLv3 work derived from [RipplerX](https://github.com/tiagolr/ripplerx) 1.5.18.

[Русская версия](README.ru.md) · [Benchmarks](BENCHMARKS.md) · [Live web demo](https://brksnth.myldy.ru)

## Why this exists

BRKTRK needs instruments that can run from the same DSP source in native and WebAssembly hosts, with bounded CPU/memory behavior, deterministic state and sample-accurate control. RipplerX already had an excellent physical-modeling foundation; BRKSYNTH_modal takes that sound engine in a different product direction: **a small synth-only core rather than a desktop plug-in/application**.

The public repository deliberately contains the engine, not the product shell.

## What is here

- dependency-free C++17 DSP core;
- dual-resonator physical modeling;
- 12 model families: String, Beam, Squared, Membrane, Plate, Drumhead, Marimba, Open Tube, Closed Tube, Marimba2, Bell and Djembe;
- up to 16 voices and 64 requested partials per resonator;
- parallel and serial coupling;
- `Stable`, `Reference` and `Wild` sound paths;
- deterministic note/lifecycle/state behavior for tracker-style hosting;
- stable numeric parameter identities;
- reversible `Full`, `Balanced`, `Economy` and `Draft` runtime quality policies;
- four-lane vector modal processing when enabled, with a scalar reference path.

## What is intentionally not here

- JUCE, VST3/AU/LV2 or standalone plug-in wrappers;
- the BRKSNTH browser UI / AudioWorklet host;
- BRKTRK application/integration code;
- factory-bank packaging utilities;
- profiling tools, regression harnesses and the private evidence corpus;
- a claim of complete RipplerX compatibility.

The live demo above uses the same DSP core through a separate browser/WASM host.

## Performance snapshot

Matched same-runner comparison against the real RipplerX 1.5.18 processor, AMD EPYC 7763, Linux x86_64, 48 kHz, 128-frame blocks, 15 matched workloads:

| p99 BRKSYNTH_modal / RipplerX | Result |
| --- | ---: |
| Geometric mean ratio | **0.3265** |
| Median ratio | **0.3109** |
| Best / worst ratio | **0.1938 / 0.4680** |
| Cases with lower BRKSYNTH_modal p99 | **15 / 15** |

That is about **3.06× lower p99 wall time geometrically on this specific x86 benchmark**, with individual cases roughly **2.14×–5.16× lower**. It is *not* a blanket claim for ARM, browsers or every patch/workload.

Example p99 timings from the same quality-profile benchmark campaign:

| Patch | Full | Balanced | Economy | Draft |
| --- | ---: | ---: | ---: | ---: |
| Gong | 208.5 µs | 151.8 µs | 119.2 µs | 80.5 µs |
| Ride2 | 241.6 µs | 237.5 µs | 190.8 µs | 121.7 µs |
| Crash | 465.9 µs | 292.0 µs | 220.6 µs | 153.1 µs |

See [BENCHMARKS.md](BENCHMARKS.md) for sound-correlation figures, methodology and caveats.

## Build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

This produces the static `brksynth_modal` library. The core has no third-party runtime dependency.

To disable the architecture-specific vector kernel:

```bash
cmake -S . -B build -DBRKSYNTH_MODAL_ENABLE_VECTOR=OFF
```

Public headers live in `include/brk_modal/`.

## Sound compatibility and differences

`Reference` is the lane used when aligning behavior with the upstream RipplerX sound path. `Stable` is the bounded BRK-oriented musical path. `Wild` keeps less constrained interactions for more animated results.

The project does not claim sample identity with RipplerX. Noise-driven and heavily coupled patches can diverge structurally because the runtime, numeric path and deterministic excitation strategy differ. The goal is a compact, controllable physical-modeling instrument that remains musically useful under tracker/browser constraints.

## License and provenance

BRKSYNTH_modal is a **modified GPL-3.0 work derived from RipplerX**. The fork relationship is intentionally preserved. See [NOTICE.md](NOTICE.md), [PROVENANCE.yml](PROVENANCE.yml) and [LICENSE](LICENSE).

Downstream modifications are Copyright © 2026 Myldy design / Ilya Tolstoukhov. Upstream rights remain with Tiago Rodrigues and the RipplerX contributors.

## Project context

BRKSYNTH_modal is the first public synth engine from the broader **BRKSNTH** work: a family of modular instruments intended to plug into [BRKTRK](https://github.com/myldy20/BRKTRK) through a common synth-engine boundary.
