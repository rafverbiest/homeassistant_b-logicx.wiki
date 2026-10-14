# B-Logicx for Home Assistant

[Nederlands](Home) · **English**

Site: [b-logicx.rafverbiest.be](https://b-logicx.rafverbiest.be/en.html) ·
Repo: [homeassistant_b-logicx](https://github.com/rafverbiest/homeassistant_b-logicx) ·
[Releases](https://github.com/rafverbiest/homeassistant_b-logicx/releases)

## About this project

[B-Logicx](https://b-logicx.be/) is a Belgian home-automation vendor (Heist-op-den-Berg). Their bus uses EIB/KNX cabling and 24 V DC (black = 0, red = +24 V, yellow = bus signal). The protocol is simple: each datagram is **two bytes** (command + group, address).

This author is **not** affiliated with B-Logicx. The official site mentions Home Assistant via their BHS Home Server; this project connects HA **directly** to a **NWM / NWX** and keeps that TCP link open.

**BLConfig** remains required to program hardware. This integration reads/writes bus members so B-Logicx can work with Zigbee, Shelly, Modbus, and anything else HA integrates with.

## Documentation

| Topic | Page |
|-------|------|
| Install (HACS / manual) | [Installation](Installation) |
| Address types, UI, YAML | [Configuration](Configuration) |
| Dimmer (percent, on/off) | [Dimmer](Dimmer-en) |
| Virtual status module | [SoftM](SoftM-en) |
| Multiple TCP clients | [Bus repeater](Bus-repeater-en) |
| blxmonitor, logging | [Diagnostics](Diagnostics) |
| Import/export | [YAML](YAML-en) |
| B-Logicx upgrades (ST2/ST4/WRL, …) | [Alternatives](Alternatives) |

## Features (short)

- RLM and SoftM switches  
- Read-only addresses as binary sensors  
- Roller shutter (dual RLM) as cover  
- AUD as a media player (sources, volume up/down, mute)  
- Sfeer in a drop-down list  
- Dimmer as a light (percent, on/off)  
- LDM (light), TSM (temperature), WSM (wind speed), BM8 (doorbell), RTC sync (incl. DST)  
- SoftM virtual status module (unlimited)  
- TCP bus repeater (connect BLConfig or others while the integration keeps running)  
- YAML import/export  
