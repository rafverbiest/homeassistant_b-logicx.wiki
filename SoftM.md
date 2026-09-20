# SoftM (virtuele statusmodule)

**Nederlands** · [English](SoftM-en) · [← Home](Home)

Home Assistant kan als **virtuele statusmodule (VSM)** optreden voor Software Members (SoftM) — vergelijkbaar met een hardware BL-STA.

## Busgedrag

| Buscommando | Actie |
|-------------|--------|
| **Toggle** | Geheugen omklappen, **Set** of **Reset** uitzenden (annuleert SoftM-timer) |
| **Status** | Antwoorden met **Set** / **Reset** uit geheugen (**annuleert de SoftM-timer niet**) |
| **Timer** (optioneel) | **Set**, wacht `softm_timer` seconden, daarna **Reset** (`softm_timer` is géén HA auto-off) |
| Externe / HA **Set** / **Reset** | Geheugen bijwerken en SoftM-timer annuleren (eigen antwoord-echo’s van SoftM doen dat niet) |

## Inschakelen

Beide nodig:

1. **Integratie-instellingen** → *SoftM status-tracking inschakelen*
2. Per adres: `enable_softm_status_tracking: true` (optioneel `softm_timer`, `persist_state`, `default_state`)

## Belangrijke regels

- SoftM-tracking **niet** combineren met `check_status` op hetzelfde adres (YAML/UI weigeren dat).
- SoftM-tracking **niet** inschakelen als een hardware **BL-STA** dat SoftM-adres al volgt.
- SoftM-adressen **moeten** `on_command: Set` en `off_command: Reset` gebruiken. Toggle (of een ander commando) wordt geweigerd: de VSM beantwoordt bus-Toggle al; een HA-Toggle zou dubbel omschakelen.
