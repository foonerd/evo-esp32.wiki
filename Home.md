# evo-esp32

The evo fabric on a microcontroller: a standalone music player on an ESP32 touch panel, built the way an evo device is built. A declared catalogue describes the device; plugins stock its slots and never address each other; one steward owns the state and serves what the panel draws and what a phone or another player reads.

**Where the project stands.** The fabric exists and runs on the host, as an ordinary Rust workspace: the SDK with the audio slot contracts typed in, the steward, the catalogue tool, three audio plugins (a file source, a simulated decoder, a null output) and a host distribution that compiles its catalogue in, plays a track end to end and draws the companion's face from the projections. Every device-shaped crate builds for bare-metal RISC-V. No board runs it yet; it meets the board through the hardware layers of [volumio-esp-companion](https://github.com/foonerd/volumio-esp-companion), which has a firmware for the first board awaiting its bench run.

## Start here

| Page | What it is for |
| --- | --- |
| [[Hardware]] | The first board, what it has for a player, what it lacks, and what a carrier board adds. |
| [[Audio out]] | What the panel gives a DAC, the options recorded against it (Raspberry Pi DAC HATs, bare I2S modules, DAC chips from TI and ESS, a speaker amplifier, digital-out boards, and the Hymnal board), the carrier-board shape, the PCM5102A worked through, and what is still to prove on the bench. |

## How it is put together

```mermaid
flowchart LR
    core["evo-core<br/>the fabric on Linux"]
    audio["evo-device-audio<br/>the audio slot shapes"]
    esp["evo-esp32<br/>the fabric on an MCU"]
    comp["volumio-esp-companion<br/>hal · core · drivers · platform · firmware"]

    core -.->|concepts| esp
    audio -.->|slot shapes| esp
    comp ==>|crates by commit| esp
```

What carries from evo-core is the shape, not the code: a catalogue resolved when the firmware is built; plugin crates admitted in-process; a steward that owns subjects, emits happenings and serves projections; one network client protocol outward. Processes, Unix sockets and runtime admission have no equivalent on a microcontroller and are replaced by what does.

What this repository does not write: pins, bring-up, display, touch, IO expander, Wi-Fi, configuration store, HTTP, nor the pages themselves. Those are the companion project's crates, consumed by commit until its first tag. One hardware layer, two applications: the Volumio companion and this player. The panel here is a consumer of the steward's projections, drawing with the companion's `core`; the same pages, fed from the fabric instead of from a Volumio over the network.

```mermaid
flowchart TB
    sdk[sdk · no_std · plugin contract, slot contracts]
    steward[steward · no_std · the authority]
    cat[catalogue · std · the host tool, emits the catalogue as Rust]
    plugins[plugins/org.evoframework.* · stock the slots]
    host[distributions/host · the fabric on a desktop, panel to PNG]
    fw[firmware/&lt;board&gt; · the fabric on a board · none yet]

    steward --> sdk
    plugins --> sdk
    host --> steward
    host --> plugins
    host -. build.rs .-> cat
    fw --> steward
    fw --> plugins
    fw -. build.rs .-> cat
```

Arrows read "depends on". Plugins never depend on each other, nor on the steward; the steward never names a plugin.

## Two devices on one panel

| | Volumio companion | evo-esp32 player |
| --- | --- | --- |
| The engine | Volumio on a Raspberry Pi, over the network | The panel itself |
| Audio | None leaves the panel | I2S to an external DAC or amplifier; see [[Audio out]] |
| Needs on the panel | Power | Power, a stereo DAC and a jack on a carrier board |
| Repository | volumio-esp-companion | this one |
