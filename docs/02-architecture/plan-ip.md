# Plan IP et VLAN

Bloc du lab : `172.16.0.0/16`. Chaque zone a son VLAN et sa passerelle sur `fw01`.

| VLAN | Zone | Réseau | Passerelle (`fw01`) | Adressage | Usage |
|---|---|---|---|---|---|
| 10 | USERS | 172.16.0.0/25 | 172.16.0.1 | DHCP .11 à .126 | postes utilisateurs |
| 20 | FINANCE | 172.16.0.128/26 | 172.16.0.129 | DHCP .139 à .190 | postes finance |
| 30 | ADMIN | 172.16.0.192/27 | 172.16.0.193 | DHCP .203 à .222 | postes administratifs |
| 40 | IT | 172.16.0.224/27 | 172.16.0.225 | DHCP .235 à .254 | postes informatiques |
| 50 | DMZ | 172.16.1.0/28 | 172.16.1.1 | fixe | `proxy01` (prévu) |
| 60 | APP | 172.16.1.32/27 | 172.16.1.33 | fixe | `app01` (prévu) |
| 70 | DATA | 172.16.1.64/28 | 172.16.1.65 | fixe | `db01` (prévu) |
| 80 | SIEM | 172.16.1.80/28 | 172.16.1.81 | fixe | `wazuh01` (prévu) |
| 99 | MGMT | 172.16.1.16/29 | 172.16.1.17 | fixe | `dc01`, `bastion01` (prévus) |

Les 9 zones existent sur le pare-feu. Les serveurs « prévus » n'existent pas encore.

Le VLAN 999 (UNUSED) concerne seulement la maquette Cisco, pas encore réalisée.

## Adresses réservées aux futurs serveurs

| Serveur | Zone | Adresse | Phase |
|---|---|---|---|
| `dc01` | MGMT | 172.16.1.18 | 2 |
| `bastion01` | MGMT | 172.16.1.19 | 2 |
| `proxy01` | DMZ | 172.16.1.2 | 3 |
| `app01` | APP | 172.16.1.34 | 2 et 3 |
| `db01` | DATA | 172.16.1.66 | 3 |
| `wazuh01` | SIEM | 172.16.1.82 | 4 |

## Réseaux techniques

| Réseau | Rôle | Adresses |
|---|---|---|
| NAT VirtualBox | accès Internet de `fw01` (WAN, `em0`) | 10.0.2.15, reçue par DHCP |
| Réseau privé hôte | administration depuis Windows (LAN, `em1`) | Windows 192.168.56.1, `fw01` 192.168.56.2 |
| Réseau interne `lab-trunk` | transporte les 9 VLAN (`em2`) | aucune adresse sans VLAN |
