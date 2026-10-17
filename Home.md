# evo-esp32

The evo fabric on a microcontroller: a standalone music player on an ESP32 touch panel, built the way an evo device is built. A declared catalogue describes the device; plugins stock its slots and never address each other; one steward owns the state and serves what the panel draws and what a phone or another player reads.

**Where the project stands.** Concept. Nothing builds yet. The fabric is written and tested on the host first, as an ordinary Rust workspace, and meets the board through the hardware layers of [volumio-esp-companion](https://github.com/foonerd/volumio-esp-companion) as those light up.

## Start here

| Page | What it is for |
| --- | --- |
| [[Hardware]] | The first board, what it has for a player, what it lacks, and what a carrier board adds. |

## How it is put together

```mermaid
flowchart LR
    core["evo-core<br/>the fabric on Linux"]
    audio["evo-device-audio<br/>the audio slot shapes"]
    esp["evo-esp32<br/>the fabric on an MCU"]
    comp["volumio-esp-companion<br/>hal · drivers · platform · firmware"]

    core -.->|concepts| esp
    audio -.->|slot shapes| esp
    comp ==>|crates by tag| esp
```

What carries from evo-core is the shape, not the code: a catalogue resolved when the firmware is built; plugin crates admitted in-process; a steward that owns subjects, emits happenings and serves projections; one network client protocol outward. Processes, Unix sockets and runtime admission have no equivalent on a microcontroller and are replaced by what does.

What this repository does not write: pins, bring-up, display, touch, IO expander, Wi-Fi, configuration store, HTTP. Those are the companion project's crates, consumed by tag. One hardware layer, two applications: the Volumio companion and this player.

## Two devices on one panel

| | Volumio companion | evo-esp32 player |
| --- | --- | --- |
| The engine | Volumio on a Raspberry Pi, over the network | The panel itself |
| Audio | None leaves the panel | I2S to a DAC; see [[Hardware]] |
| Needs on the panel | Power | Power, a stereo DAC and a jack on a carrier board |
| Repository | volumio-esp-companion | this one |
