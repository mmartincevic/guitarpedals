# BiasLab

A guitar-pedal workbench that runs in your browser. Build a pedal stage by stage (transistor, op-amp, clipper, tone stack, volume), watch the circuit simulate, and listen to it through an amp simulation.

**Open it: https://mmartincevic.github.io/guitarpedals/**

Use Edge or Chrome on a desktop or laptop. Nothing to install; start the Listen panel with headphones and a low volume.

## What you can do

- Pick a transistor, JFET, MOSFET or op-amp stage and a biasing style. The app shows the DC bias point, collector / emitter / base voltages, hFE, headroom and the formulas behind them.
- Change any part value and see the waveform, spectrum / THD and frequency response change.
- Choose the clipping: soft or hard diodes, MOSFET, LED or zener.
- Load simplified versions of well-known pedals, view them as a schematic or on a breadboard.
- **Listen**: the pedal plays over guitar recordings through a clean or a crunch amp simulation. Switch the pedal on and off and turn the amp knobs.

The numbers shown for parts are typical values for orientation only. Check the manufacturer's datasheet before building anything. Brand names belong to their owners; BiasLab is not affiliated with them.

## License

Copyright (c) mmartincevic. All rights reserved. The guitar recordings in `guitarclips/` are the author's own. You may use the web app; you may not copy, modify or redistribute it or its recordings without permission.
