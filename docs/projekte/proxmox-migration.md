# Proxmox-Migration und Storage-Erweiterung

**Status:** abgeschlossen am 25.12.2026

Der Proxmox-Host ist von einem Lenovo ThinkCentre auf ein ATX-Towersystem umgezogen, um mehr Speicher und Erweiterungsmöglichkeiten zu bekommen. Proxmox wurde neu installiert, alle produktiven Dienste kamen aus dem Backup zurück. Der Umzug ist damit auch ein **bestandener Restore-Test**.

[![Umbau: links der geöffnete ThinkCentre mit ausgebauter CPU, rechts das neue Towersystem](../bilder/umbau.jpeg)](../bilder/umbau.jpeg)

## Ergebnis

| | Vorher | Nachher |
|---|---|---|
| Plattform | Lenovo ThinkCentre | Tower mit MSI Z170-A PRO |
| CPU und RAM | Intel Core i5-6500, 32 GB | i5-6500 übernommen, 32 GB DDR4 |
| Systemdatenträger | SATA-SSD | NVMe-SSD |
| Proxmox VE | 9.1.1 | 9.3.1 |
| Belegung LVM-Thin | 86 % | 26 % |
| Medienspeicher | – | 920 GiB |

## Ablauf

1. **Sichern:** VMs und Container mit `vzdump` im Snapshot-Modus gesichert, dazu die Host-Konfiguration. Zweite Kopie auf einem USB-Datenträger, alle 11 Dateien per SHA-256 geprüft.
2. **Umbauen:** CPU übernommen, NVMe-SSD, drei SATA-SSDs und eine HDD eingebaut. Im BIOS VT-x, VT-d, UEFI und AHCI geprüft und den automatischen Start nach Stromausfall aktiviert.
3. **Installieren:** Proxmox VE neu aufgesetzt, Hostname, Management-IP und VLAN-fähige Bridge übernommen, Updates eingespielt.
4. **Wiederherstellen:** AdGuard Home, OpenSpeedTest, Uptime Kuma, Vaultwarden und Home Assistant mit gleichen IDs und Netzwerkeinstellungen zurückgespielt. AdGuard Home startet zuerst, weil die anderen Dienste DNS brauchen.
5. **Prüfen:** Nach einem Neustart starten alle fünf Gäste und alle Datenträger werden automatisch eingebunden. DNS und Dienste funktionieren.

[![Proxmox-Oberfläche: Uptime Kuma wird aus dem Backup wiederhergestellt, Ergebnis TASK OK](../bilder/restore.png)](../bilder/restore.png)

## Speicherkonzept

| Datenträger | Verwendung |
|---|---|
| NVMe-SSD | Proxmox und Gäste (LVM-Thin) |
| 3 × SATA-SSD | Gemeinsamer Medienpool mit mergerfs (ext4), vorbereitet für Immich und Jellyfin |
| 1-TB-HDD | Backups, samt vorhandener Sicherungen übernommen |

Die Datenträger sind über ihre UUIDs in `/etc/fstab` eingebunden. systemd-Abhängigkeiten sorgen dafür, dass der Pool erst nach den einzelnen SSDs eingehängt wird.

## Probleme und Lösungen

| Problem | Lösung |
|---|---|
| Alte und neue Systemplatte hätten LVM-Volume-Groups mit gleichem Namen | LVM-Signaturen und Partitionstabelle der alten Platte gezielt entfernt |
| Der belegte M.2-Steckplatz schaltet SATA-Anschlüsse ab | Laufwerke an aktive Anschlüsse gelegt |
| E-Mail-Benachrichtigungen kamen nicht an | Ursache in den Postfix-Logs gefunden: Direktversand über Spamhaus abgelehnt. Auf authentifizierten SMTP-Versand umgestellt |

## Grenzen und nächste Schritte

mergerfs fasst Datenträger zusammen, bietet aber **keine Redundanz**. Die Backup-HDD steckt zudem im selben Gerät wie die Daten.

- [x] [Immich](immich.md) mit eigener Backup-Strategie für Mediendateien
- [ ] Backup-Kopie außerhalb des Hosts
- [ ] Jellyfin installieren
- [ ] Datenträgergesundheit regelmäßig überwachen (SMART)
