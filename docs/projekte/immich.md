# Foto- und Videoserver mit Immich

**Status:** in Betrieb seit 26.12.2026

Immich sichert Fotos und Videos vom Smartphone auf dem eigenen Server, ohne Cloud-Anbieter. Weil es um unersetzliche Daten geht, lag der Schwerpunkt auf einem **automatischen, verschlüsselten und überwachten Backup**.

## Aufbau

```mermaid
flowchart LR
    phone([Smartphone<br>WLAN oder WireGuard]) --> immich

    subgraph pve[Proxmox-Host]
        subgraph vm[VM 201 · Debian 13]
            immich[Immich<br>Docker Compose]
        end
        nvme[(NVMe-SSD<br>System, Datenbank)]
        pool[(Medienpool<br>Fotos, Videos)]
        script[Backup-Skript<br>mit Restic]
        hdd[(Backup-HDD<br>verschlüsselt)]
    end

    immich --- nvme
    immich ---|VirtioFS| pool
    nvme -.-> script
    pool -.-> script
    script -.-> hdd
    script -. Status .-> kuma[Uptime Kuma]
```

| | |
|---|---|
| VM | 4 vCPU, 8 GiB RAM, 40 GiB Systemplatte |
| Container | Immich Server, Machine Learning, PostgreSQL, Valkey |
| Netz | VLAN 20, `immich.home.arpa` über DHCP-Reservierung und internen DNS |
| Zugriff | Nur aus dem Client-VLAN und über WireGuard, je eine gezielte Firewall-Regel. Keine zusätzliche Portfreigabe ins Internet |

**Schutz vor fehlendem Speicher:** Docker startet erst, wenn der Medienpool eingebunden ist. Sonst würde Immich neue Fotos unbemerkt auf die Systemplatte schreiben.

[![Immich-Statistik: 2.748 Fotos und 207 Videos, zusammen 67 GiB](../bilder/immich-statistik.png)](../bilder/immich-statistik.png)

## Backup

| Sicherung | Zeitplan | Aufbewahrung |
|---|---|---|
| Fotos, Datenbank und Konfiguration (Restic) | täglich, 04:30 Uhr | 7 Tages-, 4 Wochen- und 6 Monatsstände |
| Gesamte VM (Proxmox) | samstags, 01:00 Uhr | letzte 4 |

Ein eigenes Bash-Skript auf dem Proxmox-Host steuert den Ablauf, gestartet von einem systemd-Timer:

1. Über den QEMU Guest Agent wird der Immich-Server kurz angehalten und ein konsistenter Datenbank-Dump erstellt.
2. Restic sichert Dump, Konfiguration und Medien verschlüsselt auf die Backup-HDD und räumt alte Stände auf.
3. Schlägt ein Schritt fehl, startet das Skript den Immich-Server trotzdem wieder.
4. Das Ergebnis geht an Uptime Kuma. Bleibt die Meldung aus, gibt es ebenfalls Alarm.

Erstes vollständiges Backup mit Restic:

[![Restic-Ausgabe: 10.486 Dateien mit 69 GiB in 20:40 Minuten gesichert, darunter der angelegte Snapshot](../bilder/immich-restic.png)](../bilder/immich-restic.png)

## Monitoring

Uptime Kuma fragt jede Minute die Immich-API ab. Der Status des Backups läuft als eigener Monitor mit.

[![Uptime Kuma mit den Monitoren für Immich und das Immich-Backup](../bilder/immich-monitoring.png)](../bilder/immich-monitoring.png)

## Tests

| Test | Ergebnis |
|---|---|
| Medienpool nach Neustart der VM verfügbar | ✅ erfolgreich |
| Smartphone-Sync, Zugriff aus dem WLAN und über WireGuard | ✅ erfolgreich |
| Erstes Backup | ✅ 69 GiB in knapp 21 Minuten |
| Zweites Backup (nur Änderungen) | ✅ 14 Sekunden |
| Foto wiederhergestellt | ✅ SHA-256 identisch mit dem Original |
| Datenbank-Dump | ✅ Integrität geprüft |
| Statusmeldung an Uptime Kuma | ✅ erfolgreich |

## Grenzen und nächste Schritte

Getestet ist bisher die Wiederherstellung einzelner Dateien, noch nicht die der gesamten Anwendung. Alle Kopien liegen außerdem noch im selben Gerät.

- [ ] Kopie außerhalb des Hosts, um die 3-2-1-Strategie zu erfüllen
- [ ] Kompletter Restore von Datenbank und Anwendung in einer Testinstanz
- [ ] HTTPS über einen zentralen Reverse Proxy mit interner PKI
