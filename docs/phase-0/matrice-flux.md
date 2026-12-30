# Matrice de flux

Politique : tout ce qui n'est pas listé ci-dessous est refusé entre zones et journalisé.

## Flux autorisés

| Source | Destination | Port | Usage | Phase | Test |
|---|---|---|---|---|---|
| Zones du lab | Pare-feu (fw01) | TCP/UDP 53, UDP 123 | DNS et heure | 1 | T01 |
| USERS, FINANCE, ADMIN | proxy01 | TCP 443 (80 : redirection) | application web | 3 | T02 |
| IT | bastion01 | TCP 443 | accès au bastion | 2 | T05 |
| bastion01 | APP, DMZ, DATA | TCP 22 | administration SSH | 2 et 3 | T07 |
| proxy01 | app01 | TCP 3000 | proxy vers application | 3 | T10 |
| app01 | db01 | TCP 5432 | application vers base | 3 | T10 |
| APP | wazuh01 | TCP 1514, 1515 | agents Wazuh | 4 | T11, T12 |
| fw01 | wazuh01 | UDP 514 | journaux du pare-feu | 4 | T03 |
| Zones serveurs | Internet | TCP 80, 443 | mises à jour (temporaire) | 1 à 4 | - |

## Flux refusés à prouver

| Source | Destination | Port | Test |
|---|---|---|---|
| USERS | db01 | TCP 5432 | T03 |
| FINANCE | MGMT | TCP 22 | T04 |
| ADMIN | app01 (SSH direct) | TCP 22 | T06 |
| Autres VLAN et IPv6 | zones non autorisées | tous | T14 |