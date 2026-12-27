<div align="center">

# Antenna designer

**From a frequency to a finished antenna, with hardware-store materials.**

A web page that calculates a radio antenna and shows you how to build it, feed it and tune it.
It is one HTML file, and it works offline.

<img src="docs/images/designer.png" width="800" alt="The form of the antenna designer: antenna type, band, frequency, conductor, diameter and mounting, with a J-pole for 145 MHz as the result">

</div>

## What you get

- **Sizes that fit your material.** The page corrects the lengths for the conductor diameter, the wire insulation, and the plastic or wood near the antenna.
- **A complete build plan.** Each design has a drawing, a cutting list, materials, tools and numbered steps.
- **No ferrite to buy.** You make the choke or balun from coax, or from copper foil or pipe.
- **Tuning without guesses.** Every design starts a little long. Type the frequency where you measured the lowest SWR, and the page tells you how many millimetres to change.
- **Stable antennas.** The designs prefer a wide low-SWR range to the highest gain.
- **Easy to keep and share.** Print the design, save it as a PDF, or bookmark it: the page address keeps your inputs.

## Quick start

1. Download or clone this repository.
2. Open `index.html` in a browser. There is nothing to install.
3. Choose the antenna type, the band and the conductor.
4. Print the design, or save it as a PDF.

To tune the antenna, you need an instrument that measures SWR, such as an antenna analyser.

## Antennas

| Antenna | Signal | Gain | Work |
| --- | --- | --- | --- |
| Dipole | To both sides of the wire | 2 dBi | Easy |
| Ground plane | The same in all directions | 1 to 2 dBi | Easy |
| Sleeve dipole | The same in all directions | 2 dBi | Medium |
| J-pole | The same in all directions | 2 dBi | Medium |
| Franklin collinear | The same in all directions, stronger to the horizon | 3.5 to 5 dBi | Hard |
| Coaxial collinear (CoCo) | The same in all directions, much stronger to the horizon | 4 to 9 dBi | Hard |
| Moxon rectangle | To one side, very weak to the back | 6 dBi | Medium |
| Yagi, 2 elements | To one side | 6.3 dBi | Medium |
| Yagi, 3 elements | To one side, strong | 7.4 dBi | Medium |
| Yagi, 4 elements | To one side, the strongest | 8.5 dBi | Medium |

- **Bands:** amateur bands from 80 m to 70 cm, CB, airband, marine VHF, PMR446, LoRa 868 MHz, ADS-B and more. You can also type your own frequency.
- **Conductors:** wire, rod, aluminium tube, copper pipe, copper tape, metal strip and steel measuring tape.
- **Mounting:** in free air, on a sheet, in a U channel, in a pipe, between two sheets, or in a closed box.

<div align="center">

<img src="docs/images/drawing-moxon.png" width="600" alt="Drawing of a Moxon rectangle for 145 MHz, with the driver, the reflector, the feed point and the sizes A to E in millimetres">

*The drawing for a Moxon rectangle at 145 MHz. All sizes are in millimetres.*

</div>

## How accurate is it?

The sizes come from published formulas and from antenna models (method of moments). They were compared with published designs and models.

They are still calculated values. Objects near the antenna and small build errors move the frequency, so measure and tune every antenna.

> **⚠️ Before you transmit:** make sure that your licence and your local rules allow the frequency, the power and the antenna. Keep the antenna away from power lines.

## For developers

All code is in [`index.html`](index.html), with no libraries and no build step. [`CLAUDE.md`](CLAUDE.md) describes the architecture, the formula sources, the design rules, and how to add an antenna type or a material.

## Licence

[MIT](LICENSE)
