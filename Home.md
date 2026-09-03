# Welcome to the homeassistant_b-logicx wiki!

B-Logicx is a small Belgian producer of home automation equipment, based in Heist-op-den-berg.

https://b-logicx.be/

This author is not affiliated with the B-Logicx company in any way.

Their products use EIB/KNX cabling and a standard DC 24V power supply. 3 wires are used: black for 0, red for +24V and yellow is the actual bus signal, pulled up to 24V using a resistor. The white wire is not used.

Although the B-Logicx website mentions Home Assistant and provides an example for a limited connection though their own "Home Server" BHS, it is my opinion that their Home Server hardware is not required, as Home Assistant is a much more capable and versatile "server".

It is the aim of this project to lift B-Logicx up and ready it for new possibilities.

This integration connects directly to B-Logicx' NWM/NWM-2/MWX module and keeps the connection open to monitor and control as many bus addresses as needed.

It is *not* the goal of this project to replace the official BLConfig software. That remains needed to program and configure all building blocks. This integration just aims to communicate with the bus and read/write the "members" to enable collaboration between B-Logicx and other integrations like Zigbee/Shelly/Modbus (or anything else HA integrates with!)

## Features currently working:
* Normal bus member (RLM or Software Member).
Displayed as a switch that's either On (Set) or Off (Reset). You can select how to toggle the switch in config flow (i.e. using B-Logicx Toggle or Timer command or Set/Reset)
* Normal switch EXU mode (listen-only).
Displayed as binary sensor.
* Roller shutter (double RLM).
Displayed as a cover.
* Sfeer triggering.
Displayed as a list to select from.
* LDM (light sensor)
* TSM (Temperature sensor).
* RTC sync (Real-Time-Clock). The BL-RTC module drifts away quite badly and is not DST-aware. By adding the RTC's bus address, the integration will sync the time at a given interval is capable of doing supplemental syncs twice a year when the clock changes for DST!
Two types exist but I only have the heating type to test at the moment.
* YAML import to facilitate keeping a list of bus addresses and quickly importing them into the integration. Perhaps one day the official B-Logicx software can be made to export selected addresses into this format.

## Installation
* Just drop the b_logicx folder into /custom_compontents/b_logicx/ and reload HA!
* Then click "add integration" in settings and the config-flow should ask for the NWM/NWX IP address.
* **Note: be aware: NWM/NWX hardware is limited to a single connection. When the integration is operational, you will not be able to connect using the B-Logicx Windows based configuration software!**



