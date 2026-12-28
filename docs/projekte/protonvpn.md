# Proton VPN mit Kill-Switch

**Status:** Abgeschlossen und getestet am 28.12.2026

Der IPv4-Internetverkehr des Admin-PCs läuft über einen WireGuard-Tunnel zu Proton VPN. Der Tunnel endet auf der OPNsense, auf dem PC ist kein VPN-Client nötig. Fällt der Tunnel aus, sperrt ein Kill-Switch den Internetzugang. Für den gezielten Wechsel zwischen VPN und normalem Internetanschluss (WAN) gibt es ein PowerShell-Skript, das die OPNsense-API nutzt.

## Aufbau

```mermaid
flowchart LR
    pc[Admin-PC<br>VLAN 10] -->|Internet| fw[OPNsense]
    pc -->|DNS| ag[AdGuard Home<br>VLAN 20]
    ag -->|externe Namen| fw
    fw ==>|WireGuard| proton[Proton VPN]
    fw -. nur mit Bypass .-> wan[WAN]
```

| Baustein | Umsetzung |
|---|---|
| Tunnel | Eigene WireGuard-Instanz, getrennt vom [Fernzugriff](../remote-access.md) |
| Policy-Routing | Firewall-Regel schickt Ziele außerhalb der privaten Netze über das Proton-Gateway. Interne Dienste bleiben direkt erreichbar |
| Kill-Switch | Blockregel direkt unter der VPN-Regel. Zusätzlich wird der VPN-Verkehr markiert und am WAN-Ausgang gesperrt |
| DNS | AdGuard Home fragt für den Admin-PC den Proton-DNS, für lokale Namen (`home.arpa`) weiterhin die OPNsense |

Reihenfolge der Regeln (Ausschnitt). Der Bypass über WAN ist im Normalbetrieb deaktiviert:

[![Firewall-Regeln: deaktivierter Bypass, VPN-Regel, Kill-Switch, Internetfreigabe](../bilder/protonvpn-regeln.png)](../bilder/protonvpn-regeln.png)

## Problem: Verbindungen blieben auf dem alten Weg

Nach dem Umschalten nutzten neue Verbindungen sofort Proton VPN, bereits offene liefen teilweise weiter über WAN. Ursache sind die Firewall-States: OPNsense prüft die Regeln nur beim Aufbau einer Verbindung.

Das Skript ändert deshalb nicht nur die Regel, sondern beendet auch die alten Verbindungen. Es löscht nur States, die eindeutig zum Admin-PC und zu einem öffentlichen Ziel gehören. Lokale Verbindungen und andere Geräte bleiben unberührt.

**Absicherung des Skripts:**

- Eigener API-Benutzer nur für Regeln und States, Zugriff nur von der Adresse des Admin-PCs
- Prüfung des TLS-Zertifikats über den SHA-256-Fingerabdruck
- Zugangsdaten unter Windows verschlüsselt gespeichert

## Tests

| Test | Ergebnis |
|---|---|
| Tunnelausfall | ✅ Internet gesperrt, Firewall und AdGuard Home lokal erreichbar |
| DNS-Leak-Test | ✅ nur Server von Proton VPN sichtbar |
| Direkte Anfrage an fremde DNS-Server (UDP 53, DNS over TLS) | ✅ blockiert |
| IPv6 | ✅ keine Verbindung nach außen, daher kein Weg am Tunnel vorbei |

Verbleibende Verbindungen (NAT-Einträge) beim Umschalten:

| Zeitpunkt | Neue Verbindung über | Proton | WAN |
|---|---|---|---|
| Vor dem Wechsel | Proton VPN | 45 | 0 |
| Nach Wechsel auf WAN | WAN | 0 | 3 |
| Nach Rückkehr zu Proton | Proton VPN | 2 | 0 |

??? note "Selbsttest des Skripts mit simulierten Antworten (28 Prüfungen)"

    [![Ausgabe des Selbsttests: 28 Prüfungen bestanden](../bilder/protonvpn-selbsttest.png)](../bilder/protonvpn-selbsttest.png)

## Grenzen

- Der Tunnel gilt nur für den Admin-PC und nur für IPv4.
- Der Wechsel auf WAN ist kein Notbetrieb: Die Namensauflösung läuft auch dann über Proton und fällt mit dem Tunnel aus.
- Die automatische Rückkehr nach einem fehlgeschlagenen Wechsel ist nur simuliert getestet.
