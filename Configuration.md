# Configuration

[Nederlands](Configuratie) · **English** · [← Home](Home-en)

Manage addresses in the **integration options** (UI) or via [YAML](YAML-en) import/export. The main options menu shows an **entry count** only — not a full dump of every member.

## Address types

| YAML | HA entity | Notes |
|------|-----------|-------|
| `rlm` | `switch` | `on_command` / `off_command` (Set, Reset, Toggle, …) |
| `softm` | `switch` | Same commands. Tracking and timer: [SoftM](SoftM-en) |
| `readonly` | `binary_sensor` | Observe Set/Reset only; no control |
| `shutter` | `cover` | Open and close pair (dual RLM) |
| `sfeer` | `select` | Room + moods (group/address per scene) |
| `ldm` | `sensor` (+ optional refresh button) | Light sensor |
| `tsm` | `sensor`s (+ optional refresh) | Thermostat telemetry |
| `rtc` | (no control entity) | Interval + DST clock sync |
| `aud` | `media_player` | Virtual audio module, usually group 4. Sources `source_1`–`source_8` |

An address you remove also disappears from the device list under the gateway when the integration reloads.

## Status probe (`check_status`)

For switches, read-only, covers, Sfeer, … you can send a bus **Status** at startup to sample state. With `check_status` off, switches and read-only sensors restore the last on/off and do not ask the bus. Covers and Sfeer do not. Do **not** combine this with SoftM tracking on the same address — see [SoftM](SoftM-en).

## SoftM and bus repeater

Global toggles live under **integration settings**:

- SoftM status tracking → [SoftM](SoftM-en)  
- TCP bus repeater → [Bus repeater](Bus-repeater-en)  
