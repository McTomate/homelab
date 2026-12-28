# Homelab

Virtualisierte, segmentierte Testumgebung nach dem Vorbild einer kleinen bis mittelständischen Unternehmens-IT. Sie dient dazu, Netzwerk- und Firewall-Konzepte, Linux- und Windows-Server sowie Automatisierung praktisch umzusetzen. Wo möglich, kommen kostenlose Lösungen und Community-Editionen zum Einsatz.

**Stand:** 28.12.2026

## Highlights

- **6 VLANs** mit restriktivem Firewall-Konzept auf OPNsense: Management, Server, Clients, IoT, Gäste und Lab
- **Smart Home über VLAN-Grenzen:** Matter über IPv6 und mDNS zwischen Server- und IoT-Netz
- **WireGuard-VPN mit minimalen Rechten:** nur ausgewählte Dienste, keine Admin-Oberflächen
- **Monitoring:** Uptime Kuma meldet Ausfälle über Home Assistant aufs Smartphone
- **Active-Directory-Lab:** Domäne mit Dateiserver, AGDLP-Berechtigungen, Gruppenrichtlinien und Windows LAPS in einem isolierten VLAN
- **Firewall-Hardening:** 2FA und SSH-Schlüssel für Admin-Zugänge, Suricata IDS, IP-Reputationslisten und eigene Alarmierung auf der Firewall
- **Proxmox-Migration:** Umzug auf neue Hardware mit vollständiger Wiederherstellung aus geprüften Backups und neuem Speicherkonzept
- **Eigener Fotoserver:** Immich mit Docker, verschlüsseltem Restic-Backup per eigenem Skript und Überwachung in Uptime Kuma
- **VPN-Gateway mit Kill-Switch:** Policy-Routing über Proton VPN auf OPNsense, Umschaltung per PowerShell und Firewall-API
- **Traffic Shaping:** Zusatzlatenz unter Upload-Last im LAN-Party-Netz von 60 ms auf nahezu 0 gesenkt, vorher und nachher gemessen

## Netzwerkplan

```mermaid
flowchart TB
    internet((Internet)) --- speedport[Speedport]
    speedport --- fw[OPNsense fw01<br>Routing · Firewall · DHCP · IDS]
    vpn([WireGuard-Clients<br>10.10.90.0/24]) -. VPN .-> fw
    fw -. WireGuard .-> proton([Proton VPN<br>nur Admin-Desktop])
    fw ===|Trunk| sw[Managed Switch sw01]
    sw ---|VLAN 10| desk[Admin-Desktop]
    fw ---|eigener Port| lan[LAN-Party-Netz<br>10.10.80.0/24]
    fw ===|VLAN 40/50/60| ap
    sw ===|Trunk| pve

    subgraph pve[Proxmox-Host]
        subgraph v20[VLAN 20 · SERVER]
            svc[AdGuard Home<br>Uptime Kuma<br>Vaultwarden<br>OpenSpeedTest<br>Immich]
            ha[Home Assistant]
        end
    end

    subgraph ap[Access Point]
        w40[VLAN 40 · Clients]
        w50[VLAN 50 · IoT<br>TV, Lampen]
        w60[VLAN 60 · Gäste]
    end

    ha -. Matter / IPv6 .- w50
```

## Technologien

| Bereich | Technologie |
|---|---|
| Virtualisierung und Container | Proxmox VE 9.3 (KVM, LXC), Docker Compose |
| Storage und Backup | LVM-Thin, mergerfs, VirtioFS, vzdump, Restic |
| Firewall, Routing, DHCP, VPN | OPNsense mit dnsmasq und WireGuard |
| Netzwerk | UGREEN Managed Switch, TP-Link Access Point |
| DNS | AdGuard Home, Windows Server DNS |
| Security | Suricata IDS, IP-Reputationslisten, TOTP, SSH mit Ed25519-Schlüsseln |
| Windows | Windows Server 2022, Windows 11, Active Directory, Gruppenrichtlinien, Windows LAPS |
| Monitoring | Uptime Kuma, Monit, dpinger |
| Smart Home | Home Assistant, Matter |
| Passwortverwaltung | Vaultwarden |
| Fotos und Videos | Immich |
| Automatisierung | Bash, PowerShell, OPNsense-API, systemd-Timer, Ansible (im Aufbau) |

## Status

| Bereich | Stand |
|---|---|
| Netzwerk und Virtualisierung | ✅ funktionsfähig |
| Smart Home | ✅ abgeschlossen am 01.11.2026 |
| Windows-AD-Lab | ✅ Grundkonfiguration abgeschlossen am 04.11.2026 |
| Netzwerk- und Firewall-Hardening | ✅ Grundhärtung abgeschlossen am 14.12.2026 |
| Proxmox-Migration und Storage | ✅ abgeschlossen am 25.12.2026 |
| Fotoserver mit Immich | ✅ in Betrieb seit 26.12.2026 |
| Proton VPN mit Kill-Switch | ✅ abgeschlossen am 28.12.2026 |
| LAN-Party-Netz mit Traffic Shaping | 🔄 eingerichtet am 28.12.2026, Praxistest offen |
| Jellyfin, Ansible, lokale KI | 📋 geplant |
