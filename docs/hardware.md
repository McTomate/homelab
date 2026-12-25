# Hardware

![Homelab von vorne: links der Proxmox-Tower, rechts das Regal mit Monitor und Firewall](bilder/hl_front.jpeg){ width="49%" }
![Homelab von hinten: Verkabelung von Firewall und Switch](bilder/hl_back.jpeg){ width="49%" }

| Gerät | Daten | Aufgabe |
|---|---|---|
| N150 Mini-PC | Intel N150, 8 GB RAM, 4 × RJ45 | OPNsense-Firewall |
| Tower mit MSI Z170-A PRO | Intel Core i5-6500 (4C/4T), 32 GB DDR4 | Proxmox-Host |
| UGREEN CM933 | Managed Switch, 5 Ports | VLAN-Switching |
| TP-Link TL-7AP5100HC-PoE/DC | Access Point | WLAN für Clients, IoT und Gäste |
| Speedport | Telekom-Router | Internet-Uplink |
| MacBook Air 2013 | Intel i5, 4 GB RAM, Ubuntu | Ansible-Control-Node |
| Lenovo Tab M10 Gen 3 | Tablet | Home-Assistant-Dashboard |

**Speicher im Proxmox-Host:** NVMe-SSD für System und Gäste, drei SATA-SSDs als Medienpool (920 GiB), 1-TB-HDD für Backups. Details unter [Proxmox-Migration](projekte/proxmox-migration.md#speicherkonzept).

**Reserve:** zwei ältere Notebooks als Linux- und Testsysteme.

**Geplant:** separates NAS für Daten und Backups.
