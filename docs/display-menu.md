# 60 m complete unit: display and keys

This guide covers the built-in display and the four keys of the 60 m complete unit. Every screen below was
photographed on a production unit. The menu text on screen comes from the maker's firmware and has a few
spelling mistakes, such as "Adjusetment", "Hight" and "Blacklight". This guide shows them as they appear on
screen.

Power: 24 VDC nominal (22–24 VDC) on the two-terminal power block. There is no power switch; the display lights
up as soon as power is applied. See [Wiring: 60 m complete unit](user-guide.md#wiring-60-m-complete-unit-rs-485).

## Keys

There are four keys under the display, from left to right: **ESC**, **UP**, **DN** and **ENT**.

| Where you are | ESC | UP / DN | ENT |
|---|---|---|---|
| Measurement screen | Switch to the echo screen and back | – | Open the menu |
| Menu list | Back one level | Move the selection | Open the selected item |
| Editing a value | Leave without saving | Change the digit or the option | Save. "OK" shows briefly |

## Start-up and measurement screen

At power-up the unit shows *Starting..* with a progress bar for a few seconds, then the measurement screen.

<img src="images/display/01-starting.jpg" width="300" alt="Start-up screen"> <img src="images/display/02-measurement-screen.jpg" width="300" alt="Measurement screen">

The measurement screen shows:

- **Large number:** the reading in the selected unit. In *Distance* mode this is the distance from the sensor to
  the target. See [Display Mode](#display-menu).
- **mA:** the 4–20 mA output value that matches the reading.
- **%:** the reading as a percentage of the span set by Low and High adjustment.
- **Temperature:** the temperature of the electronics.
- **Bar on the right:** the same percentage as a bar.

Press the left key to switch to the **echo screen**: the received echo across the set range (here 0 to 60 m).
The echo strength in dB is shown top left, and the distance of the chosen echo top right. A good flat target
gives a strong, narrow peak. Press the left key again to return.

<img src="images/display/03-echo-screen.jpg" width="300" alt="Echo screen">

**A reading that jumps to a large value when something is very close.** Echoes inside the blind zone (0.8 m by
default) are ignored. With a target that close, the unit can pick a weak far echo instead. Point it at a target
farther away and hold it there. The reading settles on the new distance after the Damping time. That is 2 s by default, and you can change it under **Basic → Damping**.

## Main menu

Press **ENT** on the measurement screen. The menu has five entries:

<img src="images/display/04-main-menu.jpg" width="300" alt="Main menu: Basic, Display, Advanced, Service, Expert">

| Entry | What is in it |
|---|---|
| **Basic** | Range, blind zone, damping, medium, container, Low and High adjustment |
| **Display** | What the main number shows, units, language, contrast, backlight |
| **Advanced** | False-echo learning, RS-485 baud rate, output selection (RS-485 or 4–20 mA) and more |
| **Service** | Diagnostics: history of readings and temperature, echo records |
| **Expert** | Maker settings. Password protected and not needed for normal use |

## Basic menu

Each setting has its own page. Press **ENT** to edit it, **UP/DN** to change it and **ENT** to save.

| Page on screen | Factory value | Meaning |
|---|---|---|
| Range | 60.000 m | The farthest distance the unit searches for an echo. **To measure out to 60 m, set this to 60 m.** A range just longer than your vessel or test distance gives the best accuracy and ignores echoes beyond it |
| Blindezone_Range | 0.800 m | Echoes closer than this are ignored |
| Damping | 2 s | Smooths the reading, so a brief disturbance does not make it jump |
| Media_Type | Liquid | The medium being measured |
| Media_Parameters | 3–10 | The dielectric constant class of the medium |
| Container_Type | Small | The vessel type. It sets suitable default filtering |
| Low_Adjusetment | 60.000 m | The distance from the sensor to the **empty** point (0 %). **Not a measuring distance** |
| Hight_Adjusetment | 0.000 m | The distance from the sensor to the **full** point (100 %). **Not a measuring distance** |

<img src="images/display/basic-range.jpg" width="220" alt="Range"> <img src="images/display/basic-blind-zone.jpg" width="220" alt="Blind zone"> <img src="images/display/basic-damping.jpg" width="220" alt="Damping">

<img src="images/display/basic-media-type.jpg" width="220" alt="Media type"> <img src="images/display/basic-media-parameters.jpg" width="220" alt="Media parameters"> <img src="images/display/basic-container-type.jpg" width="220" alt="Container type">

<img src="images/display/basic-low-adjustment.jpg" width="220" alt="Low adjustment"> <img src="images/display/basic-high-adjustment.jpg" width="220" alt="High adjustment">

**Low and High adjustment** only matter in *Level* and *Percentage* display modes and for the 4–20 mA output. Level is
Low adjustment minus the measured distance, and it stops at 0. If Low adjustment is shorter than the distance to
the surface, the screen shows 0. High adjustment must stay at least 0.1 m below Low adjustment, so the unit
refuses values that break this rule. For a plain distance reading, leave both at their factory values and use
*Distance* mode.

## Display menu

The Display menu has five pages, in this order:

| Page on screen | Options | Factory value |
|---|---|---|
| Display Mode | Level, Distance, Percentage | Distance |
| Sensor Unit | m, cm, mm, ft, in | m |
| Language | English, 中文 (Chinese) | Chinese after a factory reset |
| LCD Contrast | 0–100 | 50 |
| Blacklight Settings (backlight) | On (shown as *Open*) or off | Open (on) |

<img src="images/display/display-mode.jpg" width="220" alt="Display mode"> <img src="images/display/display-mode-options.jpg" width="220" alt="Display mode options: Level, Distance, Percentage"> <img src="images/display/display-sensor-unit-options.jpg" width="220" alt="Sensor unit options">

<img src="images/display/display-language.jpg" width="220" alt="Language"> <img src="images/display/display-lcd-contrast.jpg" width="220" alt="LCD contrast"> <img src="images/display/display-backlight.jpg" width="220" alt="Backlight">

- **Distance:** the distance from the sensor to the target. Use this mode for testing.
- **Level:** the height of the surface above the empty point, worked out from Low adjustment.
- **Percentage:** the level as a percentage between Low adjustment (0 %) and High adjustment (100 %).

### If the screen is in Chinese

A factory reset sets the language back to Chinese. No password is needed to switch it back:

1. On the measurement screen, press **ENT**.
2. Press **DN** once to select the second entry, **显示** (Display), and press **ENT**.
3. Press **DN** until the page title reads **显示语言** (Language), then press **ENT**.
4. Select **英文** (English) and press **ENT**.
5. Press **ESC** to return to the measurement screen.

## Advanced menu

Advanced settings include:

- **False-echo learning:** with the vessel empty or at a known level, the unit records fixed reflections from
  ladders, welds or inlets, so it does not mistake them for the surface.
- **RS-485 baud rate:** 9600 by default, with 8N1 and address 1.
- **Output selection:** RS-485 or 4–20 mA.

Change these only when you need to. A factory reset sets the range, blind zone, bus address and distance offset
back to factory values, and the language back to Chinese.

## Reading the unit from a PC

The RS-485 terminals work with the Windows app and the browser tool in *RS-485* mode. See
[Choose a tool](user-guide.md#choose-a-tool). The radar board's own UART sits on the radar module inside the
housing, not on the display board: see [Radar module UART on the bench](#radar-module-uart-on-the-bench).

## Radar module UART on the bench

The radar module's UART gives the full settings and the echo curve in *UART* mode. It is meant for bench work with
the module out of the housing; in normal use, read the unit over RS-485.

![Radar module out of the housing, powered from a 5 V bench supply, USB-TTL adapter (TX, RX, GND only) on the left](images/uart/bench-setup.jpg)

1. Switch off the 24 V supply, open the housing and unplug the radar module (with the lens) from the base board.
   The base board shares the module's UART, so the module must run on its own.
2. Wire the module's two headers on its back (2.0 mm pitch, use 2.0 mm jumper wires):

   | Header pin | Signal | Connect to |
   |---|---|---|
   | H2 pins 5–8 | 5V_IN | 5 V bench supply + |
   | H2 pin 1, 3 or 4 | GND | 5 V supply − |
   | H1 pin 9 | BOOT1 | GND (required, the module does not start without it) |
   | H1 pin 1 | TX0 | RXD of the USB-TTL adapter |
   | H1 pin 2 | RX0 | TXD of the USB-TTL adapter |
   | H1 pin 15 | GND | GND of the USB-TTL adapter |

   ![Back of the radar module: H1 (UART, BOOT1) and H2 (5 V power)](images/uart/radar-module-headers.jpg)

   Only TXD, RXD and a common GND go to the adapter. Leave the adapter's 3.3 V and 5 V pins unconnected: the
   module runs from the 5 V supply. If the module still does not start, also tie 5V_EN (H2 pin 2) to 5 V.
3. Ground BOOT1 first, then switch the 5 V supply on (power-cycle it if BOOT1 was connected later).
4. Open the Windows app or the [browser tool](https://radar.kymopsis.com/level/), choose *UART*, 115200 baud, the
   adapter's COM port, and connect. Distance and the echo curve update within a second.
   No data at all: swap TXD and RXD, then check that BOOT1 is grounded and the module was power-cycled.

   Windows app (RadarLevelTool.exe), *UART* mode:

   ![Windows app in UART mode: distance, echo curve and settings tabs](images/tool-windows-uart.jpg)

   Browser tool ([radar.kymopsis.com/level](https://radar.kymopsis.com/level/), Chrome or Edge), *UART* mode:

   ![Browser tool in UART mode, live data from a 60 m unit's radar module pointed at a ceiling 3.05 m away](images/uart/browser-uart-live.jpg)

   Both tools show the same reading, echo curve and settings. The Windows screenshot uses demo data; the browser
   screenshot is live data from the module on our bench, pointed at the ceiling.
5. When you are done, remove the jumper wires and plug the module back into the base board before closing the
   housing.

