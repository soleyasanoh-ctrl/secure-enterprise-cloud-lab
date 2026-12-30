# Phase 1A : gabarit Debian

**Statut : terminé.** Instantané `base-propre` pris le 30/12/2026.

## But

Installer Debian une seule fois, proprement, puis cloner cette machine pour créer chaque serveur et chaque client.

## Configuration

| Élément | Valeur |
|---|---|
| Nom, domaine | `tpl-debian`, `seclab.lan` |
| Système | Debian 13.8.0, sans interface graphique |
| Ressources | 1 processeur, 1024 Mo pendant l'installation puis 512 Mo, disque VDI dynamique de 20 Go |
| Réseau | NAT, port Windows 2222 redirigé vers le port 22 |
| Carte réseau | `enp0s3` |
| Comptes | `root` désactivé, compte `labadmin` avec `sudo` |

## Étapes

1. Création de la VM et installation en mode texte, avec le serveur SSH.
2. Mise à jour du système.
3. Installation des outils : `vlan`, `curl`, `wget`, `nmap`, `tcpdump`, `netcat-openbsd`, `chrony`, `dnsutils`, `nftables`, `unattended-upgrades`, `ca-certificates`.
4. Chargement du module `8021q` au démarrage, nécessaire pour les VLAN.
5. Durcissement de SSH, dans `/etc/ssh/sshd_config.d/10-lab.conf` :

   ```
   PermitRootLogin no
   MaxAuthTries 3
   X11Forwarding no
   LoginGraceTime 30
   ```

6. Création de `/usr/local/sbin/prep-clone`, qui donne à chaque clone son nom, son identifiant machine et ses propres clés SSH.
7. Suppression des paquets de synthèse vocale, inutiles sur un serveur.
8. Arrêt, réduction à 512 Mo, instantané `base-propre`. Le gabarit n'est plus jamais redémarré.

## Utiliser le gabarit

1. VirtualBox : clic droit sur `base-propre`, **Cloner**, type **Clone lié**, nouvelles adresses MAC pour toutes les cartes.
2. Dans le clone : `sudo prep-clone NOM`, puis `sudo reboot`.

Cette procédure a fonctionné pour `client01`.

## Problèmes rencontrés

| Problème | Cause | Solution |
|---|---|---|
| L'installateur lisait l'écran à voix haute | synthèse vocale lancée quand le menu de démarrage attend trop longtemps | appuyer vite sur une flèche, puis supprimer les paquets ensuite |
| Les deux mots de passe ne correspondaient pas | faute de frappe | retaper lentement |
| La machine s'appelait `debian` | nom non saisi à l'installation | corrigé avec `hostnamectl` et `/etc/hosts` |
| Connexion SSH coupée | mise en veille du PC (cause probable) | éteindre les VM avant de laisser le PC |
| SSH fermé pendant la saisie du mot de passe | délai de 30 secondes dépassé (cause probable) | relancer la commande |

## À vérifier sur un clone

- [ ] `sudo sshd -T | grep -Ei 'permitrootlogin|maxauthtries'` affiche `no` et `3`.
- [ ] Le mot de passe de `labadmin` est fort et rangé dans KeePassXC.
- [ ] Les paquets de synthèse vocale sont absents.
