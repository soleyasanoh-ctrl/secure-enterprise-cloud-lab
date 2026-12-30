# Phase 0 : préparation du poste et du dépôt

**Statut : terminée** (déclarée terminée dans les notes du projet ; les points non vérifiés sont signalés plus bas).

## But

Avoir un PC prêt à faire tourner les machines virtuelles, un plan d'adressage choisi à l'avance et un dépôt GitHub privé pour garder la documentation et les preuves.

## Ce qui a été fait

| Étape | Résultat |
|---|---|
| Hyperviseur | VirtualBox 7.2.24 installé sur Windows |
| Dossier du lab | `C:\Lab`, avec `C:\Lab\ISO` (images d'installation) et `C:\Lab\VMs` (machines virtuelles) |
| Images | OPNsense 26.7 (dvd, amd64) et Debian 13.8.0 (netinst, amd64) |
| Réseau privé hôte | Carte Windows en `192.168.56.1/24`, pour administrer le pare-feu |
| Dépôt | `secure-enterprise-cloud-lab`, privé sur GitHub, cloné dans `C:\Lab\secure-enterprise-cloud-lab` |
| Plan IP | 9 zones dans `172.16.0.0/16`, voir [plan-ip.md](../02-architecture/plan-ip.md) |
| Flux | Voir [matrice-flux.md](../02-architecture/matrice-flux.md) |

## Choix et raisons

- **VirtualBox** : gratuit et suffisant pour un lab sur un seul PC.
- **`C:\Lab` au lieu de `D:\Lab`** : le guide propose `D:\Lab`, ce PC utilise `C:\Lab`. Tous les chemins sont adaptés.
- **Seul le dépôt est relié à GitHub** : les machines virtuelles et les images restent hors de Git.

## Règles de sécurité du dépôt

- Aucun mot de passe, clé privée, jeton ni donnée personnelle dans Git.
- La sauvegarde brute d'OPNsense (`config-*.xml`) contient des secrets : elle reste hors du dépôt.
- Un contrôle prévu n'est jamais présenté comme déjà en place.

## À vérifier ou à compléter

- [ ] Espace disque libre et adresse IP de la box, dans [inventaire-materiel.md](inventaire-materiel.md).
- [ ] Le serveur DHCP du réseau privé hôte est bien désactivé dans VirtualBox.
- [ ] Le `.gitignore` contient bien `config-*.xml`, `*.kdbx`, `*.key`, `*.pem`, `.env`, `*.vdi` et `*.ova`.
- [ ] Les mots de passe du lab sont rangés dans KeePassXC, hors du dépôt.
