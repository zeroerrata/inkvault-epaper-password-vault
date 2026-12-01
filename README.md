<p align="center">
  <a href="https://zeroerrata.eu"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/zeroerrata-logo-dark.png">
    <img src="images/zeroerrata-logo.png" alt="ZeroErrata" height="56">
  </picture></a>
</p>

<h1 align="center">InkVault: offline e-paper password vault</h1>

<p align="center"><b>A handheld, offline password vault and TOTP keychain: STM32C5, 2.9-inch three-colour e-paper, four keys, USB-C, LiPo.</b></p>

<p align="center">
  <img alt="rev 2" src="https://img.shields.io/badge/release-rev%202-1f6feb">
  <img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10-314cb6">
  <img alt="CERN-OHL-P-2.0" src="https://img.shields.io/badge/licence-CERN--OHL--P--2.0-2ea44f">
  <img alt="4 layers" src="https://img.shields.io/badge/layers-4-555">
</p>

<p align="center">
  <a href="images/renders/hero_iso.png"><img src="images/renders/hero_iso_1200.webp" alt="InkVault: offline e-paper password vault: 3D render of the board, isometric view of the bottom side" width="820"></a>
</p>

<p align="center">
  <a href="images/renders/bottom.png"><img src="images/renders/bottom_1200.webp" alt="InkVault: offline e-paper password vault: 3D render of the board, bottom side" width="400"></a>
  <a href="images/renders/top.png"><img src="images/renders/top_1200.webp" alt="InkVault: offline e-paper password vault: 3D render of the board, top side" width="400"></a>
</p>

## About

A pocket device that keeps passwords and TOTP secrets offline. It shows codes and entries on a 2.9-inch 296 x 128 black / white / red e-paper screen, is driven with four front keys operated by both thumbs, and talks to a computer over USB-C as a full-speed USB device. The real-time clock runs on a 32.768 kHz crystal for the time-based codes, and the screen keeps its image with no power, so the device sleeps at about 10 uA between uses.

The e-paper panel sits on the front in portrait, glued on; its flat cable wraps round the bottom edge to a connector on the back, where the rest of the electronics and a single-cell LiPo live. The board is 55 x 94 mm, 4 layers.

## Features

- STMicroelectronics STM32C5A3RGT6 (Cortex-M33, 1 MB flash) in LQFP-64, 48 MHz HSE and 32.768 kHz LSE crystals
- 2.9-inch 296 x 128 black / white / red e-paper (SSD1680, 24-pin 0.5 mm FPC) with the panel maker's reference booster, switched off completely between refreshes
- Four front tactile keys (100 000 cycles) placed beside the soft keys of the lower screen area
- USB-C full-speed device with ESD protection; TI BQ24075 power-path charger, a protection IC on the cell and a 25 nA quiescent 3.3 V regulator
- Battery voltage measured through a divider that is switched off when not in use; status LEDs for charging, power, unlocked and typing
- SWD on a Tag-Connect TC2030-NL footprint, tamper pads for an enclosure switch, test pads for the console UART and BOOT0

## Specifications

| | |
|---|---|
| Board | 55.0 x 94.0 mm, 4 copper layers, 1.6 mm |
| Finish | ENIG |
| Parts | 121 |
| Release | rev 2, 2026-11-28 |
| MCU | STM32C5A3RGT6, LQFP-64 |
| Display | 2.9-inch 296 x 128 B / W / R e-paper, SSD1680 |
| USB | USB-C, USB 2.0 full-speed device, power sink |
| Battery | 1S LiPo pouch 300-500 mAh (e.g. 503035), JST SH 2-pin |
| Board | 55 x 94 mm, 4 layers, FR-4 1.6 mm, ENIG |

## Performance (simulated)

Predictions from the design data: a power budget per use case at 25 C, a steady-state thermal model while charging, and an eye-diagram estimate of the USB pair on this stackup. Not measured.

| Use | Average battery current | Runtime on 400 mAh (320 mAh usable) |
|---|---|---|
| Standby (MCU standby with RTC, screen and LEDs off) | 9.4 uA | about 656 days |
| Pocket day (a few look-ups per day) | 311 uA | about 41 days |
| Heavy day | 1.21 mA | about 11 days |

- Standby current at the data-sheet maxima: about 15.6 uA.
- While charging at 189 mA from USB the cell area stays at about 40 C at the worst corner of the input ranges, 5 C below the 45 C charging limit of a LiPo cell.
- USB full-speed eye: 27 % margin to the mask with the routed pair (90 ohm differential on the bottom layer).

## Renders

<p align="center"><img src="images/renders/low_1200.webp" alt="InkVault: offline e-paper password vault: 3D render of the board, low-angle view of the bottom side" width="600"></p>

Full resolution: [isometric view of the bottom side](images/renders/hero_iso.png), [top side](images/renders/top.png), [bottom side](images/renders/bottom.png), [low-angle view of the bottom side](images/renders/low.png).

## Files

| Folder | Contents |
|---|---|
| [`kicad/`](kicad) | KiCad 10 project: schematic, board, design rules, project libraries |
| [`docs/`](docs) | [schematic.pdf](docs/schematic.pdf), [board_layers.pdf](docs/board_layers.pdf) |
| [`fabrication/`](fabrication) | Gerber and drill files (zip), bill of materials, pick-and-place |
| [`images/`](images) | renders and copper layer pictures |
| [`analysis/`](analysis) | simulation and analysis results: bringup, coupled, dfm, dft, emc, esd, eye, hotloop, hotplug, hv, pdn, pdn_step, polarity, power, retpath, seq, spice, thermal |

## Verification

- Circuit simulations: USB hot-plug, the panel supply switch and the battery-voltage divider, each with part tolerances: see analysis/spice
- Power budget per use case and a thermal map while charging: see analysis/
- ESD current paths from USB-C and the keys, return paths of the fast nets, crosstalk, reflow balance: see analysis/
- Every result is a prediction from design data; the board has not been measured unless stated.

## How to order

1. Upload `fabrication/gerbers_drill.zip` to your PCB fab; the stackup and finish are in the specifications above.
2. For assembly, use `fabrication/bom_jlcpcb.csv` and `fabrication/cpl_jlcpcb.csv` (JLCPCB format) or the KiCad-format `bom.csv` / `pos.csv`.
3. Check part stock and the footprints against the current data sheets before you order.

## Changes from rev 1

- C39, 100 nF, added right beside the e-paper booster diode D7: the booster's switching loop now closes at the diode instead of at the panel connector (loop inductance 11.9 nH down to 3.7 nH, from the routed copper).
- C4 on the charger's battery pin goes from 1 uF to 10 uF (same land), inside the 4.7-47 uF the charger's data sheet asks for.
- Assembly data: the JLCPCB placement file turns the yellow and red LEDs D1 and D4 by 0 degrees instead of 180. Their LCSC footprints number the anode as pin 1, so the rev 1 file would have had JLCPCB place them reversed: check the LEDs in the placement preview of any rev 1 order.
- Layout tidied after the design review: eight resistors turned so their pads face their links, small track jogs straightened and vias put on their track's line; every other net keeps its rev 1 routing.

## Known issues

Found by the design review of this release; boards built from these files carry them:

- The STM32C5 family is new: at release (2026-11-26) no distributor stocked the STM32C5A3RGT6; the first boards are built with manufacturer samples. Check the stock before you order.
- Open the MCU configuration once in STM32CubeMX before writing firmware: the USB 48 MHz clock and the alternate-function numbers of this new family were checked against the part's pin table, not against the official configuration database, which did not have the STM32C5 yet.
- The four thermal vias in the charger's exposed pad are specified filled and capped (IPC-4761 type VII), a paid option at most fabs; it applies to every via of the order.
- USB-C and the slide switch sit at the board edge: order assembly with process rails or as a panel.

## Notes

- The renders show the ZeroErrata house look (black solder mask); the released fabrication package specifies the fab's standard mask colour. Choose the mask colour when you order.
- The firmware is not part of this repository.

## Licence

Released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0): use, modify, make and sell it, also commercially. Provided as is, without warranty.

---

<p align="center">
  Designed by <a href="https://zeroerrata.eu"><b>ZeroErrata</b></a>: PCB design, verified before it is ordered.<br>
  <a href="https://zeroerrata.eu">zeroerrata.eu</a> · <a href="mailto:hello@zeroerrata.eu">hello@zeroerrata.eu</a>
</p>
