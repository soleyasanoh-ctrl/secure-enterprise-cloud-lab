# Journal de bord : phase 0 (préparation)

Date : 28/12/2026. Phase 0 terminée. Le démarrage d'une première VM reste à vérifier en phase 1.

## Ce qui a été fait

| Étape | À quoi ça sert | Résultat |
|---|---|---|
| Vérification du PC | dimensionner le lab | i5-12450H, 16 Go de RAM, SSD NVMe |
| Vérification du réseau | éviter un conflit d'adresses | aucun conflit |
| Dossiers C:\Lab | séparer le lab des fichiers personnels | créés |
| VirtualBox | faire tourner les VM | mis à jour de 7.0.8 à 7.2.24 |
| ISO Debian 13.8.0 et OPNsense 26.7 | installer serveurs et pare-feu | téléchargées |
| Réseau privé hôte 192.168.56.1, sans DHCP | administrer le pare-feu depuis le PC | prêt |
| KeePassXC | ranger les mots de passe | base créée, hors du dépôt |
| Git et dépôt GitHub privé | historique et sauvegarde | en service |
| Arborescence et .gitignore | organiser et bloquer les fichiers sensibles | faits |
| Inventaire, plan IP, matrice de flux, schéma | concevoir avant de construire | dans docs/ |
| Modèle de fiche de test | prouver chaque protection | dans docs/07-tests/ |
| Cisco Packet Tracer | maquette de commutation | installé |

## Problèmes et solutions

| Problème | Solution |
|---|---|
| VirtualBox : échec de l'objet COM (service VBoxSDS désactivé) | en administrateur : `sc config VBoxSDS start= demand` |
| Base KeePassXC enregistrée au mauvais endroit | fichier déplacé dans C:\Lab |
| Liste .gitignore collée dans le terminal | fichier créé avec une commande echo |
| Image du schéma sous un nom aléatoire | copiée avec le bon nom |

## À surveiller

- VBS est actif : VirtualBox peut être plus lent.
- Phase 2 : installer aussi le paquet samba-ad-dc.
- Phase 3 : redémarrer nftables efface les règles temporaires ajoutées à la main.
- Maquette Cisco : ajouter une adresse de gestion et les ACL.

## Prochaine étape

Phase 1 : créer le gabarit Debian (tpl-debian).