# Configuration du serveur DNS

## 1. Définir le nom d'hôte

Avant de configurer BIND, il est important que le serveur soit correctement identifié sur le réseau. Deux méthodes possibles, au choix :

**Méthode 1 — via le fichier `/etc/hostname`**

```bash
sudo vi /etc/hostname
```

![Édition du fichier hostname](images/04-edit-hostname-cmd.png)

Renseigne ou modifie le nom du serveur (ici, on utilise `server`) :

![Contenu du fichier hostname](images/05-hostname-content.png)

**Méthode 2 — directement en ligne de commande**

```bash
sudo hostnamectl set-hostname server
```

![Commande hostnamectl](images/06-hostnamectl-cmd.png)

Redémarre ensuite le serveur pour que le changement soit pris en compte :

```bash
sudo init 6
```

![Commande de redémarrage](images/07-reboot-cmd.png)

Le nouveau nom d'hôte doit maintenant s'afficher à la connexion :

![Nom d'hôte confirmé après redémarrage](images/08-hostname-confirme.png)

## 2. Configurer la résolution locale (`/etc/hosts`)

Repère d'abord l'adresse IP de ta machine :

```bash
ip a
```

![Résultat de la commande ip a](images/09-ip-a.png)

Ouvre ensuite le fichier `/etc/hosts` :

```bash
sudo vi /etc/hosts
```

![Édition du fichier hosts](images/10-edit-hosts-cmd.png)

Contenu avant modification :

![Fichier hosts avant modification](images/11-hosts-avant.png)

Ajoute l'adresse IP du serveur, son nom d'hôte et son nom de domaine :

![Fichier hosts après modification](images/12-hosts-apres.png)

## 3. Configurer `/etc/resolv.conf`

Ce fichier indique à ta machine quel serveur DNS interroger pour résoudre les noms. Ajoute l'adresse IP de ton serveur DNS et son nom de domaine (tu peux aussi y ajouter d'autres serveurs DNS, publics ou privés) :

![Contenu de resolv.conf](images/13-resolv-conf.png)

> **Point d'attention** : sur les distributions récentes de la famille Red Hat (AlmaLinux, Rocky Linux, CentOS), NetworkManager régénère automatiquement `/etc/resolv.conf` à chaque redémarrage de l'interface réseau — en particulier si l'interface utilise le DHCP. Pour rendre la configuration persistante, deux options :

**Option A — verrouiller le fichier**
```bash
sudo chattr +i /etc/resolv.conf   # verrouille le fichier
sudo chattr -i /etc/resolv.conf   # le déverrouille si besoin de le modifier à nouveau
```

**Option B — désactiver la gestion DNS de NetworkManager**
```bash
sudo vi /etc/NetworkManager/NetworkManager.conf
```

![Édition de NetworkManager.conf](images/14-edit-networkmanager-cmd.png)

Ajoute `dns=none` sous la section `[main]` :

![Ajout de dns=none](images/15-networkmanager-dns-none.png)

![Détail de la configuration NetworkManager](images/16-networkmanager-conf-detail.png)

Puis redémarre le service pour appliquer le changement :

```bash
sudo systemctl restart NetworkManager
```

![Redémarrage de NetworkManager](images/17-restart-networkmanager.png)

## 4. Configurer le fichier principal de BIND (`named.conf`)

Le fichier `/etc/named.conf` définit les paramètres généraux du serveur DNS :

```bash
sudo vi /etc/named.conf
```

![Édition de named.conf](images/18-edit-named-conf-cmd.png)

Dans la section **options**, modifie les lignes suivantes :

- `listen-on port 53` : remplace `127.0.0.1` par `any;`
- `listen-on-v6 port 53` : remplace `::1` par `any;`
- `allow-query` : remplace `localhost` par `any;`, ou de préférence par ton sous-réseau (ex. `10.152.2.0/24;`) pour restreindre l'accès au réseau local — c'est la solution la plus sûre.
- Tu peux ajouter des **forwarders** pour rediriger les requêtes DNS inconnues vers un autre serveur DNS.

![Section options de named.conf](images/19-named-conf-options.png)

Dans la section **zone**, ajoute tes zones DNS :

![Section zones de named.conf](images/20-named-conf-zones.png)

## 5. Créer les fichiers de zone (direct et inverse)

Il faut maintenant créer les fichiers contenant les enregistrements DNS du domaine : `direct.db` (résolution nom → IP) et `inverse.db` (résolution IP → nom).

Pour simplifier, on part du fichier modèle `named.localhost`, qu'on adapte à notre configuration. Passe en root et place-toi dans `/var/named/` :

```bash
su
cd /var/named/
ls
```

![Contenu du répertoire /var/named](images/21-cd-var-named.png)

Copie le modèle et ouvre le nouveau fichier :

```bash
cp named.localhost direct.db
vi direct.db
```

![Commande de copie et d'édition](images/22-cp-direct-db-cmd.png)

Contenu avant modification :

![Fichier direct.db avant modification](images/23-direct-db-avant.png)

Ce qu'il faut modifier :
- Remplace les deux `@` par `nom-du-serveur.le-domaine.` (ex. `server.home.sn.`)
- Remplace `rname.invalid.` par `root.home.sn.`
- N'oublie pas le point final après chaque nom complet
- **NS** : déclare un ou plusieurs serveurs DNS pour la redondance
- **A** : associe les noms de domaine aux adresses IPv4
- **CNAME** : crée un alias pointant vers un autre nom de domaine

![Fichier direct.db après modification](images/24-direct-db-apres.png)

Duplique ensuite le fichier pour créer la zone inverse :

```bash
cp direct.db inverse.db
```

![Commande de copie vers inverse.db](images/25-cp-inverse-db-cmd.png)

Contenu avant modification :

![Fichier inverse.db avant modification](images/26-inverse-db-avant.png)

Remplace `www` par le dernier octet de ton adresse IP, et remplace `CNAME` par `PTR` :

![Fichier inverse.db après modification](images/27-inverse-db-apres.png)

## 6. Vérifier la configuration

```bash
named-checkconf -z
```

Si tout est correct, la commande ne renvoie aucune erreur :

![Résultat de named-checkconf -z](images/28-named-checkconf-z.png)

## 7. Corriger les permissions

En listant le répertoire, on remarque parfois que certains fichiers appartiennent au groupe `root` plutôt qu'au groupe `named` :

```bash
ls -l
```

![Vérification des permissions](images/29-ls-l-permissions.png)

Corrige le groupe pour que le service `named` puisse accéder aux fichiers :

```bash
chgrp named direct.db inverse.db
```

![Correction du groupe avec chgrp](images/30-chgrp-named.png)

## 8. Autoriser le DNS dans le pare-feu

```bash
firewall-cmd --add-service=dns --zone=public --permanent
```

![Autorisation du service DNS dans firewalld](images/31-firewall-cmd-dns.png)

## 9. Démarrer et activer le service

```bash
systemctl enable --now named
systemctl status named
```

![Activation et statut du service named](images/32-systemctl-enable-status.png)

> **Important** : redémarre complètement le serveur avant de commencer tes tests de résolution DNS.

## Étape suivante
Si tu rencontres une erreur à l'une de ces étapes, consulte [troubleshooting.md](troubleshooting.md).
