# Configuratie

**Nederlands** · [English](Configuration) · [← Home](Home)

Adressen beheer je in de **integratie-opties** (UI) of via [YAML](YAML)-import/export. Het hoofdmenu toont alleen een **aantal** entries — geen volledige dump van alle leden.

## Adrestypes

| Type | HA-entity | Opmerking |
|------|-----------|-----------|
| Normaal (RLM / SoftM) | `switch` | `on_command` / `off_command` (Set, Reset, Toggle, …) |
| Alleen-lezen | `binary_sensor` | Alleen Set/Reset observeren; geen sturing |
| Rolluik | `cover` | Open- en sluitpaar (dubbele RLM) |
| Sfeer | `select` | Kamer + moods (groep/adres per sfeer) |
| LDM | `sensor` (+ optionele refresh-knop) | Lichtsensor |
| TSM | `sensor`s (+ optionele refresh) | Thermostaattelemetrie |
| RTC | (geen stuur-entity) | Periodieke + DST-kloksync |

## Status opvragen (`check_status`)

Voor schakelaars, alleen-lezen, rolluiken, Sfeer, … kun je bij opstarten een bus-**Status** laten sturen om de toestand te peilen. Combineer dit **niet** met SoftM-tracking op hetzelfde adres — zie [SoftM](SoftM).

## SoftM en bus repeater

Globale schakelaars staan in de **integratie-instellingen**:

- SoftM status-tracking → [SoftM](SoftM)  
- TCP bus repeater → [Bus-repeater](Bus-repeater)  
