# Inventaire matériel et machines virtuelles

## PC hôte

| Élément | Valeur |
|---|---|
| Système | Windows |
| Processeur | Intel Core i5-12450H |
| Mémoire totale | 16 Go |
| Mémoire disponible | environ 6 à 7 Go, navigateur fermé |
| Disque | SSD NVMe, plus de 100 Go libres (valeur exacte à compléter) |
| Virtualisation | active : les machines 64 bits démarrent dans VirtualBox |
| Hyperviseur | VirtualBox 7.2.24 |

## Machines virtuelles à la fin de la phase 1

| VM | Rôle | Système | CPU | Mémoire | Disque | Réseau |
|---|---|---|---|---|---|---|
| `tpl-debian` | gabarit à cloner, jamais redémarré | Debian 13.8.0 | 1 | 512 Mo | 20 Go dynamique | NAT |
| `fw01` | pare-feu et routeur | OPNsense 26.7.11p3 | 1 | 2048 Mo | 20 Go dynamique | NAT, réseau privé hôte, `lab-trunk` |
| `client01` | poste de test | clone lié de `tpl-debian` | 1 | 512 Mo | clone lié | `lab-trunk` |

**Écart avec le guide :** le guide prévoit 1 Go pour `fw01`. Ici, il a 2 Go, à prendre en compte dans le budget mémoire des phases suivantes.

## Instantanés

| VM | Instantané | Pris le | Contenu |
|---|---|---|---|
| `tpl-debian` | `base-propre` | 30/12/2026 00:20 | gabarit durci, prêt à cloner |
| `fw01` | `Instantané 1` | 30/12/2026 09:01 | avant la mise à jour |
| `fw01` | `opnsense-installe` | 30/12/2026 09:54 | OPNsense installé et à jour |
| `fw01` | `vlans-crees` | 30/12/2026 11:14 | VLAN créés |
| `fw01` | `phase1-regles` | 30/12/2026 16:02 | DHCP, alias et règles |
| `fw01` | `phase1-ok` | 30/12/2026 17:14 | fin de phase 1 |
| `client01` | `phase1-ok` | 30/12/2026 17:14 | fin de phase 1, client en zone IT |

La restauration d'un instantané n'a pas encore été testée (test T13).
