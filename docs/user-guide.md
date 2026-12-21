# User guide

## In the box

- **20 m kit:** radar board with lens radome, USB-to-TTL serial adapter (CH340) with Dupont jumper wires.
- **60 m complete unit:** radar board behind a large lens in an aluminium-alloy housing with display, RS-485 and
  4–20 mA outputs, G1½ process thread. A USB-to-RS-485 adapter is not included.
- Both: the Windows app and browser tool, protocol notes, this guide and the datasheet
  ([repository home](../README.md)).

## Choose a tool

| | Windows app | Browser tool |
|---|---|---|
| Start | Download the zip from [Releases](https://github.com/Kymopsis/radar-level-sensor-gui/releases/latest), unzip, run `RadarLevelTool.exe` | Open [radar.kymopsis.com/level](https://radar.kymopsis.com/level/) in desktop Chrome or Edge |
| Port | Pick the COM port from the list | Click *Connect…* and pick the port in the browser's dialog |

Both have the same functions and a demo mode for a first look without hardware.

## Wiring: 20 m kit (UART)

Set the adapter's voltage jumper to **3.3 V** and cross the data lines:

| Adapter | Radar board |
|---|---|
| TXD | RX0 |
| RXD | TX0 |
| GND | GND |

Power the board from 3.3 V on 3V3 (3.1–3.5 V), 135 mA typical, 600 mA max. Use a supply rated 1 A or more with
ripple below 50 mV. Then choose *UART*, 115200 baud, and connect. The status turns green when the board answers.

## Wiring: 60 m complete unit (RS-485)

![60 m complete unit wiring](images/wiring-60m-complete-unit.png)

- Supply: 24 VDC nominal (22–24 VDC) on the two-terminal power block.
- Signal block, left pair: RS-485, 485+ then 485− from left to right (485+ = A, 485− = B on most adapters).
  Right pair: 4–20 mA output.
- Cable entry M20 × 1.5; 0.75 mm² (AWG 18) wire recommended.

The firmware is pre-flashed: for a first test, power the unit and set it up from the built-in display and keys,
no PC needed. Every screen and key is shown in [Display and keys](display-menu.md). To read it from a PC, choose *RS-485*, 9600 baud, 8N1, address 1, profile *Kymopsis 60 m complete unit*, and connect. If the log shows
"No or short reply", swap A and B, then check the baud rate and address set on the unit's display.

Units supplied unpotted (the default) also give access to the radar module's own UART for the full settings and
echo curve: take the module out of the housing, power it from 5 V with BOOT1 grounded, and wire a USB-TTL adapter
(TXD, RXD and GND only) to TX0/RX0/GND at 115200 baud. Step by step with photos:
[Radar module UART on the bench](display-menu.md#radar-module-uart-on-the-bench).

![Windows app, RS-485 mode with demo data](images/tool-windows-rs485.jpg)

## First measurement (UART)

1. Mount the antenna facing the surface to be measured, as close to the vessel centre as possible.
2. Connect, then press *Read all settings from device*.
3. Set the blind zone, the max range (a little more than the vessel height) and the sensor offset, then
   *Apply*. A shorter max range gives a finer echo curve.
4. With the vessel empty or at a known level, open *Learning* and run *Learn false echoes* so fixed
   reflections (ladders, welds, inlets) are ignored.
5. Watch the distance, the statistics and the trend; use *Export CSV* to keep a record.

![Browser tool with demo data](images/tool-browser-uart.jpg)

## Troubleshooting

| Symptom | Check |
|---|---|
| No COM port (Windows) | Install the CH340 driver (wch-ic.com) or the RS-485 adapter's driver, then refresh |
| Browser shows no *Connect* dialog | Use desktop Chrome or Edge; Firefox and Safari do not support Web Serial |
| UART: "No reply" | TX/RX crossed, adapter at 3.3 V, 115200 baud, board powered |
| RS-485: "No or short reply" | Swap A/B, baud rate, address, 8N1 |
| Distance jumps to a fixed point | Run false-echo learning; aim away from ladders and inlets |
