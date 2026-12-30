# Matrice de flux

Principe : tout ce qui n'est pas autorisé explicitement est refusé.

## 1. En place à la fin de la phase 1

| N° | Source | Destination | Port | Décision | Preuve |
|---|---|---|---|---|---|
| 1 | les 9 zones | `fw01` | TCP/UDP 53 (DNS) | autoriser | testé depuis USERS, FINANCE, ADMIN et IT : [T01](../07-tests/T01.md) |
| 2 | les 9 zones | `fw01` | UDP 123 (heure) | autoriser | règle en place, **pas encore testée** |
| 3 | DMZ, APP, DATA, SIEM, MGMT | Internet, sauf réseaux privés | TCP 80 et 443 | autoriser | règle en place, **pas encore testée** (aucun serveur) |
| 4 | toutes les zones | tout le reste | tous | refuser et journaliser | [T14](../07-tests/T14.md), avec ses limites |
| 5 | PC Windows (LAN) | `fw01` et toutes les zones | tous | autoriser, **temporaire** | SSH vers `client01` utilisé dans les 4 zones |

Le flux 5 vient de la règle LAN par défaut d'OPNsense et d'une route ajoutée dans Windows. Il est pratique pour construire le lab, mais il contourne le futur bastion. Il doit être limité en phase 2.

## 2. Prévu, pas encore en place

| Source | Destination | Port | Décision | Phase | Test |
|---|---|---|---|---|---|
| IT | `bastion01` | TCP 443 | autoriser | 2 | T05 |
| `bastion01` | serveurs autorisés | TCP 22 | autoriser | 2 | T07 |
| ADMIN | serveurs, SSH direct | TCP 22 | refuser | 2 | T06 |
| FINANCE | MGMT | TCP 22 | refuser | 2 | T04 |
| USERS, FINANCE, ADMIN | `proxy01` | TCP 443 | autoriser | 3 | T02 |
| `proxy01` | `app01` | port de l'application | autoriser | 3 | T10 |
| `app01` | `db01` | TCP 5432 ou 3306 | autoriser | 3 | T10 |
| USERS | DATA | TCP 5432 et 3306 | refuser | 3 | T03 |
| serveurs et `fw01` | `wazuh01` | ports de Wazuh | autoriser | 4 | T11, T12 |

Les refus de ce tableau sont déjà couverts par le blocage par défaut. Ils restent « prévus » ici car leurs tests officiels demandent des serveurs qui n'existent pas encore.
