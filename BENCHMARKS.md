# BRKSYNTH_modal performance notes

[Русская версия](BENCHMARKS.ru.md)

These numbers are published to show what has actually been measured, not to turn one machine into a universal marketing claim.

## 1. Matched RipplerX comparison

Reference processor: RipplerX 1.5.18, real `AudioProcessor`/DSP path.  
Candidate: BRKSYNTH_modal Reference path.  
Machine: AMD EPYC 7763, Linux x86_64, 2 logical CPUs exposed.  
Audio: 48 kHz, 128-frame blocks.  
Workloads: 15 matched cases using Init, Gong, Ride2, Flute and Kalimba at 1, 4 and 8 voices.

Final p99 BRKSYNTH_modal/RipplerX ratios:

- geometric mean: **0.3265**;
- median: **0.3109**;
- minimum: **0.1938**;
- maximum: **0.4680**;
- BRKSYNTH_modal below RipplerX p99 in **15/15** cases.

Equivalent wording: about **3.06× lower geometric-mean p99 wall time** in this specific benchmark, with individual cases approximately **2.14×–5.16× lower**.

This does not prove the same ratio on ARM, inside an AudioWorklet, on a thermally constrained handheld, or for arbitrary patches.

## 2. Quality / CPU trade-off

Audio metrics compare each runtime quality profile against Full. The authored patch itself is not destructively rewritten; returning to Full restores the complete model.

| Patch | Profile | p99 | Correlation vs Full | Interpretation |
| --- | --- | ---: | ---: | --- |
| Gong | Full | 208.5 µs | 1.0000 | authored reference |
| Gong | Balanced | 151.8 µs | 0.9980 | very close |
| Gong | Economy | 119.2 µs | 0.9963 | strong saving, small change |
| Gong | Draft | 80.5 µs | 0.9886 | aggressive but still close |
| Ride2 | Full | 241.6 µs | 1.0000 | authored reference |
| Ride2 | Balanced | 237.5 µs | 1.0000 | source already requests 32+32 modes |
| Ride2 | Economy | 190.8 µs | 0.9862 | useful trade-off |
| Ride2 | Draft | 121.7 µs | 0.7489 | metallic tail changes materially |
| Crash | Full | 465.9 µs | 1.0000 | authored reference |
| Crash | Balanced | 292.0 µs | 0.7573 | audible structural change possible |
| Crash | Economy | 220.6 µs | 0.4564 | substantial change |
| Crash | Draft | 153.1 µs | 0.2886 | explicitly lossy |

The data is the reason BRKSYNTH_modal does not pretend that one global partial-count cut is perceptually transparent for every model.

## 3. Sound alignment against upstream

After Reference-path gain calibration, the 56-case matched corpus measured:

- mean raw RMS difference: **+0.0736 dB**;
- median raw RMS difference: **+0.4374 dB**;
- median raw waveform correlation: **0.97697**;
- median diagnostic correlation after onset/gain alignment: **0.97685**;
- median diagnostic normalized RMSE: **0.21467**.

Noise-heavy and strongly coupled programs remain the main structural outliers. In particular, Ride2/Crash contain long noise excitation; upstream uses `std::rand()` while BRKSYNTH_modal uses a deterministic generator, so one short render is not expected to waveform-null.

## 4. Browser/mobile status

The browser host is not part of this public repository, but it is useful context for the intended deployment.

A representative Android acceptance session at 48 kHz / 128 frames, using Balanced and dense normal playing/editing, recorded:

- outer host processing mean: **0.546879 ms**;
- sampled WASM mean: **0.522103 ms**;
- maximum active/effective voices: **8 / 8**;
- maximum modal work: approximately **512 units**;
- no audible crackle during normal playing, parameter edits or preset switching in the accepted session.

A browser background/minimize transition produced one separate crackle and is treated as host scheduling/visibility behavior rather than a core DSP acceptance failure.

## 5. What not to infer

Do not read these numbers as:

- “always 3× faster than RipplerX”;
- “sample-identical to RipplerX”;
- “every quality profile is transparent”;
- “the same timings apply to ARM or every browser”.

The project keeps performance claims tied to a named workload, platform, sample rate and block size.
