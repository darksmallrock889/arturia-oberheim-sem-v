<h1 align="center">Arturia Oberheim Sem V - Analog Synth Emulation Plugin on Windows 10/11</h1>

<p align="center"><i>Arturia Oberheim Sem V is a software recreation of the classic Oberheim SEM synthesizer, packaged as a VST plugin for Windows. It is built for electronic music producers, composers, and sound designers who want that vintage two-oscillator tone inside a modern DAW without hunting down rare hardware.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Oberheim Sem V on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://darksmallrock889.github.io/arturia-oberheim-sem-v/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Arturia Oberheim Sem V

Arturia Oberheim Sem V is a virtual instrument plugin from Arturia that emulates the Oberheim SEM, a semi-modular analog synthesizer originally released in the mid-1970s. Unlike general-purpose soft synths that try to cover every sound, it focuses on one instrument: two oscillators feeding a modeled 12 dB/octave state-variable filter, with the same control layout and character as the original. Arturia's modeling goes beyond a sample library, reproducing the filter's response and the way the oscillators drift and interact.

The plugin was built for DAW-based music production on Windows, where it loads as a VST3 or VST2 instrument inside hosts like Ableton Live, FL Studio, Cubase, Reaper, and Bitwig. It sits alongside your other virtual instruments and effects, receives MIDI from your keyboard or piano roll, and returns audio into the mixer. Patch files are saved in Arturia's preset format and can be browsed, tagged, and shared through the included preset browser.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i5 / Ryzen 5 or better |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No dedicated GPU needed; internet for activation | Internet connection for Arturia Software Center |
| Storage | 1 GB free for plugin and presets | 2 GB free on an SSD |
| Host | VST3 or VST2 compatible DAW | 64-bit DAW with MIDI input configured |

## What It Does

* Generates sound from two modeled oscillators with continuously variable waveforms and sync.
* Routes both oscillators through a modeled SEM state-variable filter with lowpass, highpass, bandpass, and notch modes.
* Plays up to eight voices polyphonically, with per-voice modulation and velocity response.
* Runs an onboard arpeggiator with multiple modes, octave range, and tempo sync to the host.
* Provides a modulation matrix for routing envelopes, LFOs, and MIDI sources to oscillator, filter, and amplifier targets.
* Loads and saves presets through Arturia's browser, with tags, favorites, and folder organization.
* Syncs LFO and arpeggiator timing to the DAW transport so patterns stay locked to the project tempo.

## Why It's Useful

The original Oberheim SEM is a collector's item, and a working unit costs more than most home studios can justify. This plugin gives you the same oscillator and filter behavior inside your DAW, so you can reach for that warm, slightly unstable analog tone on a track without owning or maintaining hardware. If you have ever tried to get a soft synth to sit in a mix the way a SEM does, the difference is in the filter and the way the two oscillators beat against each other.

It also saves time in a real session. Loading the plugin and dialing in a patch takes seconds, and the preset browser lets you audition variations without rebuilding a sound from scratch. Because the arpeggiator and modulation matrix are built in, you can sketch a sequence or a modulated pad without adding separate MIDI or modulation plugins to the chain.

Finally, it removes the risk of a session breaking because a hardware synth is unplugged, untuned, or in for repair. The plugin state is saved with your project, so reopening a track months later brings back exactly the sound you left.

## Getting Started

1. Download the installer from your Arturia account and run it, then complete activation through the Arturia Software Center when prompted.
2. Open your DAW and add Arturia Oberheim Sem V as an instrument on a new MIDI track, either as VST3 or VST2.
3. In the plugin, click the preset browser and load a factory patch to confirm audio is reaching your output.
4. Set your MIDI input to your keyboard or controller in the DAW's track settings so notes trigger the plugin.
5. Play a few notes and move the filter cutoff to hear the SEM filter respond, then save the project.

## Common Tasks

**Design a warm bass patch.** Load an init patch, set Oscillator 1 to sawtooth and Oscillator 2 slightly detuned, then lower the filter cutoff and add a short filter envelope. Play in the low register and adjust the amp envelope release to taste.

**Sync an arpeggio to your project tempo.** Open the arpeggiator panel, enable it, and set the sync mode to the host clock. Choose an up-down pattern and set the rate to 1/16, then hold a chord to hear it run in time with the DAW.

**Route an LFO to the filter.** Open the modulation matrix, pick an LFO as the source and filter cutoff as the destination, then raise the amount. Adjust the LFO rate and shape to get anything from slow sweeps to rhythmic pulsing.

**Save a custom preset.** Dial in a sound, click Save in the preset browser, give it a name and tags, and store it in a user folder. It will appear in the browser for the next session.

## FAQ

### Does Arturia Oberheim Sem V work as a standalone application or only as a plugin?

It runs as a plugin inside a DAW. Arturia's installer may include a standalone version depending on the release, but the primary use is as a VST instrument in your host.

### Can I use my MIDI controller's knobs to control the SEM's parameters?

Yes. Right-click a parameter in the plugin and use MIDI learn to assign it to a hardware knob or fader, then save the mapping with the preset or as a global default.

### How many voices can I play at once?

The plugin supports eight-voice polyphony, which matches the behavior of the original SEM when expanded with the polyphonic keyboard.

### Are the factory presets editable, or are they locked?

Factory presets can be loaded and then modified freely. Saving changes creates a new user preset, leaving the original factory patch untouched.

## Notes

Arturia and Oberheim are trademarks of their respective owners. Arturia Oberheim Sem V is an Arturia product; this page describes it for informational purposes and is not affiliated with either company.