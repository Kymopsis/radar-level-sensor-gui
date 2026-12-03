# Interfaces and protocol

## 1. Radar board UART (20 m kit, and the 60 m board inside an unpotted unit)

- UART0, 3.3 V logic, 115200 baud, 8N1.
- Distance output in metres, 1–5 reports per second; echo curve (512 bins) on request; signal strength in dB.
- Configurable: range, blind zone, sensor offset, measurement interval (≥ 100 ms), device address (1–247),
  false-echo learning (whole range, region, remaining region), factory reset.

The board uses a binary framed protocol. The Windows app and the
[browser tool](https://radar.kymopsis.com/level/) cover every setting; a full frame description for your own host
software is available on request at support@kymopsis.com.

## 2. RS-485 Modbus RTU (60 m complete unit)

| Setting | Value |
|---|---|
| Interface | RS-485, two-wire, half duplex (left pair of the signal terminal block: 485+ = A, 485− = B) |
| Baud rate | 9600 default; 38400 or 115200 selectable on the unit |
| Format | 8 data bits, no parity, 1 stop bit |
| Address | 1 by default, range 1–247; 0 is broadcast |

### Registers (function 0x04, read input registers)

| Registers (decimal) | Hex | Value | Type |
|---|---|---|---|
| 5471–5472 | 0x155F–0x1560 | Level (target height), m | Float32 |
| 5473–5474 | 0x1561–0x1562 | Fill, % | Float32 |
| 5475–5476 | 0x1563–0x1564 | Distance from the sensor to the surface, m | Float32 |

Each Float32 takes two registers (4 bytes) and is sent **low byte first** (word order DCBA).
Example: 19.5 = 0x419C0000 arrives as `00 00 9C 41`.

### Example: read the distance from address 1

```
Request:  01 04 15 63 00 02 85 D9
Reply:    01 04 04 00 00 9C 41 <CRC lo> <CRC hi>   -> 19.5 m
```

CRC is the standard Modbus CRC16 (polynomial 0xA001, initial 0xFFFF), low byte first. All three values can be
read in one request: `01 04 15 5F 00 06 44 16`.

### 4–20 mA

The right pair of the signal terminal block carries a 4–20 mA loop current proportional to the level. The fault
current (3.8, 4, 20 or 21 mA, or hold last value) is chosen in the unit's menu.

![60 m complete unit wiring](images/wiring-60m-complete-unit.png)
