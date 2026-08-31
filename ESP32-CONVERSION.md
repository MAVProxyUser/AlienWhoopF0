# AlienWhoop ZER0 (F0) → ESP32 conversion

Replaces the STM32F030F4P6 (TSSOP-20, 48 MHz M0, 16 KB flash) with an
**ESP32-WROOM-32E** module. Same GPIO philosophy as the F7 conversion and the
OpenPilotESP32 port it takes its cue from: motors on the verified 25/27/33/32
outputs, console kept off UART0 (GPIO13, the port's own console pin), battery
ADC on ADC1 only.

**Status: paper design.** `AlienWhoopF0-ESP32.sch` is generated,
netlist-verified Eagle 9 XML. No layout, no fab, no flight. The 29 mm round
ZER0 outline cannot hold an 18×25.5 mm module without the antenna overhanging
the edge — that overhang is the plan, not a mistake; ESP32-PICO-D4/V3 (7×7 mm)
is the miniaturization path but its in-package flash steals GPIO16/17, so this
schematic (which uses 16/17 for the RX/TX pads) targets the module only.

## Why this swap is interesting on a ZER0 specifically

The ZER0 flies toy-protocol quads (Bayang etc. via external SPI RX) under
Silverware. An ESP32 does 2.4 GHz **natively**: ESP-NOW RC link, WiFi
telemetry, configuration from a phone browser — the entire external-receiver
story (the SPI_CS pad, the 5 V receiver rail) becomes optional silicon we
already own. That is why the old Bayang SPI_CS pad is now just a spare GPIO
and why the 5 V rail is gone entirely (below).

## Exact wiring: STM32 pin → ESP32 GPIO

| Function | was STM32F030 | now ESP32 GPIO | WROOM pin |
| --- | --- | --- | --- |
| Motor M0 gate (Q0, 10K pulldown R8) | PA7 | IO25 | 10 |
| Motor M1 gate (Q1, R6) | PB1 | IO27 | 12 |
| Motor M2 gate (Q2, R7) | PA4 | IO33 | 9 |
| Motor M3 gate (Q3, R9) | PA6 | IO32 | 8 |
| Gyro I2C SDA (MPU-6881, R3 2K7 pullup kept) | PA10 | IO21 | 33 |
| Gyro I2C SCL (R2 2K7 pullup kept) | PA9 | IO22 | 36 |
| RX pad (serial receiver in) | PA3 | IO16 (UART2 RX) | 27 |
| TX pad | PA2 | IO17 (UART2 TX) | 28 |
| A13 pad (WS2812 strip) | PA13 (SWDIO) | IO4 — RMT drives WS2812 natively | 26 |
| A14 pad (beeper) | PA14 (SWCLK) | IO13 — beeper, or IDF console TX | 16 |
| Battery divider (R10 2K / R5 1K, VBAT/3) | PA5 | IO35 = ADC1_CH7 (input-only) | 7 |
| Blue LED (R4 200R, MCU sources) | PF0/OSC_IN | IO2 — LED-to-GND is strap-safe here | 24 |
| Prog header pin 2 | PA14 SWCLK | TXD0 (GPIO1) | 35 |
| Prog header pin 3 | PA13 SWDIO | RXD0 (GPIO3) | 34 |
| DFU pad | BOOT0 (R1 10K pulldown) | IO0 (R1 is now a **pullup**); hold LOW at reset = download | 25 |
| NRST (C1 0.1 µF) | NRST | EN: C1 becomes 1 µF + new R11 10K pullup | 3 |
| SPI_CS pad (Bayang RX) | PA1 | renamed **IO5** — spare | 29 |

The 3-pin FE03 header stays physically identical but changes meaning:
GND / SWCLK / SWDIO becomes **GND / TXD0 / RXD0** — flashing goes through any
3.3 V USB-serial adapter plus the DFU (IO0) pad, i.e. the same
"jumper a pad, plug in, flash" ritual ZER0 builders already know, just
esptool instead of DFU/ST-Link.

## Power: the one real redesign

The original chain was TPS63061 (buck-boost to **5 V**) → AP2210/LM6206
(300 mA LDO to 3.3 V). Two problems: WiFi TX bursts need ~500 mA at 3.3 V —
over the LDO's rating and ~0.85 W of heat from 5 V even if it survived — and
the 5 V intermediate exists only to feed external receivers this board no
longer needs.

So the F0 adopts the **F7's own proven solution**: one **TPS63001** (fixed
3.3 V, buck-boost, ~1 A from 1S) directly from VCC. Q5 (the LDO) is deleted,
the 5 V rail is deleted, L1 changes 1 µH → 2.2 µH (same DFE201612E footprint
family), and the old 5V pad becomes a second 3V3 pad (`3V3AUX`). The 22 µF ×3
output bank is retained — it now buffers WiFi bursts. New: C28 10 µF + C29
0.1 µF at the module. Buck-boost also means the 3.3 V rail rides through
motor-punch battery sag, which the old boost-then-LDO chain handled with less
margin.

External 5 V-only receivers are unsupported after this change. That is
deliberate: the receiver is now the ESP32.

## Firmware

The cue project ships the exact enabler this board needs and never applied:
`patches/mpu6000-i2c-and-icm20602.patch` in OpenPilotESP32 adds an **I2C
transport to the MPU6000-family driver** — the MPU-6881 sits on I2C here
(CS is tied to 3.3 V = I2C mode, AD0 grounded = address 0x68). Widen the
WHO_AM_I gate to accept the 6881's ID alongside 0x68/0x70/0x12. Motors need
the same brushed-MCPWM mode as the F7 conversion (24 kHz duty, not servo
pulses). Silverware itself does not run on ESP32 — the flight code is the
NinjaPilot port or ESP-Drone.

I2C at 400 kHz costs ~390 µs per sample read (~19 % of a 500 Hz loop) — works,
but if a respin ever happens, moving the gyro to SPI is the first change to
make (the port's own numbers: SPI is 25× faster).

## BOM delta

Removed: STM32F030F4P6TR; AP2210N-3.3/LM6206N3 (Q5); TPS63061DSCR;
DFE201612E-1R0M.

Added: ESP32-WROOM-32E-N4 (U2); TPS63001DRCR (U7 — note: 3×3 VSON-10, a
different footprint than the 2.5×2.5 TPS63061); DFE201612E-2R2M=P2 (L1);
R11 10K 0402 (EN pullup); C28 10 µF 0805; C29 0.1 µF 0402.

Changed: C1 0.1 µF → 1 µF (EN RC). R1 unchanged in value, its net flips from
BOOT0-pulldown to IO0-pullup.

Full list with MPNs: `AlienWhoopF0-ESP32_BOM.csv`.
