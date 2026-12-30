---
#draft: true
title: Europe Magic Wand
brand: emw
transport: btle
#config_ref: emw.yml
#config_identifier: null  # set to specific identifier string, or null for all
---

# Europe Magic Wand

## Introduction

The Europe Magic Wand is the european alterantive to the legendary Hitachi Magic Wand.
It's a BLE device based on the Strong Vibes protocol. 
Write speed, patterns, etc. to 1225 characteristic;  Read motor state, errors, etc. from 1227 characteristic.


## BLE Profile

```yaml
ble_names: ["EMW_XXXXXXXXX"] # the XXXXXXXXX is the serial no. of the specific device
services:
  - uuid: "00001221-1313-71be-1221-785dfeabc321"
    characteristics:
      - uuid: "00001225-1313-71be-1221-785dfeabc321"
        properties: [write, write-no-response]
        role: tx
        description: "Motor control"
      - uuid: "00001227-1313-71be-1221-785dfeabc321"
        properties: [read, notify]
        role: rx
        description: "notifs, errors, motor status and device infos"
```

## Device Configuration

<!-- Auto-populated from device-config-v4 at build time -->

## Pairing

(If applicable) Description of any special pairing or initialization procedure.

## Commands

### Control.Reset

Stops the motor and clears loaded pattern.

```
0x10 0x02 0x00 0x00
```

| Byte | Description | Range |
|------|-------------|-------|
| 0x10 | Protocol v1.0 | Fixed |
| 0x02 | Size | sum of payload bytes that follow (without protocol and size) |
| 0x00 | Module 0 Reset | Fixed |
| 0x00 | Message 0 | Fixed |

Note: The Protocol byte is always the same for every command.
      The Size byte works always the same for every command. In this case it's 0x02.

Response: Motor.Sate echo on rx

### Motor.RunPattern

Loads and starts vibration pattern. Buckle in, this one's complicated.
Repeating patterns loop, non-repeating patterns stop after one iteration.
(In the original documentation these are split into Motor.RepeatingPattern and Motor.NonRepeatingPattern, 
but they only differ in that one byte.)

#### Main Header:

```
0x10 0xSZ 0x01 0x0R 0x0T 0xPI 0xMC [Waveform data] [...]
```

| Byte | Description | Range |
|------|-------------|-------|
| 0x10 | Protocol v1.0 | Fixed |
| 0xSZ | Size | sum of payload bytes that follow (without protocol and size) |
| 0x01 | Module 1 motor | Fixed |
| 0x0R | Message repeating pattern | 0x00 repeating, 0x01 non-repeating |
| 0x0T | Timbre | 0x00 linear, 0x01 sine wave, 0x02 gaussian bell curve |
| 0xPI | Pattern ID | 0x01..0xfe (client-assigned) |
| 0xMC | Main Intensity Control (global gain) | 0x00..0x64 for percent, 0xee lock at 100%, 0xff leave unchanged (see Motor.MainIntensityControl) |
| Wf D | Waveform Data Block(s) | See below |

Response: Motor.State echo on rx

#### Waveforms: 

##### Linear: 
Timbre = 0x00 (4 Bytes)
Multiple segments possible (simply chain multiple blocks after the first), loop after the last. (max 28)

```
0xIB 0xIE 0xPH 0xPL
```

| Byte | Description | Range |
|------|-------------|-------|
| 0xIB | IntensityBegin | 0x00..0x64 % |
| 0xIE | IntensityEnd | 0x00..0x64 % |
| 0xPH | Period (High) | 0x00..0xff |
| 0xPL | Period (Low) | 0x00..0xff |

Note: Period/Duration is in **big-endian uint16** milliseconds. So e.g. 1s (=1000ms) would be "0x03 0xe8"


##### Sine: 
Timbre = 0x01 (4 Bytes)
Only one looping set.

```
0xAM 0xCT 0xPH 0xPL
```

| Byte | Description | Range |
|------|-------------|-------|
| 0xAM | Amplitude | 0x00..0x64 % |
| 0xCT | Center | 0x00..0x64 % |
| 0xPH | Period (High) | 0x00..0xff |
| 0xPL | Period (Low) | 0x00..0xff |

Out: Amplitude \* sin(2\*pi\*t/Period) + Center (Capped at 0% and 100%)
(For standard sine wave (0% to 100%) center and amplitude both are 50%)


##### Gauss:
Timbre = 0x02 (5 Bytes)
Multiple segments possible (simply chain multiple blocks after the first), loop after the last. (max 22)

```
0xSP 0xEP 0xDH 0xDL 0xST
```

| Byte | Description | Range |
|------|-------------|-------|
| 0xSP | Starting point | 0x00..0x64 % |
| 0xEP | End point | 0x00..0x64 % |
| 0xDH | Duration (High) | 0x00..0xff |
| 0xDL | Duration (Low) | 0x00..0xff |
| 0xST | Steep Units | 0x00..0xff |

Out: (StartPoint - EndPoint) \* exp(-(t^2) / (2\* Steep^2)) + EndPoint
(1 Steep Unit is roughly 20ms)

### Motor.RunConstant

Loads and runs a repeating constant vibration.
(This is just an application of the above command, but useful enough. 
So you don't have to read through the whole pattern stuff if you just want a constant vibration. Change the MIC with the below Motor.MIC command rather than posting all of this again.)

```
0x10 0x09 0x01 0x00 0x00 0x01 0xMC 0x64 0x64 0xff 0xff
```

| Byte | Description | Range |
|------|-------------|-------|
| 0x10 | Protocol v1.0 | Fixed |
| 0x09 | Size | Fixed |
| 0x01 | Module 1 motor | Fixed |
| 0x00 | Message repeating pattern | Fixed |
| 0x0T | Timbre: linear | Fixed |
| 0x01 | Pattern ID | Fixed (0x01..0xfe (client-assigned)) |
| **0xMC** | Main Intensity Control (global gain) | 0x00..0x64 %, 0xee lock at 100%, 0xff leave unchanged (see Motor.MainIntensityControl) |
| 0x64 | IntensityBegin | Fixed |
| 0x64 | IntensityEnd | Fixed |
| 0xff | Period (High) | Fixed |
| 0xff | Period (Low) | Fixed |

Response: Motor.State echo on rx


### Motor.MainIntensityControl

Adjusts the global intensity (gain) of the **currently loaded** pattern in real time.

```
0x10 0x03 0x01 0x04 0xMC
```

| Byte | Description | Range |
|------|-------------|-------|
| 0x10 | Protocol v1.0 | Fixed |
| 0x03 | Size | sum of payload bytes that follow (without protocol and size) |
| 0x01 | Module 1 Motor | Fixed |
| 0x04 | Message 4 MIC | Fixed | 
| 0xMC | Main Intensity Control | 0x00..0x64 %, 0xee lock at 100%, 0xff leave unchanged |

Note: Effective Output = MIC \* segment_intensity(t)

Response: Motor.State echo on rx

## Notes

-Keep at least 100ms between writing. If the device is still sending the echo, the write will be dropped silently.
-When a repeating pattern plays: new repeating replaces the current pattern immediately; non-repeating interrupts, plays once, then resumes the repeating pattern
-When a non-rep pattern plays: repeating runs after current finishes; new non-rep is rejected,
-more than 28 linear or 22 gauss segments are possible with client-side multi-datagram chunking, but the above is already complicated enough.

## Sources

- https://github.com/amok-products/strong-vibes

- [GitHub Issue](link to the issue this was imported from)
- [Buttplug implementation](link to protocol implementation in buttplug-rs)
- Any other reverse-engineering sources
