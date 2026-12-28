# Inventaire matériel

Relevé le 28/12/2026.

| Élément | Valeur |
|---|---|
| Système | Windows 11 Professionnel 26H2 |
| Processeur | Intel Core i5-12450H (8 cœurs, 12 threads) |
| RAM | 16 Go (6,0 Go disponibles au relevé) |
| Disque | SSD NVMe, environ 175 Go libres sur C: |
| Virtualisation | Active (hyperviseur détecté, sécurité VBS en cours d'exécution) |
| Réseau domestique | 192.168.1.0/24, pas de conflit avec 172.16.0.0/16 |

## Outils

| Outil | Version |
|---|---|
| VirtualBox | 7.2.24 |
| Git | 2.52.0 |
| Debian (ISO) | 13.8.0 netinst amd64 |
| OPNsense (ISO) | 26.7 DVD amd64 |

## Registre des risques

| Risque | Effet | Mesure |
|---|---|---|
| RAM insuffisante | VM lentes ou bloquées | 5,5 Go de VM au maximum, applications fermées |
| VBS actif | VirtualBox plus lent | tester avec la première VM avant tout changement |
| Erreur de règle pare-feu | perte d'accès | snapshot avant chaque changement, console VirtualBox |
| Secret publié sur GitHub | compromission | .gitignore, relecture avant chaque commit |
| Conflit d'adresses avec la box | lab injoignable | vérifié : aucun conflit |