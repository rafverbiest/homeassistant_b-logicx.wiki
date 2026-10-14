# Configuration

[Nederlands](Configuratie) · **English** · [← Home](Home-en)

Manage addresses in the **integration options** (UI) or via [YAML](YAML-en) import/export. The main options menu shows an **entry count** only — not a full dump of every member.

## Address types

| YAML | HA entity | Notes |
|------|-----------|-------|
| `rlm` | `switch` | `on_command` / `off_command` (Set, Reset, Toggle, …) |
| `dimmer` | `light` | Physical address. Slider 0–100. On/off is a short Dimmer tap; Set/Reset is the answer. See [Dimmer](Dimmer-en) |
| `softm` | `switch` | Same commands. Tracking and timer: [SoftM](SoftM-en) |
| `readonly` | `binary_sensor` | Observe Set/Reset only; no control |
| `shutter` | `cover` | Open and close pair (dual RLM) |
| `sfeer` | `select` | Room + moods (group/address per scene) |
| `ldm` | `sensor` (+ optional refresh button) | Light sensor |
| `tsm` | `sensor`s (+ optional refresh) | Thermostat telemetry |
| `wsm` | `sensor` (+ optional refresh button) | Wind speed, km/h. See below |
| `bm8` | `button`s | Doorbell, 8 chimes and stop. See below |
| `rtc` | (no control entity) | Interval + DST clock sync |
| `aud` | `media_player` | Virtual audio module, usually group 4. `controller: bhs` or `ha`. See below |

An address you remove also disappears from the device list under the gateway when the integration reloads.

## AUD

`controller` is required: `bhs` or `ha`. `bhs` leaves control of the physical player to BHS. The eight `source_*` names are labels on the widget in Home Assistant. An address without this field does not load; delete it and add it again.

BHS control was tested with a [NuVoP](https://b-logicx.be/Manual/BLConfig/HTML/NuVoP.html). NUV, AUD, ASD, and ART24 use the same bus shape. Home Assistant control was tested with Spotify and should work with any media player Home Assistant can link.

`controller: ha` links the address to another media player (`media_player:`) that is already connected to Home Assistant. Turn it on before you start the configuration. Each `source_*` is a source that player reports to HA. A DSM display module, or this widget, still sends `Misc` and `Select`. Home Assistant then controls play, the stored stop command, the volume, the stored mute command, or `select_source` on the linked player.

When that linked player picks a source that is one of the eight names, or changes play, stop, or mute, this widget updates and sends `Misc` and `Select`, so the displays follow. The echo of that pair is not passed on to the player again. Volume stays on the linked player, and so does a source outside those eight names.

The options screen asks for BHS or Home Assistant before the source names. With Home Assistant you pick the media player while it is on, so its features can be read. The next screen offers only the stop and mute commands that player supports: stop, or pause when it has no stop, or turn off when it has neither; mute, or volume to 0 when it has no mute. `volume_step` is how many percentage points one press moves, from 1 to 20, starting at 5. It is stored when the player can set a volume. When the player can be turned on, play sends `turn_on` first while that player is off or in standby, then `media_play`. A source button stays `select_source` on its own. A player with no mute and no volume set can still be linked, and mute presses do nothing to it. When the source list is empty, turn the player on and open the screen again. Editing the same player while it reports nothing keeps the names and commands already chosen.

## WSM

`type: wsm`. The sensor shows the wind speed in km/h, from 0 to 50.

## BM8

`type: bm8`. Eight buttons each sound a built-in chime. The ninth button stops the sound. The group is usually 1. An automation sounds a chime with `button.press`.

## Status probe (`check_status`)

For switches, read-only, covers, Sfeer, … you can send a bus **Status** at startup to ask for the state. With `check_status` off, switches and read-only sensors restore the last on/off and do not query the bus. Covers and Sfeer do not.

## SoftM and bus repeater

Global toggles live under **integration settings**:

- SoftM status tracking → [SoftM](SoftM-en)  
- TCP bus repeater → [Bus repeater](Bus-repeater-en)  
