# YAML import / export

[Nederlands](YAML) · **English** · [← Home](Home-en)

Addresses can be managed in the UI or as YAML.

## Template

The integration ships with a sample:

`custom_components/b_logicx/template.yaml`

The repository also has `examples/demo_site.yaml`.

## Import

In the integration options: import YAML (upload a file). Invalid combinations (e.g. SoftM + `check_status`, SoftM without Set/Reset) are rejected with a clear error.

## Export

From options you can export the current configuration and download it (signed download URL in HA). Exported types use e.g. `readonly` (not legacy `exu`).

## Tips

- UI sort order: group → address (covers by open pair; Sfeer by room group).  
- SoftM fields: see [SoftM](SoftM-en).  
- After an export/import round-trip, use `blxmonitor` to confirm bus behaviour — [Diagnostics](Diagnostics).
