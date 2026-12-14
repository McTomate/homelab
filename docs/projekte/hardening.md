# Netzwerk- und Firewall-Hardening

**Status:** Grundlegende Härtung umgesetzt und getestet (14.12.2026)

Die bestehende OPNsense-Firewall wurde um weitere Schutz- und Erkennungsebenen erweitert. Ziele: die Angriffsfläche verkleinern, administrative Zugänge absichern und Sicherheitsereignisse nachvollziehbar machen. Vor den Änderungen wurde die Konfiguration gesichert. Danach wurde schrittweise geändert und nach jedem Schritt die Funktion geprüft.

## Maßnahmen

| Bereich | Umsetzung |
|---|---|
| Patchstand | OPNsense aktualisiert, Funktion danach geprüft |
| Weboberfläche | Eigener Admin-Benutzer mit TOTP (2FA), Zugriff nur aus dem Management-Netz |
| SSH | Nur Ed25519-Schlüssel mit Passphrase, Passwort- und Root-Login deaktiviert, nur aus dem Management-Netz |
| WAN | Speedport geprüft (Firmware, WLAN und WPS aus). Einzige Portfreigabe ist WireGuard, Bogon-Filter aktiv |
| Firewall-Regeln | Nach Least Privilege überprüft, Aliase eingeführt, Zugriffe auf die Firewall-Verwaltung aus anderen Netzen explizit gesperrt |
| DNS | Klassisches DNS nur zu AdGuard Home und den freigegebenen Resolvern, andere DNS-Server gesperrt |
| IPv6 | Am WAN deaktiviert. Intern bleibt IPv6 für Matter aktiv, mögliche DNS-Umgehung über IPv6 mit Wireshark und nslookup geprüft |
| Angriffserkennung | Suricata im IDS-Modus für Management-, Client- und IoT-Netz. Vorerst nur Erkennung, damit Fehlalarme bewertet werden, bevor legitimer Verkehr blockiert wird |
| Threat Intelligence | IP-Reputationsliste mit rund 1.750 Einträgen, gesperrt vor den Internetfreigaben |
| Monitoring | Monit überwacht CPU, RAM, Speicher und kritische Dienste wie Suricata und DNS. Alarme gehen per E-Mail, unabhängig von Uptime Kuma und Home Assistant. dpinger überwacht die WAN-Verbindung über ein externes Ziel |

## Tests

| Test | Ergebnis |
|---|---|
| Anmeldung mit TOTP und SSH-Schlüssel | ✅ erfolgreich |
| DNS über AdGuard Home | ✅ erfolgreich |
| Direkte DNS-Anfrage an einen externen Server über IPv6 | ✅ keine Antwort (Timeout) |
| Externer Porttest und UPnP-Test | ✅ bestanden |
| Monit-Alarm (Schwellwert kurz gesenkt) | ✅ E-Mail empfangen |
| Suricata unter Last (Speedtest) | CPU-Spitze ca. 44 %, RAM ca. 20 % auf dem Intel N150 |

## Auswertung von Meldungen

Suricata-Alerts werden zeitlich mit dem Query-Log von AdGuard Home abgeglichen, bevor etwas gesperrt wird. Eine Top-Level-Domain allein ist kein Sperrgrund.

| Meldung | Ergebnis |
|---|---|
| DNS-Anfragen an `.to`-Domains | `easylist.to`, Update der Werbefilterlisten, unbedenklich |
| Anfrage an `html-load.cc` | Von AdGuard Home bereits blockiert. Einzelner Treffer, kein Hinweis auf eine Infektion |
| Häufige Anfragen des Smart-TVs | noch in Untersuchung |

## Grenzen

Die Tests decken nur den geprüften Umfang ab und ersetzen keinen Penetrationstest. Suricata erkennt Angriffe, blockiert sie aber noch nicht.

## Nächste Schritte

- [ ] WireGuard-Peers und Freigaben überprüfen
- [ ] Ausgehenden Verkehr aus dem IoT-Netz weiter einschränken
- [ ] Management-Netz weiter absichern
- [ ] DNS-over-HTTPS als Umgehung von AdGuard Home prüfen
- [ ] Suricata kontrolliert in den IPS-Modus schalten
- [ ] Vollständiger externer TCP-, UDP- und IPv6-Scan
- [ ] Logs zentral auf einem Syslog-Server sammeln
