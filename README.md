# Kymopsis 80 GHz Radar Level Sensor: configuration tools, protocol and user guide

Two ways to read and configure the
[Kymopsis 80 GHz Radar Level Sensor Development Kit](https://kymopsis.com/product/80-ghz-radar-level-sensor-development-kit/?utm_source=github&utm_medium=readme&utm_campaign=radar-level-sensor-gui)
(76–81 GHz FMCW, 20 m kit and 60 m complete unit):

| | Windows app | Browser tool |
|---|---|---|
| Get it | [`RadarLevelTool.exe` / zip from Releases](https://github.com/Kymopsis/radar-level-sensor-gui/releases/latest) | [radar.kymopsis.com/level](https://radar.kymopsis.com/level/) |
| Runs on | Windows 10/11, 64-bit, no install | Desktop Chrome or Edge (Web Serial), any OS |
| UART (radar board, 3.3 V TTL) | Yes: distance, echo curve, settings, false-echo learning | Yes, same functions |
| RS-485 Modbus RTU (60 m complete unit) | Yes: distance, level, fill %, register profiles | Yes, same functions |
| Demo data without hardware | `RadarLevelTool.exe --demo` | "Demo data" button |
| CSV export | Yes | Yes |

![Windows app, UART mode with demo data](docs/images/tool-windows-uart.jpg)

| 20 m kit: radar board + lens radome | 60 m complete unit: large lens, aluminium housing, display, RS-485 + 4–20 mA |
|---|---|
| ![20 m kit](docs/images/kit-20m.jpg) | ![60 m complete unit](docs/images/kit-60m.jpg) |

## What is in this repository

| Item | Where |
|---|---|
| Windows app (`RadarLevelTool.exe`, zip with profiles and quick start) | [Releases](https://github.com/Kymopsis/radar-level-sensor-gui/releases/latest) |
| Browser tool | [radar.kymopsis.com/level](https://radar.kymopsis.com/level/) |
| Interfaces and RS-485 Modbus registers | [docs/protocol.md](docs/protocol.md) |
| User guide: wiring, first measurement, settings | [docs/user-guide.md](docs/user-guide.md) |
| 60 m complete unit: display menus and keys, with screen photos | [docs/display-menu.md](docs/display-menu.md) |
| Datasheets (PDF) | [docs/datasheets/](docs/datasheets/) |

## The two versions

| | 20 m kit | 60 m complete unit |
|---|---|---|
| Frequency | 76–81 GHz FMCW | 76–81 GHz FMCW |
| Antenna | PCB patch, 9 dBi, in a lens radome | Large lens in the housing, 8° beam |
| Range | 15 m typical, 20 m standard, up to 30 m with the lens radome | Up to 60 m |
| Accuracy (Kymopsis bench measurement) | ±2 mm | ±4 mm |
| Blind zone | 6 cm | 6 cm |
| Outputs | UART0, 3.3 V, 115200 baud | RS-485 Modbus RTU, 4–20 mA, built-in display; board UART inside when not potted |
| Supply | 3.3 V | 24 VDC (22–24 VDC) |

Accuracy values are Kymopsis bench measurements. The 60 m unit uses a long-range waveform with a narrower sweep
bandwidth; setting a shorter maximum range improves accuracy over that shorter span. Range and accuracy depend on
mounting, target, vessel and scene. Full figures are in the
[datasheet](docs/datasheets/kymopsis-80ghz-radar-level-sensor-kit-datasheet.pdf).

## Quick start

**20 m kit (UART).** Set the included USB-to-TTL adapter to 3.3 V and wire TXD → RX0, RXD → TX0, GND → GND.
Open the Windows app or the browser tool, choose *UART*, 115200 baud, and connect.

**60 m complete unit (RS-485).** Wire a USB-to-RS-485 adapter to the left pair of the signal terminal block
(485+ = A, 485− = B), power the unit from 24 VDC (22–24 VDC), choose *RS-485*, 9600 baud, 8N1, address 1, profile
*Kymopsis 60 m complete unit*, and connect. No reply: swap A and B.

Windows may show "Windows protected your PC" because the app is not code-signed: choose
"More info" → "Run anyway" after checking the SHA-256 in the release notes. If no COM port appears for the
20 m kit adapter, install the CH340 driver from the chip maker (wch-ic.com).

## Other Modbus level transmitters

The RS-485 mode is a plain Modbus RTU master. Pick function 03 or 04, the 32-bit word order (ABCD, CDAB, BADC,
DCBA) and the registers in a profile, and it reads any Modbus level transmitter. In the Windows app, put a JSON
profile in the `profiles` folder next to the exe (see `_example-my-transmitter.json` in the zip); in the browser
tool, paste it under *Custom registers*.

## Use and compliance

- This is a development kit for engineers, **not an FCC-certified end product**. See the
  [Buyer Terms](https://kymopsis.com/devkit-buyer-confirmation/).
- The level-measurement firmware is fixed. The kit is intended for level measurement **inside closed
  tanks and vessels**.
- Firmware and app source code are not published. For custom firmware or modules in volume, use the
  [B2B form](https://kymopsis.com/b2b/?utm_source=github&utm_medium=readme&utm_campaign=radar-level-sensor-gui)
  or email support@kymopsis.com.

## Radar calculators

Free browser calculators with live plots, useful when you plan a level measurement:

- [FMCW radar calculator](https://kymopsis.com/tools/fmcw-radar-calculator/?utm_source=github&utm_medium=readme&utm_campaign=radar-level-sensor-gui): range resolution and maximum range from the sweep bandwidth and sampling.
- [Radar range equation calculator](https://kymopsis.com/tools/radar-range-equation-calculator/?utm_source=github&utm_medium=readme&utm_campaign=radar-level-sensor-gui): echo level and SNR against distance for a given target.

## Support

Open an [issue](https://github.com/Kymopsis/radar-level-sensor-gui/issues) or email support@kymopsis.com.

## License

The tools are provided free of charge for use with Kymopsis radar hardware. Documentation and images
© Kymopsis. All rights reserved unless stated otherwise.
