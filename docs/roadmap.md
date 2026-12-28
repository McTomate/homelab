# Roadmap

## 1. Medienserver

[Immich](projekte/immich.md) läuft auf dem eigenen Medienpool mit täglichem, verschlüsseltem Backup.

- [ ] Immich komplett in einer Testinstanz wiederherstellen
- [ ] Jellyfin installieren

## 2. Lokale KI

Lokale KI-Modelle auf dem Proxmox-Host betreiben.

## 3. Ansible-Automatisierung

Control Node: MacBook Air mit Ubuntu und Ansible Core 2.16.3

- [ ] Linux-Testsystem mit SSH-Zugriff bereitstellen
- [ ] Inventar und erstes Playbook erstellen (Updates, Softwareinstallation)
- [ ] Playbooks in Git versionieren, Ansible Vault einsetzen

## 4. Backup und Storage

Ziel ist eine 3-2-1-Strategie. Snapshots ersetzen keine Backups.

Automatische Proxmox-Backups auf eine eigene HDD laufen, die Wiederherstellung ist getestet.

- [ ] Dauerhaftes Backup-Ziel außerhalb des Proxmox-Hosts einrichten
- [ ] Datenträgergesundheit regelmäßig per SMART prüfen
- [ ] NAS planen, optional Proxmox Backup Server

## 5. Netzwerk und Security

Die Grundhärtung mit Suricata IDS ist umgesetzt. Offene Punkte stehen unter [Nächste Schritte im Hardening-Projekt](projekte/hardening.md#nachste-schritte).

- [ ] Konfigurationen von OPNsense, Switch und Access Point verschlüsselt sichern und Wiederherstellung testen
- [ ] DHCP-Bereiche, Reservierungen und Switch-VLANs vollständig dokumentieren
- [ ] Segmentierung erneut testen (u. a. Gästenetz)
- [ ] [LAN-Party-Netz](projekte/lanparty.md) mit fünf PCs unter Last testen
- [ ] Interne PKI und zentraler Reverse Proxy für internes HTTPS
- [ ] Optional: Zenarmor, NetFlow, CrowdSec, Wazuh

## 6. Weitere Dienste

- [ ] Monitoring erweitern: Proxmox-Ressourcen, SMART, Zertifikate, Backup-Status
