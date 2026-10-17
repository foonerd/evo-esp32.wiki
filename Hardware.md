# Hardware

The first board, what it has for a player, what it lacks, and what a carrier board adds. Facts are from Waveshare's schematic and board repository and the ES8311 data sheet, read 17 October 2026; sources at the end.

## The first board

Waveshare ESP32-C5-Touch-LCD-2.8, the same board the Volumio companion starts on. Its parts and pin map are on the companion wiki's [Boards](https://github.com/foonerd/volumio-esp-companion/wiki/Boards) page; the headers are on its [Connections](https://github.com/foonerd/volumio-esp-companion/wiki/Connections) page. This page covers only what a player adds to that.

| Part | What it gives a player | What it does not |
| --- | --- | --- |
| ESP32-C5-WROOM-1 | One RISC-V core at up to 240 MHz, 384 KB SRAM, 8 MB PSRAM, 32 MB flash, dual-band Wi-Fi | A second core. Which codecs and sample rates it decodes in time is the first thing to measure, not assume. |
| ES8311 codec | A DAC and an ADC on the board's I2S (BCLK GPIO 24, LRCK GPIO 25, data out GPIO 27, data in GPIO 26), no external master clock | Stereo. The ES8311 is a mono codec: one DAC channel, one analogue output pair. |
| NS4150B amplifier, speaker header | A small speaker, 8 Ω 2 W, in the box | A line or headphone output. There is no jack on the board. |
| TF card slot | Local files, up to 64 GB, on the SPI bus shared with the display | — |
| Onboard microphone | Voice input through the codec's ADC | — |
| Battery header, charger | Portable use | — |

## Audio out

Two routes, both off the board.

| Route | How | Trade |
| --- | --- | --- |
| Mono line out | The ES8311's analogue output brought to a jack on the carrier board, the speaker amplifier left off | Simplest; mono. |
| Stereo line out | An external I2S DAC on the carrier board, driven from free GPIOs through the ESP32-C5's GPIO matrix | Stereo; the carrier board gains a DAC, a regulator for it and the jack. |

Free GPIOs on the board's headers, from the schematic:

| Header | Pins | Free GPIOs | Note |
| --- | --- | --- | --- |
| J8, SH1.0 12-pin | GND, USB 5 V, USB D−, USB D+, GND, 3V3, GPIO 2, GPIO 3, EXIO6, EXIO7, BOOT0, CHIP_PU | GPIO 2, GPIO 3 | Also carries USB and 5 V: the one cable from the panel to a carrier board. |
| J6, UART 4-pin | RXD (GPIO 12), TXD (GPIO 11), 3V3, GND | GPIO 11, GPIO 12 | UART0, the serial console by default; free once the console is moved to the USB port. |
| J5, I2C 4-pin | SCL (GPIO 1), SDA (GPIO 0), 3V3, GND | none | The board's own shared I2C bus: touch, IO expander, codec, IMU, clock and humidity sensor hang on it. Not available for I2S. |

A stereo I2S DAC needs three signals (bit clock, word clock, data) and four free GPIOs are on the headers, so the stereo route fits without touching the board. One constraint shapes it: the ESP32-C5 has a single I2S controller, and its transmit channel is already wired to the onboard ES8311 (BCLK GPIO 24, LRCK GPIO 25, data out GPIO 27). An external DAC does not get an I2S of its own; it is a second listener on that same transmit channel. The GPIO matrix can present the one channel's clocks and data on the header pins as well as the internal ones, so the external DAC and the codec hear the same stream; the codec's output is then simply left unused, or the codec is powered down over I2C. Which rates and bit depths the shared channel supports with the DAC chosen is settled when the first DAC is on the bench.

## The carrier board

A carrier board for this panel, for either device on it, carries: 5 V to the panel and USB from the panel to a jack at the back of the box, both through J8; the panel's reset and boot through J8's CHIP_PU and BOOT0 if buttons are wanted on the box. For the player it adds the audio route above and its jack. Nothing on the carrier board is needed by the Volumio companion beyond power.

## Sources

- Waveshare's board repository, with the schematic and the board-connections table: https://github.com/waveshareteam/ESP32-C5-Touch-LCD-2.8
- ES8311 data sheet, Everest Semiconductor, "Low Power Mono Audio CODEC": https://files.waveshare.com/wiki/common/ES8311.DS.pdf
- Espressif, ESP32-C5 data sheet (I2S peripherals, GPIO matrix): https://documentation.espressif.com/esp32-c5_datasheet_en.pdf
