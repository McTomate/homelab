# Roadmap

## 1. Proxmox-Umzug auf neue Hardware

Der Umzug läuft über Backup und Restore und dient damit gleichzeitig als Nachweis der Wiederherstellung.

- [ ] Alle VMs und Container sichern
- [ ] Auf der neuen Hardware wiederherstellen und Funktion prüfen
- [ ] Ablauf, Dauer und Probleme dokumentieren

## 2. Lokale KI

Das [Windows-AD-Lab](projekte/windows-ad.md) wird nicht weiter ausgebaut. Es soll perspektivisch zurückgebaut werden, seine Ressourcen sind dann für lokale KI vorgesehen.

## 3. Ansible-Automatisierung

Control Node: MacBook Air mit Ubuntu und Ansible Core 2.16.3

- [ ] Linux-Testsystem mit SSH-Zugriff bereitstellen
- [ ] Inventar und erstes Playbook erstellen (Updates, Softwareinstallation)
- [ ] Playbooks in Git versionieren, Ansible Vault einsetzen
- [ ] Windows-Verwaltung über WinRM testen

## 4. Backup und Storage

Ziel ist eine 3-2-1-Strategie. Snapshots ersetzen keine Backups.

- [ ] Datenträger inventarisieren, SSDs per SMART und Temperaturtest prüfen
- [ ] Dauerhaftes Backup-Ziel festlegen, automatische Proxmox-Backups einrichten
- [ ] NAS planen, optional Proxmox Backup Server

## 5. Netzwerk und Security

Die Grundhärtung mit Suricata IDS ist umgesetzt. Offene Punkte stehen unter [Nächste Schritte im Hardening-Projekt](projekte/hardening.md#nachste-schritte).

- [ ] Konfigurationen von OPNsense, Switch und Access Point verschlüsselt sichern und Wiederherstellung testen
- [ ] DHCP-Bereiche, Reservierungen und Switch-VLANs vollständig dokumentieren
- [ ] Segmentierung erneut testen (u. a. Gästenetz)
- [ ] Optional: Zenarmor, NetFlow, CrowdSec, Wazuh

## 6. Weitere Dienste

- [ ] Monitoring erweitern: Proxmox-Ressourcen, SMART, Zertifikate, Backup-Status
- [ ] Jellyfin-Medienserver nach dem NAS
