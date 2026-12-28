# Plan IP et VLAN

Préfixe du lab : 172.16.0.0/16. Domaine : seclab.lan.

| VLAN | Zone | Réseau | Passerelle | Adressage | Machines prévues |
|---|---|---|---|---|---|
| 10 | USERS | 172.16.0.0/25 | 172.16.0.1 | DHCP .11 à .126 | client01 |
| 20 | FINANCE | 172.16.0.128/26 | 172.16.0.129 | DHCP .139 à .190 | client01 |
| 30 | ADMIN | 172.16.0.192/27 | 172.16.0.193 | DHCP .203 à .222 | client01 |
| 40 | IT | 172.16.0.224/27 | 172.16.0.225 | DHCP .235 à .254 | client01 |
| 50 | DMZ | 172.16.1.0/28 | 172.16.1.1 | statique | proxy01 (.2) |
| 60 | APP | 172.16.1.32/27 | 172.16.1.33 | statique | app01 (.34) |
| 70 | DATA | 172.16.1.64/28 | 172.16.1.65 | statique | db01 (.66) |
| 80 | SIEM | 172.16.1.80/28 | 172.16.1.81 | statique | wazuh01 (.82) |
| 99 | MGMT | 172.16.1.16/29 | 172.16.1.17 | statique | dc01 (.18), bastion01 (.19) |
| 999 | UNUSED | aucun | aucune | aucun | ports inutilisés (maquette Cisco) |

Administration du pare-feu : réseau privé hôte 192.168.56.0/24 (PC .1, OPNsense .2).