# BRKSYNTH_modal — attribution and modification notice

BRKSYNTH_modal is a modified work derived from **RipplerX** by Tiago Rodrigues (`tiagolr`) and contributors.

- Upstream project: RipplerX
- Upstream repository: https://github.com/tiagolr/ripplerx
- Upstream baseline used for BRKSYNTH_modal sound-path alignment: version 1.5.18, commit `e9f6537e5e3d6c648b2463e6a90f15e5f612bb75`
- Upstream license: GNU General Public License version 3
- Downstream project: BRKSYNTH_modal / Myldy design
- Downstream modifications: Copyright © 2026 Myldy design / Ilya Tolstoukhov
- Relevant downstream modification/release date: 2026-08-12
- Downstream license: GNU GPL version 3 (`GPL-3.0-only`)

The downstream work removes the JUCE/DAW/product wrapper and adapts the physical-modeling engine for a bounded, dependency-free synth runtime intended for BRKTRK and compatible hosts. It also adds deterministic state/event semantics, BRK-specific sound profiles, scalable quality policies, fixed voice/modal capacities and architecture-specific vector processing.

BRKSYNTH_modal is **not** presented as a clean-room implementation, an independently relicensable implementation, or a full RipplerX replacement. Downstream changes and downstream bugs must not be attributed to the upstream author.

The complete GNU GPL v3 text is provided in `LICENSE`. This repository intentionally contains the preferred source form and build instructions for the public DSP core it distributes.
