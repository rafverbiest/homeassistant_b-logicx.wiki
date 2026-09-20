# YAML import / export

**Nederlands** · [English](YAML-en) · [← Home](Home)

Adressen kun je beheren in de UI of als YAML.

## Sjabloon

In de integratie zit een voorbeeld:

`custom_components/b_logicx/template.yaml`

Er is ook `examples/demo_site.yaml` in de repository.

## Import

In de integratie-opties: YAML importeren (bestand uploaden). Ongeldige combinaties (bijv. SoftM + `check_status`, SoftM zonder Set/Reset) worden geweigerd met een duidelijke fout.

## Export

Via de opties kun je de huidige configuratie exporteren en downloaden (ondertekende download-URL in HA). Geëxporteerde types gebruiken o.a. `readonly` (niet meer `exu`).

## Tips

- Sorteervolgorde in de UI: groep → adres (rolluik op open-paar; Sfeer op kamergroep).  
- SoftM-velden: zie [SoftM](SoftM).  
- Na een export/import-rondje kun je met `blxmonitor` controleren of de bus zich gedraagt zoals verwacht — [Diagnostiek](Diagnostiek).
