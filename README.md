# GRAIN-FORGE

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/GrainForge.png" height="380" alt="GRAIN-FORGE in VCV Rack">

A clock-locked stereo effects chain. Beat shuffling, glitch, a robot vocoder, and a gate and filter lock to the clock, followed by a warp delay whose repeats feed back through the robot and pulse stages.

## In this repo

Module: **GRAIN-FORGE**. Code as in SynTHBloK 2.4.1:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/KnobTicks.hpp`](src/KnobTicks.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/SynTHBloKGrainForge.cpp`](src/SynTHBloKGrainForge.cpp)
- [`src/SynTHBloKGrainForge.hpp`](src/SynTHBloKGrainForge.hpp)
- [`src/SynTHBloKGrainForge_dsp.hpp`](src/SynTHBloKGrainForge_dsp.hpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-GrainForge/commits): from when GRAIN-FORGE was its own plugin, then these updates from SynTHBloK
- [Every change to `src/SynTHBloKGrainForge.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKGrainForge.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
