<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/60-cycle-logo-light.svg">
    <img src="assets/60-cycle-logo-dark.svg" alt="60 Cycle" width="420">
  </picture>
</p>

<p align="center">
  <b>Free audio plugins and guitar rigs for Windows, macOS and Linux.</b>
</p>

<p align="center">
  <a href="https://plectrify.com"><img src="https://img.shields.io/badge/plectrify.com-website-2f81f7" alt="Website"></a>
  <a href="https://ko-fi.com/patrickiel"><img src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>
</p>

## Projects

| | What it is | Formats |
| --- | --- | --- |
| **[plectrify](https://github.com/60cycle/plectrify)** | Your pedalboard, without the DAW. Chain amp sims and pedal plugins, split into parallel lanes, map knobs and save whole rigs. One-click TONE3000 captures. | Standalone |
| **[box4](https://github.com/60cycle/box4)** | Runs the original firmware of the DL4, MM4 and FM4 stompboxes on an emulated 8051 + DSP56300. | VST3 · Standalone |
| **[redbean](https://github.com/60cycle/redbean)** | Runs the original Line 6 PODxt firmware on an emulated 8051 + SHARC DSP. Bring your own firmware. | VST3 · AU · Standalone |
| **[echodock](https://github.com/60cycle/echodock)** | Runs the original ToneCore Echo Park DSP program on an emulated DSP56364. Bring your own firmware. | VST3 · AU · Standalone |
| **[prism-spiral](https://github.com/60cycle/prism-spiral)** | Pitch-shifting harmonizer with a magic feedback loop. | VST3 · AU · LV2 · Standalone |
| **[reverbatim](https://github.com/60cycle/reverbatim)** | Turns any impulse response into an algorithmic reverb you can play with: longer, darker, wider, frozen. | VST3 · AU |

Downloads are on each project's **Releases** page.

## How the emulators work

The hardware plugins don't model the sound of a pedal. They boot the pedal's own firmware on emulations of its chips (the 8051 control CPU plus a Motorola DSP563xx or Analog Devices SHARC), so the algorithms are the originals.

## Support

Everything here is free and open source. If it ends up in your rig, a coffee on [Ko-fi](https://ko-fi.com/patrickiel) keeps it going. ☕
