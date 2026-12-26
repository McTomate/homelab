# Dienste

## Proxmox-Host

| | |
|---|---|
| Version | Proxmox VE 9.3 |
| Hardware | Intel Core i5-6500 (4C/4T), 32 GB RAM |
| Speicher | NVMe-SSD (LVM-Thin), Medienpool mit 920 GiB, 1-TB-HDD für Backups |
| Netzwerk | VLAN-aware Bridge `vmbr0`, Trunk mit VLAN 10, 20 und 70 |
| Adresse | `pve.home.arpa` (`10.10.10.10`) |

VMs und Container bekommen ihr VLAN direkt am virtuellen Netzwerkadapter. Den Aufbau des Hosts und die Wiederherstellung aller Dienste beschreibt das Projekt [Proxmox-Migration](projekte/proxmox-migration.md).

## Übersicht

| Dienst | Typ | Adresse | VLAN |
|---|---|---|---|
| AdGuard Home | LXC 100 | `10.10.20.31` | 20 |
| Uptime Kuma | LXC 102 | `10.10.20.40` | 20 |
| OpenSpeedTest | LXC 101 | `10.10.20.50` | 20 |
| Vaultwarden | LXC 103 | `10.10.20.70` | 20 |
| Home Assistant | VM 200 (HAOS, 2 vCPU, 4 GiB) | `10.10.20.132` | 20 |
| [Immich](projekte/immich.md) | VM 201 (Debian 13, 4 vCPU, 8 GiB) | `10.10.20.166` | 20 |

## Backup

Proxmox sichert alle Gäste automatisch mit `vzdump` auf die Backup-HDD:

| Gäste | Zeitplan | Aufbewahrung |
|---|---|---|
| Immich | samstags, 01:00 Uhr | letzte 4 |
| AdGuard Home, OpenSpeedTest, Uptime Kuma | sonntags, 01:00 Uhr | letzte 4 |
| Home Assistant | sonntags, 02:00 Uhr | letzte 4 |
| Vaultwarden | täglich, 03:00 Uhr | letzte 7, dazu Wochen- und Monatsstände |

Fotos und Datenbank von Immich sichert zusätzlich täglich Restic, siehe [Backup im Immich-Projekt](projekte/immich.md#backup). Die Wiederherstellung ganzer Gäste ist seit der [Proxmox-Migration](projekte/proxmox-migration.md) erprobt.

## Monitoring

Uptime Kuma überwacht die Erreichbarkeit wichtiger Komponenten und Dienste. Statusänderungen gehen über Home Assistant als Push-Benachrichtigung aufs Smartphone. Meldungen bei Ausfall und Wiederherstellung sind getestet.

Zusätzlich überwacht Monit direkt auf der Firewall Ressourcen, Dienste und die WAN-Verbindung und alarmiert per E-Mail, unabhängig von Home Assistant. Details im Projekt [Netzwerk- und Firewall-Hardening](projekte/hardening.md).

[![Uptime-Kuma-Dashboard mit 20 überwachten Diensten](bilder/kuma.png)](bilder/kuma.png)
