# TCP bus repeater

**Nederlands** · [English](Bus-repeater-en) · [← Home](Home)

BL-NWM / BL-NWX aanvaarden **één** TCP-client. Met de repeater houdt Home Assistant die ene link open en luistert op HA (standaardpoort `10001`), zodat **BLConfig** / **blxmonitor** op hetzelfde LAN-subnet als de NWM de bus kunnen delen.

## Inschakelen

1. **Integratie-instellingen** → *TCP bus repeater inschakelen* (poort standaard `10001`).
2. Richt BLConfig / blxmonitor op het **Home Assistant-IP**, niet op het gateway-IP.  
   Op de HA-host zelf mag je `127.0.0.1` gebruiken (localhost is altijd toegelaten).

## Toegang

- Clients op de **`/24`** van de NWM: toegelaten.  
- **Localhost** (loopback): altijd toegelaten.  
- Andere subnetten: geweigerd.

Ruwe RX (inclusief Program-verkeer) gaat mee naar clients; client-TX wordt doorgestuurd onder de hub-request-lock.

## Zonder repeater

Zonder deze functie heb je een tweede NWM/NWX of een **BL-NWM2** nodig om HA en BLConfig tegelijk te gebruiken.

## Waarschuwing

De repeater is nog weinig getest. Gebruik hem voorlopig **niet** als enige pad voor kritieke **Program**-acties in BLConfig.
