# Configuration

[Nederlands](Configuratie) · **English** · [← Home](Home-en)

Manage addresses in the **integration options** (UI) or via [YAML](YAML-en) import/export. The main options menu shows an **entry count** only — not a full dump of every member.

## Address types

| Type | HA entity | Notes |
|------|-----------|-------|
| Normal (RLM / SoftM) | `switch` | `on_command` / `off_command` (Set, Reset, Toggle, …) |
| Read-only | `binary_sensor` | Observe Set/Reset only; no control |
| Cover / shutter | `cover` | Open and close pair (dual RLM) |
| Sfeer | `select` | Room + moods (group/address per scene) |
| LDM | `sensor` (+ optional refresh button) | Light sensor |
| TSM | `sensor`s (+ optional refresh) | Thermostat telemetry |
| RTC | (no control entity) | Interval + DST clock sync |

## Status probe (`check_status`)

For switches, read-only, covers, Sfeer, … you can send a bus **Status** at startup to sample state. Do **not** combine this with SoftM tracking on the same address — see [SoftM](SoftM-en).

## SoftM and bus repeater

Global toggles live under **integration settings**:

- SoftM status tracking → [SoftM](SoftM-en)  
- TCP bus repeater → [Bus repeater](Bus-repeater-en)  
