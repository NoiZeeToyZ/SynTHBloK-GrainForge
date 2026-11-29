# SynTHBloK GRAIN-FORGE

[![Fuzz test](https://github.com/NoiZeeToyZ/SynTHBloK-GrainForge/actions/workflows/fuzz.yml/badge.svg)](https://github.com/NoiZeeToyZ/SynTHBloK-GrainForge/actions/workflows/fuzz.yml)

A free VCV Rack 2 plugin by **NoiZee ToyZ** (part of the SynTHBloK series).

![GRAIN-FORGE](images/GrainForge.png)

| Module | What it does |
|---|---|
| **GRAIN-FORGE** | Beat shuffler, glitch, robot vocoder, clock-locked gate/filter and a warp delay whose repeats loop back through the robot and pulse stages; clock-locked stereo FX chain |

## Install

In VCV Rack 2: **Library**, search **SynTHBloK GRAIN-FORGE**, **Add**.

## Build

```
make RACK_DIR=/path/to/Rack-SDK   # or: make dist / make install
```

## Testing

Every module is fuzz-tested on each change and weekly: built with AddressSanitizer + UBSan and given thousands of random actions (knobs, 0-16 channel inputs, NaN / Inf voltages, sample-rate changes, reset / bypass, save + load). See the Fuzz badge above. It uses the public [Module Fuzzer for VCV Rack](https://github.com/marketplace/actions/module-fuzzer-for-vcv-rack) GitHub Action.

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.
