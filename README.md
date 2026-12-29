# Struay

A sampled grand piano that can dissolve into granular soundscapes. VST3, Audio Unit and CLAP instrument and standalone app on macOS, VST3 and CLAP on Windows, built with JUCE on the Salamander Grand Piano V3 samples (Yamaha C5).

![Struay interface](docs/interface.png)

## Quick start

1. Install it with [Audio by Fintonlabs](https://github.com/justynroberts/audio-by-fintonlabs/releases/latest) (Mac and Windows), or take the disk image from this repo's releases. Let the installer fetch the piano samples as well (about 720 MB). Then quit and reopen your music software so it sees the plug-in.
2. Add Struay to a MIDI or instrument track and open its window.
3. Look at the status text at the top right. It reads "Loading the piano" for a moment and Struay makes no sound until that has finished.
4. If it reads "Piano samples not found / click to locate", Struay stays silent. Fetch the samples with the installer, or click the text and choose "Locate the sample folder...".
5. The first preset, `Struay`, is a plain grand piano. Play from your keyboard or click the keys along the bottom of the window.
6. Click the preset name to open the list and try `Island Mist` from Clouds or `Black Ice` from Frozen. The arrows either side of the name step through the presets.
7. The two LEVEL dials set the balance: the one under PIANO is the piano and the one under GRAINS is the grain cloud. Turn the first down and the second up to go from piano to texture.
8. FELT softens the piano, and REVERB, under SPACE, sets how much of the hall you hear. Hold the pointer over a dial to read its value.
9. There is no button for saving a preset: the sound is saved with your project. If memory is short, click the status text and pick "Light - 4 velocity layers".

The rest of this page covers the details.

## What it does

**Piano.** Up to 16 velocity layers per note, continuous half-pedalling and re-pedalling, release resonances, key and pedal noises, and a modelled sympathetic wash when the dampers are up. `Felt` moves towards a soft, close felt-piano tone.

**Grains.** Every held key owns a cloud of grains taken from that note's own recording. The read position can travel through the note, freeze, or run backwards; grains can scatter in time, pitch, octave and stereo position. The quiet tail of each note is lifted so a decaying piano note becomes a sustained texture.

**Space.** Tape wow and warmth, a cross-fed delay, and a large modulated reverb with an octave-up shimmer path. A limiter sits on the output.

42 presets in six groups (Piano, Tape, Clouds, Frozen, Deep and Strange) run from a plain concert grand (`Struay`, `Concert Hall`, `Felt`) to pure texture (`Black Ice`, `Aurora`, `Swarm`). The arrows step through them and the name opens the list.

## Install

Get it from [Audio by Fintonlabs](https://github.com/justynroberts/audio-by-fintonlabs), which can also fetch the piano samples. On a Mac, Logic and GarageBand use the Audio Unit, which starts with version 0.3.0, and other music software the VST3.

## Building (Mac)

Requirements: Xcode command line tools, CMake 3.22 or later, Git.

```sh
git clone --recurse-submodules <this repository>
cd struay
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target Struay_VST3 Struay_AU Struay_Standalone
```

The samples go in `~/Library/Application Support/Struay/SalamanderGrandPiano`. Copy `Struay.component` into `~/Library/Audio/Plug-Ins/Components` and `Struay.vst3` into `~/Library/Audio/Plug-Ins/VST3`, then run `auval -v aumu Stry Fntl`.

## Building (Windows)

Requirements: Visual Studio 2022 with the "Desktop development with C++" workload, CMake 3.22 or later, Git.

```powershell
git clone --recurse-submodules <this repository>
cd struay
./scripts/fetch-samples.ps1
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release --target Struay_VST3 Struay_Standalone
```

Outputs:

- `build/Struay_artefacts/Release/VST3/Struay.vst3`
- `build/Struay_artefacts/Release/Standalone/Struay.exe`

To use the plugin in a DAW, copy the `Struay.vst3` folder into `C:\Program Files\Common Files\VST3`.

## Samples

The samples are not stored in this repository. `scripts/fetch-samples.ps1` downloads them (about 720 MB) into `samples/`. A development build looks there first. Otherwise click the status text at the top right of the plugin and choose "Locate the sample folder...". The same menu sets how many velocity layers are loaded: 4 (about 310 MB of memory), 8 (about 630 MB) or 16.

## Checks

```powershell
cmake --build build --config Release --target StruayRenderTest StruayHostTest
./build/StruayRenderTest_artefacts/Release/StruayRenderTest.exe renders
./build/StruayHostTest_artefacts/Release/StruayHostTest.exe build/Struay_artefacts/Release/VST3/Struay.vst3
```

`StruayRenderTest` plays a phrase through every preset, writes WAV files and an interface snapshot to `renders/`, and fails on silence, clipping or bad samples. `StruayHostTest` loads the built VST3 through JUCE's VST3 host and checks that it produces sound and opens its editor. On a Mac it takes `Struay.component` too.

## Layout

| Path | Contents |
|---|---|
| `src/SampleLibrary.*` | Background loading of the FLAC samples into memory |
| `src/PianoEngine.h` | Piano voices, pedalling, resonances, noises |
| `src/GranularEngine.h` | Per-key grain clouds |
| `src/Effects.h` | Tape, delay, shimmer reverb |
| `src/PluginProcessor.*` | Parameters, MIDI, signal chain, presets, state |
| `src/PluginEditor.*` | The interface |

## Credits and licences

- Struay's own code is under the MIT licence (`LICENSE`).
- **Salamander Grand Piano V3** by Alexander Holm, retuned by Markus Fiedler, SFZ reconstruction by kinwie. Licensed CC BY 3.0. Anything distributed with these samples must credit Alexander Holm.
- **JUCE** is used under its AGPLv3 option. Distributing binaries built this way means offering the source under AGPLv3, unless a commercial JUCE licence is bought.
