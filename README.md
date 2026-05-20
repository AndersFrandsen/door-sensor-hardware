# Hardware

KiCad design for the [Matter Over Thread Door Sensor](https://github.com/ThreadMatterDoorSensor) project.

## Overview

A door sensor PCB that uses the MS88SF2 Radio-module (Nordic nRF52840) to detect door open/close events via a reed switch and send them over a Thread network using the Matter protocol.

## Board

- **Size:** 40 × 30 mm
- **Layers:** 4 (F.Cu signal, In1.Cu GND plane, In2.Cu power plane, B.Cu signal)
- **Thickness:** 1.6 mm
- **Version:** HW v1.0

## Power

The board supports two power sources, OR-ed by a BAT54C Schottky diode (D2):

- **USB-C** (P1 — GCT USB4135-GF-A) — 5V input via USB (power only)
- **Battery** (BT1 — CR2032 coin cell, holder 36-3034-ND)

The AP2112K-3.3 LDO (U2) regulates the USB supply to 3.3 V before it is OR-ed with the battery by the BAT54C. Because the battery runs at ~3 V, the regulated USB rail always wins, ensuring that flashing and debugging draw from USB rather than the battery.

## Bill of Materials

| Ref | Qty | Value / Part | Description |
|-----|-----|--------------|-------------|
| BT1 | 1 | 36-3034-ND | CR2032 coin cell holder |
| C1, C2 | 2 | 1 µF | Decoupling capacitor |
| C3 | 1 | 10 µF | Bulk decoupling capacitor |
| C4, C5 | 2 | 100 nF | Decoupling capacitor |
| D1 | 1 | LED | Status LED |
| D2 | 1 | BAT54C-E3-08CT-ND | Dual Schottky diode |
| J1 | 1 | FTSH-107-01-F-DV-K-P-TR | SWD/JTAG/UART debug header |
| J2 | 1 | JST SH SM02B-SRSS-TB | Reed switch connector |
| P1 | 1 | GCT_USB4135-GF-A | USB-C receptacle |
| R1 | 1 | 1 K | LED current limiting resistor |
| R2, R3 | 2 | 5.1 K | USB-C CC pull-down resistors |
| R4 | 1 | 10 K | Pull resistor |
| R7 | 1 | 1 M | Pull resistor |
| SW1 | 1 | SW_Push | Reset / user button |
| U2 | 1 | AP2112K-3.3TRG1DICT-ND | 600 mA 3.3 V LDO regulator, SOT-23-5 |
| U3 | 1 | MS88SF2 | Radio module (Nordic nRF52840) |

## Schematic

[schematic.pdf](schematic.pdf)

## PCB

| Front | Back |
|-------|------|
| ![PCB front](pcb_front.png) | ![PCB back](pcb_back.png) |

