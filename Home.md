# B-Logicx voor Home Assistant

**Nederlands** · [English](Home-en)

Site: [b-logicx.rafverbiest.be](https://b-logicx.rafverbiest.be) ·
Repo: [homeassistant_b-logicx](https://github.com/rafverbiest/homeassistant_b-logicx) ·
[Releases](https://github.com/rafverbiest/homeassistant_b-logicx/releases)

## Over dit project

[B-Logicx](https://b-logicx.be/) is een Belgische producent van domotica (Heist-op-den-Berg). Hun bus gebruikt EIB/KNX-bekabeling en 24 V DC (zwart = 0, rood = +24 V, geel = bussignaal). Het protocol is eenvoudig: elk datagram is **twee bytes** (commando + groep, adres).

Deze auteur is **niet** gelieerd aan B-Logicx. De officiële site vermeldt Home Assistant via hun BHS Home Server; dit project koppelt HA **rechtstreeks** aan een **NWM / NWX** en houdt die TCP-verbinding open.

**BLConfig** blijft nodig om hardware te programmeren. Deze integratie leest/schrijft busleden zodat B-Logicx kan samenwerken met Zigbee, Shelly, Modbus, enz.

## Documentatie

| Onderwerp | Pagina |
|-----------|--------|
| Installeren (HACS / handmatig) | [Installatie](Installatie) |
| Adrestypes, UI, YAML | [Configuratie](Configuratie) |
| Dimmer (percentage, aan/uit) | [Dimmer](Dimmer) |
| Virtuele statusmodule | [SoftM](SoftM) |
| Meerdere TCP-clients | [Bus-repeater](Bus-repeater) |
| blxmonitor, logging | [Diagnostiek](Diagnostiek) |
| Import/export | [YAML](YAML) |
| B-Logicx upgrades (ST2/ST4/WRL, …) | [Alternatieven](Alternatieven) |

## Functies (kort)

- RLM- en SoftM-schakelaars  
- Alleen-lezen adressen als binary sensor  
- Rolluik (dubbele RLM) als cover  
- AUD als mediaspeler (bronnen, volume omhoog/omlaag, dempen)  
- Sferen in drop-down keuzelijst
- Dimmer als lamp (percentage, aan/uit)  
- LDM (licht), TSM (temperatuur), WSM (windsnelheid), BM8 (deurbel), RTC-sync (incl. DST)  
- SoftM Virtuele Status Module (ongelimiteerd)
- TCP bus repeater (BLConfig of anderen verbinden terwijl de integratie blijft lopen)
- YAML import/export
