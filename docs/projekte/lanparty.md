# LAN-Party-Netz mit Traffic Shaping

**Status:** Eingerichtet und mit einem PC getestet am 28.12.2026, Praxistest mit fünf Spielern steht aus

Für eine LAN-Party mit fünf Spielern gibt es ein eigenes, vom Homelab getrenntes Netz. Traffic Shaping auf der OPNsense hält die Latenz niedrig, auch wenn ein Gerät die Leitung auslastet.

## Aufbau

| Baustein | Umsetzung |
|---|---|
| Netz | `10.10.80.0/24` an einem eigenen Port der OPNsense, ohne VLAN-Tag |
| DHCP und DNS | dnsmasq verteilt die Adressen und AdGuard Home als DNS-Server |
| Internet | Direkt über WAN, unabhängig vom [VPN des Admin-PCs](protonvpn.md) |
| Firewall | DNS nur zu AdGuard Home. Firewall, private Netze und IP-Reputationsliste gesperrt, danach Internet erlaubt |

## Problem: Hohe Latenz unter Last

Ohne Shaping stieg die Latenz bei ausgelastetem Upload im Mittel um 60 ms. Ursache ist Bufferbloat: Pakete stauen sich in den Puffern vor der Internetleitung, und Spiele reagieren verzögert.

**Lösung:** Zwei Pipes mit FlowQueue-CoDel begrenzen das Netz auf 220 Mbit/s im Download und 35 Mbit/s im Upload, jeweils rund 18 % unter der gemessenen Geschwindigkeit. So entsteht die Warteschlange auf der OPNsense, die sie kurz hält und die Bandbreite zwischen den Verbindungen verteilt.

Die Zähler im Shaper bestätigen, dass der Verkehr in beiden Richtungen durch die Warteschlangen läuft:

[![Shaper-Status: Limits, Pakete und Datenmenge für Download und Upload](../bilder/lanparty-shaper.png)](../bilder/lanparty-shaper.png)

## Ergebnis

Je ein Waveform-Bufferbloat-Test am selben PC:

| Messgröße | Ohne Shaping | Mit Shaping |
|---|---|---|
| Download | 269,5 Mbit/s | 212,9 Mbit/s |
| Upload | 42,9 Mbit/s | 32,8 Mbit/s |
| Zusatzlatenz beim Download | +21 ms | +0 ms |
| Zusatzlatenz beim Upload | +60 ms | +0 ms |
| 95. Perzentil der Latenz beim Upload | 82,4 ms | 19,6 ms |
| Bufferbloat-Note | B | **A+** |

Der Preis dafür sind rund 21 % weniger Durchsatz im Download und 24 % im Upload.

## Tests der Abschottung

| Test | Ergebnis |
|---|---|
| DHCP und Namensauflösung über AdGuard Home | ✅ erfolgreich |
| Direkte Anfrage an einen fremden DNS-Server | ✅ keine Antwort |
| Weboberflächen von OPNsense, Vaultwarden und Speedport | ✅ nicht erreichbar |

## Grenzen

- Die Werte stammen aus je einer Messung mit einem PC. Der Test mit fünf PCs am Switch steht noch aus.
- Das Shaping gilt nur für das LAN-Party-Netz. Große Übertragungen aus anderen Netzen können die Leitung weiterhin auslasten.
- Das Limit gilt für alle Spieler gemeinsam, ein fester Anteil pro Gerät ist nicht vorgegeben.
