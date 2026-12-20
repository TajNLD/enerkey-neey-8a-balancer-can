# Enerkey / NEEY 8 A active balancer (EK-24S8EB): CAN protocol

Measured notes on the **CAN port** of the Enerkey EK-24S8EB 8 A smart active balancer, also sold as
**NEEY 8A** (and in the same family as the Heltec / NEEY 4 A GW-24S4EB). The maker publishes no CAN format for
this unit. Everything here was found by testing one unit with an ESP32 and comparing with the Enerkey app.

Contributions are welcome: other units, other firmware, the frames that are still unknown. See
[CONTRIBUTING.md](CONTRIBUTING.md).

> **Status:** reading and writing 9 settings works and was checked against the Enerkey app on one unit.
> The live values (cell voltages etc.) were seen only **without cells connected**, so their layout is not
> confirmed yet. Capacity (Soc) and buzzer are **not** on CAN; they are on Bluetooth only (see below).

## Quick facts

| | |
|---|---|
| Bus | CAN 2.0B, **250 kbit/s** |
| Requests | **29-bit (extended)** identifier = device address |
| Answers | **11-bit (standard)** identifier = device address |
| Default address | 1 (the app setting "DeviceAddress") |
| Byte order | 16-bit values **low byte first** |
| Behaviour | The balancer never talks on its own: it only answers requests. Listening alone shows nothing. |

The Enerkey **BMS** CAN document (for the EK-B24S8E300A BMS, shared on diysolarforum) does **not** describe
this balancer: its read codes (0x0F, 0x10, 0x20, 0x30) and write codes (0x50-0x7C) get no answer here. The
balancer acknowledges those frames on the bus but ignores them.

## Hardware

- The 4-pin port on the balancer is CAN (maker's sheet: "External communication interface: CAN"). It is
  **not** TTL serial and not RS485. Two of the pins idle at about 2.4-2.5 V against battery minus: that is the
  CAN pair. The other two pins were not identified.
- Any CAN transceiver works. Tested with a **Waveshare ESP32-S3-RS485-CAN** board (CAN on GPIO15 TX / GPIO16 RX).
- If you swap CAN-H and CAN-L you get no acknowledge (the ESP32's TX error counter climbs to 128). With the
  right wiring every frame you send is acknowledged even when no answer follows.
- Mind the 120 ohm termination at both ends of the bus.

## Getting started

1. Wire the CAN pair to your transceiver, set 250 kbit/s.
2. Flash [`esphome/enerkey-can-bench.yaml`](esphome/enerkey-can-bench.yaml) (ESPHome, ESP-IDF). It sends
   nothing by itself. It logs every received frame.
3. In the device's web page, set the text "Frame" to `E 1 0122000000000000` and press "Send frame".
   That is a read request (code 0x22) to address 1.
4. The log shows 13 answer frames: `RX STD id=0x001 data=01.00....` up to `01.0C....`.

Send a write the same way, for example `E 1 0123010000000000` (Equalizing on), then read 0x22 again to check.

## Frame format

**Request** (29-bit id = address):

```
data = [address, code, value low, value high, 0, 0, 0, 0]
```

For a read the value bytes are 0 (any value gives the same answer).

**Answer** (11-bit id = address), one frame per block:

```
data = [address, frame number, p0, p1, p2, p3, p4, p5]
```

Below, "p0-p5" are the six payload bytes after the frame number.

## Read codes

| Code | Answer frames | Content |
|---|---|---|
| 0x21 | 0x00 - 0x0A | live values |
| 0x22 | 0x00 - 0x0C | live values plus settings |

No other code from 0x00 to 0xFF answers (each tried with values 0 and 1), and extra value bytes in a 0x21 or
0x22 request select nothing else.

### Answer frames

| Frame | Payload | Meaning | Confidence |
|---|---|---|---|
| 0x00 - 0x07 | 3 x uint16 each | very likely cell voltages in mV (8 x 3 = 24 cells) | **guess**: all zero without cells |
| 0x08 | p4-p5 uint16 | **Stop DifVol**, mV | checked against the app |
| 0x08 | p0-p3 | unknown | |
| 0x09 | p5 | **temperature**, whole degrees C | checked against the app (app 20.8, CAN 20) |
| 0x09 | p0-p4 | unknown | |
| 0x0A | p0-p5 | unknown; `FF FF FF 00 00 00` without cells, went to all zero with some settings | |
| 0x0B | p0-p1 uint16 | **Startup DifVol**, mV | checked |
| 0x0B | p2-p3 uint16 | **StopVol** (balance stop voltage), mV | checked |
| 0x0B | p4-p5 uint16 | **RunVol** (balance start voltage), mV | checked |
| 0x0C | p0-p1 uint16 | **Max EquCur**, mA | checked (app 5.000 A = 5000) |
| 0x0C | p2 | **Equalizing** switch, 0 / 1 | checked |
| 0x0C | p3 | **Qty**, cell count | checked |
| 0x0C | p4 | **BatType** | checked |
| 0x0C | p5 | unknown (0) | |

Example settings answer, factory-like state (LFP, 24 cells):

```
frame 0B: 05 00 C4 09 28 0A   -> Startup DifVol 5 mV, StopVol 2500 mV, RunVol 2600 mV
frame 0C: 40 1F 00 18 02 00   -> Max EquCur 8000 mA, Equalizing off, Qty 24, BatType 2 (LFP)
```

## Write codes

Writes give **no answer frame**. Always read 0x22 afterwards: in our tests a write was occasionally not
taken and had to be sent again. The balancer **clamps** out-of-range values; it does not refuse them.

| Code | Setting (app name) | Unit | Lowest | Highest | Notes |
|---|---|---|---|---|---|
| 0x23 | Equalizing switch | 0 / 1 | 0 | 1 | frame 0C p2 |
| 0x24 | Max EquCur | mA | 500 | 8000 | frame 0C p0-p1 |
| 0x25 | Qty (cell count) | cells | 2 | 24 | frame 0C p3 |
| 0x26 | BatType | 1-4 | 1 | 4 | 1 NCM, 2 LFP, 3 LTO, 4 SIB. **Changing the type also loads that type's StopVol / RunVol**: 3000/3100, 2500/2600, 1800/1900, 1800/1900 mV |
| 0x27 | StopVol | mV | 500 | RunVol - 10 | frame 0B p2-p3 |
| 0x28 | RunVol | mV | StopVol + 10 | 4500 | frame 0B p4-p5; a value under StopVol is ignored |
| 0x29 | Startup DifVol | mV | 3 | 2000 | frame 0B p0-p1 |
| 0x2A | DeviceAddress | 1-255 | 1 | 255 | 0 is not taken. The balancer answers **only on the new address** right away |
| 0x2B | Stop DifVol | mV | 1 | Startup DifVol - 2 | frame 08 p4-p5 (seen 98 at Startup 100, 1998 at 2000) |

Example: set Max EquCur to 3000 mA on address 1 -> 29-bit id `0x1`, data `01 24 B8 0B 00 00 00 00`.

Several balancers on one bus: give each its own address with 0x2A, **one at a time** with only that unit
connected (they all start at 1).

## Not on CAN: capacity (Soc) and buzzer

The app also has **Soc** (capacity in Ah) and **Buzzer** (OFF / Once / Repeat). Neither appears in any CAN
answer, and writing values 0, 1, 3, 200, 1010 to every code 0x00-0xFF (except the known ones) changed neither.

They are reachable over **Bluetooth**. The ESPHome component `heltec_balancer_ble` from
[syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms) connects to the EK-24S8EB and reads its
settings frame (buzzer mode, battery type) and the 300-byte cell info frame. Its Bluetooth codes are 0x14
(buzzer: 1 off, 2 once, 3 repeat) and 0x16 (capacity in Ah). Only one Bluetooth client at a time: close the
phone app while an ESP32 holds the link.

Tip: Android's Bluetooth logs show addresses masked like `XX:XX:XX:XX:EE:FF`; check that the address you give
ESPHome is not byte-reversed.

## Warning: do not sweep codes on a balancer with cells

Codes below 0x50 are **not** read-only on this unit. A blind sweep over codes with small values wrote six
settings to their minimum (cell count 2, max current 500 mA, stop voltage 500 mV, ...). Do any exploring with
the balancer **not connected to a battery**, and write down all settings in the app first.

## Still unknown (help wanted)

- Frames 0x00-0x07 with real cells: confirm cell voltages and order.
- Frame 0x08 p0-p3, 0x09 p0-p4, 0x0A: total voltage, balance current, status and alarm bits are expected here.
- Where the status text ("Quantity different setting" etc.) sits.
- The two other pins of the 4-pin port.
- Whether other firmware versions or the 4 A / 10 A units speak the same protocol on CAN.

## Tested with

- Enerkey EK-24S8EB, Enerkey Android app 1.3.42, December 2026.
- ESPHome 2026.11 on an ESP32-S3 (`esp32_can`, ESP-IDF).

## Licence

MIT, see [LICENSE](LICENSE). Not affiliated with Enerkey, NEEY or Heltec. Use at your own risk: wrong
settings can stop balancing or harm a battery.
