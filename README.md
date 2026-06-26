# Groovizer MIDI FX

Groovizer is a Logic Pro AU MIDI FX for generating drum grooves from GM drum input.

It combines three workflows:

- **Timeline designer**: add, select, delete, randomize, and drag-out generated groove regions.
- **Live trigger**: incoming GM drum notes trigger generated grooves immediately.
- **Step input**: incoming GM drum notes write regions at Groovizer's internal cursor and advance it.

Generated output uses the General MIDI drum layout, with MIDI channel 10 as the default output channel.

## Build

```sh
cmake -B build -S . -DJUCE_DIR=/Users/santiagotrejo/Desktop/JUCE
cmake --build build --target GroovizerMidiFx_AU --config Release
```

The build copies the Audio Unit to:

```text
~/Library/Audio/Plug-Ins/Components/Groovizer.component
```

Validate the installed AU:

```sh
auval -v aumi Grvz StSm
```

If Logic does not show Groovizer immediately, rescan Audio Units or restart Logic.

## Controls

- **Groove Style**: idiomatic style family, including rock, funk, gospel, boom bap, trap, house, techno, drum and bass, jazz, reggae, Latin, cinematic, analog, and chiptune styles.
- **Trigger**: how the incoming GM pad steers the generated pattern.
- **Phrase**: groove, fill, pickup, breakdown, build, or ending.
- **Feel**: straight, swing, shuffle, laid back, pushed, machine tight, or triplet roll.
- **Bars, Density, Swing, Humanize, Fill, Variation, Ghosts**: phrase generation controls.
- **Live**: incoming MIDI triggers generated phrases.
- **Step In**: incoming MIDI writes generated phrases into the timeline.
- **Timeline**: host-synced playback of Groovizer regions.
- **Pass In**: passes original input notes through alongside generated output.

## Tests

```sh
cmake --build build --target GroovizerTests --config Release
./build/GroovizerTests_artefacts/GroovizerTests
```
