# Welcome to the homeassistant_b-logicx wiki!

B-Logicx is a small Belgian producer of home automation equipment, based in Heist-op-den-berg.

https://b-logicx.be/

This author is not affiliated with the B-Logicx company in any way.

Their products use EIB/KNX cabling and a standard DC 24V power supply. 3 wires are used: black for 0, red for +24V and yellow is the actual bus signal, pulled up to 24V using a resistor. The white wire is not used.

Bus protocol is very easy, each bus datagram consist of two bytes. The first byte contains a command and a group, de second byte is the address. All is easy to reverse engineer by just looking at the bus in operation.

Although the B-Logicx website mentions Home Assistant and provides an example for a limited connection though their own "Home Server" BHS, it is my opinion that their Home Server hardware is not required, as Home Assistant much more suited to be a versatile "server".

It is the aim of this project to lift B-Logicx up and ready it for new possibilities.

This integration connects directly to B-Logicx' NWM/NWM-2/MWX module and keeps the connection open to monitor and control as many bus addresses as needed.

It is *not* the goal of this project to replace the official BLConfig software. That will always remain needed to program and configure the hardware. This integration communicates with the bus once it's configured and read/writes the "members" to enable collaboration between B-Logicx and other integrations like Zigbee/Shelly/Modbus (or anything else HA integrates with!)

## Features currently working:
* Normal bus member (RLM or Software Member).
Displayed as a switch that's either On (Set) or Off (Reset). You can select how to toggle the switch in config flow (i.e. using B-Logicx Toggle or Timer command or Set/Reset)
* Readonly bus member (listen-only).
Displayed as binary sensor. For when you don't need to toggle or don't want to risk toggling a critical address. 
* Roller shutter (double RLM).
Displayed as a cover.
* Sfeer triggering.
Displayed as a dropdown list to select a lighting 'mood' (Dutch: sfeer) from.
* LDM (light sensor)
* TSM (Temperature sensor). Two types exist but I only have the heating type to test at the moment.
* RTC sync (Real-Time-Clock). The BL-RTC module drifts away quite badly and is not DST-aware. By adding the BL-RTC's bus address, the integration will sync the time at a given interval and is capable of doing supplemental syncs twice a year when the clock changes for DST!
* YAML import/export to facilitate keeping a list of bus addresses and quickly importing them into the integration. Perhaps one day the official B-Logicx software can be made to export selected addresses into this format.
* NWM/NWX hardware is limited to a single connection. When the integration is operational, you will not be able to connect using the B-Logicx Windows based configuration software (or with blxmonitor, our own debugging tool).  To remedy this, the integration offers a TCP Bus repeater feature that opens a TCP port on the Home Assistant IP address, mirroring the actual bus connection in a sort of 'tee' mode for an unlimited number of clients! 

## Installation
* Add the custom repo address to HACS (easiest)
* Alternatively, drop the /custom_compontents/b_logicx/ directory in your own custom_components folder and restart HA!
* Then click "add integration" in settings. You should be able to find an integration called B-Logicx now. The config-flow then asks for the NWM/NWX IP address.




