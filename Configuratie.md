# Configuratie

**Nederlands** · [English](Configuration) · [← Home](Home)

Adressen beheer je in de **integratie-opties** (UI) of via [YAML](YAML)-import/export. Het hoofdmenu toont alleen een **aantal** entries — geen volledige dump van alle leden.

## Adrestypes

| YAML | HA-entity | Opmerking |
|------|-----------|-----------|
| `rlm` | `switch` | `on_command` / `off_command` (Set, Reset, Toggle, …) |
| `softm` | `switch` | Zelfde commando's. Tracking en timer: [SoftM](SoftM) |
| `readonly` | `binary_sensor` | Alleen Set/Reset observeren; geen sturing |
| `shutter` | `cover` | Open- en sluitpaar (dubbele RLM) |
| `sfeer` | `select` | Kamer + moods (groep/adres per sfeer) |
| `ldm` | `sensor` (+ optionele refresh-knop) | Lichtsensor |
| `tsm` | `sensor`s (+ optionele refresh) | Thermostaattelemetrie |
| `rtc` | (geen stuur-entity) | Periodieke + DST-kloksync |
| `aud` | `media_player` | Virtuele audiomodule, meestal groep 4. Bronnen `source_1`–`source_8` |

Een adres dat je verwijdert, verdwijnt bij het herladen ook uit de apparatenlijst onder de gateway.

## Status opvragen (`check_status`)

Voor schakelaars, alleen-lezen, rolluiken, Sfeer, … kun je bij opstarten een bus-**Status** laten sturen om de toestand te peilen. Staat `check_status` uit, dan herstellen schakelaars en alleen-lezen sensoren de laatste aan/uit-stand en vragen ze de bus niet. Rolluiken en Sfeer doen dat niet. Combineer dit **niet** met SoftM-tracking op hetzelfde adres — zie [SoftM](SoftM).

## SoftM en bus repeater

Globale schakelaars staan in de **integratie-instellingen**:

- SoftM status-tracking → [SoftM](SoftM)  
- TCP bus repeater → [Bus-repeater](Bus-repeater)  
