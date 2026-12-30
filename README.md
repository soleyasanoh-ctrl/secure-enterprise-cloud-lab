# Secure Enterprise Cloud Lab

Lab personnel qui reproduit le réseau d'une petite entreprise, entièrement virtualisé, avec des outils gratuits ou open source. Il est construit et sécurisé étape par étape.

![Topologie du lab](docs/phase-0/topologie.png)

*Architecture prévue. Le pare-feu, les 9 VLAN et le poste de test existent ; les serveurs arrivent dans les phases suivantes.*

## Avancement

| Phase | Contenu | État |
|---|---|---|
| 0 | Préparation, plan IP, matrice de flux, topologie | Terminée |
| 1 | Pare-feu OPNsense, VLAN, DHCP, DNS, règles de filtrage | Terminée |
| 2 | Gestion des identités et bastion d'administration | À venir |
| 3 | Application web, proxy et TLS | À venir |
| 4 | Supervision avec Wazuh | À venir |

## Documentation

**Phase 0**
- [Préparation](docs/phase-0/phase-0-preparation.md) et [journal de bord](docs/phase-0/journal-phase-0.md)
- [Inventaire matériel](docs/phase-0/inventaire-materiel.md)
- [Plan IP et VLAN](docs/phase-0/plan-ip.md)
- [Matrice de flux](docs/phase-0/matrice-flux.md)
- [Topologie](docs/phase-0/topologie.md)

**Phase 1**
- [Gabarit Debian](docs/phase-1/gabarit-debian.md)
- [Installation d'OPNsense](docs/phase-1/installation-opnsense.md)
- Tests [T01](docs/phase-1/T01.md) et [T14](docs/phase-1/T14.md)
- [Captures et résultats](evidence/redacted/phase1)

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| `docs` | documentation, un dossier par phase |
| `evidence` | preuves : captures et résultats de tests (`redacted` = informations sensibles masquées) |
| `configs/sanitized` | configurations sans secrets (à venir) |
| `scripts` | scripts (à venir) |

Aucun mot de passe, aucune clé et aucune sauvegarde brute de configuration n'est publié dans ce dépôt.
