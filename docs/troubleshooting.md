# Dépannage — problèmes fréquents avec BIND sur AlmaLinux / Rocky Linux

## `/etc/resolv.conf` revient à sa version d'origine après un redémarrage

**Symptôme** : tu as configuré `/etc/resolv.conf` manuellement, mais après un redémarrage (ou un simple `restart` de l'interface réseau), tes modifications ont disparu.

**Cause** : sur les distributions RHEL-like, NetworkManager régénère ce fichier automatiquement, en particulier avec une configuration DHCP.

**Solution** — deux options possibles :
- Verrouiller le fichier : `sudo chattr +i /etc/resolv.conf` (à déverrouiller avec `-i` si tu dois le modifier à nouveau)
- Désactiver la gestion DNS de NetworkManager en ajoutant `dns=none` sous `[main]` dans `/etc/NetworkManager/NetworkManager.conf`, puis `sudo systemctl restart NetworkManager`

## Le service `named` ne démarre pas ou refuse d'accéder aux fichiers de zone

**Symptôme** : `systemctl status named` affiche une erreur, ou les zones ne se chargent pas.

**Cause fréquente** : les fichiers `direct.db` et `inverse.db` appartiennent au groupe `root` au lieu du groupe `named`, empêchant le service d'y accéder.

**Diagnostic** :
```bash
ls -l /var/named/
```
Vérifie la colonne du groupe propriétaire des fichiers.

**Solution** :
```bash
chgrp named direct.db inverse.db
```

## Erreur de syntaxe dans la configuration

**Toujours valider la configuration avant de démarrer ou redémarrer le service** :
```bash
named-checkconf -z
```
Si une erreur apparaît, elle indique généralement le fichier et la ligne concernés — c'est le point de départ le plus rapide pour corriger.

## Le serveur DNS ne répond pas depuis le réseau local

**Causes possibles à vérifier dans l'ordre :**
1. Le service est-il bien actif ? `systemctl status named`
2. Le port DNS est-il autorisé dans le pare-feu ? `firewall-cmd --list-services` doit inclure `dns`
3. La section `allow-query` de `named.conf` autorise-t-elle bien ton sous-réseau (et pas seulement `localhost`) ?
4. As-tu bien redémarré le serveur après les modifications de configuration réseau ?

## Bonnes pratiques générales de dépannage BIND

- Toujours tester avec `dig` ou `nslookup` après chaque modification, plutôt qu'attendre la fin de toute la configuration.
- Garder une copie de sauvegarde de `named.conf` avant modification (`cp named.conf named.conf.bak`).
- Consulter les journaux du service en cas de doute : `journalctl -xeu named`.

---
*Si tu rencontres un problème qui n'est pas listé ici, ouvre une issue sur ce dépôt — ça permettra d'enrichir cette section pour la communauté.*
