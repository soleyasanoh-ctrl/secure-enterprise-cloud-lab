# Phases 1B et 1C : pare-feu OPNsense, VLAN et client de test

**Statut : terminées le 30/12/2026.** Ce document décrit ce qui a été réellement fait, y compris les écarts avec le guide.

## But

`fw01` relie 9 zones réseau, donne une adresse aux postes de 4 zones et bloque les échanges entre zones.

## 1. Machine virtuelle

| Élément | Valeur |
|---|---|
| Type | BSD, FreeBSD 64 bits, EFI désactivé |
| Ressources | 1 processeur, 2048 Mo, disque VDI dynamique de 20 Go |
| Carte 1 (`em0`, WAN) | NAT |
| Carte 2 (`em1`, LAN) | réseau privé hôte |
| Carte 3 (`em2`) | réseau interne `lab-trunk`, mode promiscuité « Tout autoriser » |
| Modèle des cartes | Intel PRO/1000 MT Desktop |

## 2. Installation

1. Démarrage sur l'image OPNsense 26.7, clavier français.
2. **Install (UFS)**, partition GPT, disque `ada0`. UFS consomme moins de mémoire que ZFS.
3. Mémoire montée à 4096 Mo pendant l'installation, puis remise à 2048 Mo.
4. Image retirée du lecteur, puis redémarrage.
5. Console, option 1 : WAN sur `em0`, LAN sur `em1`, sans LAGG ni VLAN.
6. Console, option 2 : LAN en `192.168.56.2/24`, sans passerelle, sans IPv6, sans DHCP, HTTPS conservé.

## 3. Réglages de base

Interface web : `https://192.168.56.2`, avec un certificat auto-signé.

| Réglage | Valeur |
|---|---|
| Nom, domaine | `fw01`, `seclab.lan` |
| Fuseau horaire | Africa/Lagos |
| WAN | DHCP, réseaux privés et bogons bloqués en entrée |
| Mot de passe `root` | changé, jamais écrit dans ce dépôt |
| Version | mise à jour de 26.7 vers **26.7.11p3** |

## 4. VLAN

Les 9 VLAN ont `em2` comme carte parente. Chaque interface a une adresse IPv4 fixe et aucune adresse IPv6.

| Tag | Interface | Adresse |
|---|---|---|
| 10 | USERS | 172.16.0.1/25 |
| 20 | FINANCE | 172.16.0.129/26 |
| 30 | ADMIN | 172.16.0.193/27 |
| 40 | IT | 172.16.0.225/27 |
| 50 | DMZ | 172.16.1.1/28 |
| 60 | APP | 172.16.1.33/27 |
| 70 | DATA | 172.16.1.65/28 |
| 80 | SIEM | 172.16.1.81/28 |
| 99 | MGMT | 172.16.1.17/29 |

![Interfaces](../../evidence/redacted/phase1/01-interfaces-assignations.png)

## 5. DHCP, DNS, heure et IPv6

- **DHCP** : Dnsmasq, sur USERS, FINANCE, ADMIN et IT seulement. Annonces de routeur IPv6 désactivées.
- **DNS** : Unbound, sur le port 53. Dnsmasq utilise le port 53053 pour éviter un conflit.
- **Heure** : service NTP laissé avec ses réglages d'origine.
- **IPv6** : option **Interfaces > Paramètres > Turn off IPv6** cochée.

| Zone | Première adresse | Dernière adresse |
|---|---|---|
| USERS | 172.16.0.11 | 172.16.0.126 |
| FINANCE | 172.16.0.139 | 172.16.0.190 |
| ADMIN | 172.16.0.203 | 172.16.0.222 |
| IT | 172.16.0.235 | 172.16.0.254 |

![Plages DHCP](../../evidence/redacted/phase1/02-plages-dhcp.png)

## 6. Alias

| Alias | Type | Contenu |
|---|---|---|
| `NETS_LAB` | réseau | 172.16.0.0/16 |
| `RESEAUX_PRIVES` | réseaux | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 |
| `PORTS_WEB` | ports | 80, 443 |
| `PROXY01` | hôte | 172.16.1.2 |
| `APP01` | hôte | 172.16.1.34 |
| `DB01` | hôte | 172.16.1.66 |
| `DC01` | hôte | 172.16.1.18 |
| `BASTION01` | hôte | 172.16.1.19 |

![Alias](../../evidence/redacted/phase1/03-alias.png)

La capture a été prise avant la création de `RESEAUX_PRIVES` et `PORTS_WEB`.

## 7. Règles du pare-feu

Trois règles flottantes, en IPv4, à l'entrée des interfaces :

| Règle | Zones | Protocole | Source | Destination | Port |
|---|---|---|---|---|---|
| DNS interne | les 9 | TCP/UDP | `NETS_LAB` | Ce pare-feu | 53 |
| Heure NTP | les 9 | UDP | `NETS_LAB` | Ce pare-feu | 123 |
| Mises a jour serveurs | DMZ, APP, DATA, SIEM, MGMT | TCP | `NETS_LAB` | **tout sauf** `RESEAUX_PRIVES` | `PORTS_WEB` |

Tout le reste est bloqué et journalisé par la règle automatique **Default deny / state violation rule**.

Les règles LAN d'origine restent en place : elles permettent l'administration depuis Windows.

![Règles](../../evidence/redacted/phase1/04-regles-flottantes.png)

## 8. Accès d'administration depuis Windows

Commande lancée dans une invite de commandes en administrateur :

```
route -p add 172.16.0.0 mask 255.255.0.0 192.168.56.2
```

Elle permet de joindre les machines du lab depuis Windows. **Cet accès est temporaire** : il sera limité au bastion en phase 2.

## 9. Client de test

`client01` est un clone lié de `tpl-debian`, avec une seule carte sur `lab-trunk`. Extrait de `/etc/network/interfaces` pour la zone USERS :

```
auto enp0s3
iface enp0s3 inet manual
auto enp0s3.10
iface enp0s3.10 inet dhcp
vlan-raw-device enp0s3
```

Pour changer de zone, le `10` est remplacé par `20`, `30` ou `40`, puis la machine est redémarrée. À la fin de la phase 1, `client01` est dans la zone IT.

Résultats : [T01](../07-tests/T01.md) et [T14](../07-tests/T14.md).

## 10. Écarts avec le guide

| Guide | Réalisé | Raison |
|---|---|---|
| 1024 Mo de mémoire | 2048 Mo | installation en erreur, manque de mémoire probable |
| 3 ou 4 règles par zone | 3 règles flottantes communes | même objectif, moins de règles à maintenir |
| Règle « Interzone refusé par défaut » | blocage par défaut d'OPNsense | déjà actif et journalisé |
| Mises à jour vers « any » | vers tout sauf les réseaux privés | empêche de joindre une autre zone par les ports 80 et 443 |
| Pare-feu > Paramètres > Avancé > Allow IPv6 | Interfaces > Paramètres > Turn off IPv6 | l'option n'existe plus dans cette version |

## 11. Problèmes rencontrés

| Problème | Solution |
|---|---|
| Erreur vers 80 % de l'installation (manque de mémoire probable) | mémoire à 4096 Mo pendant l'installation |
| « File exists » et « Device busy » en réinstallant | disque remplacé par un disque neuf (`fw01_1.vdi`) |
| La touche Impr. écran faisait disparaître l'installateur | elle change de console : Alt + F1 pour revenir |
| Plage FINANCE saisie avec les adresses de USERS | corrigée avant d'être appliquée |
| « L'inversion des destinations n'est autorisée que pour les cibles uniques » | garder seulement `RESEAUX_PRIVES` dans la destination |

## 12. Reste à faire

- [ ] Régler l'heure de `client01` : il interroge des serveurs sur Internet, ce qui est bloqué. Il doit interroger `fw01`.
- [ ] Ajouter une copie **expurgée** de la configuration dans `configs/sanitized/opnsense/`. Le fichier d'origine contient des secrets et ne doit jamais aller dans Git.
- [ ] Limiter l'accès d'administration du LAN (phase 2).
- [ ] Tester la restauration d'un instantané (T13).
- [ ] Réaliser la maquette Cisco (T08 et T09).
