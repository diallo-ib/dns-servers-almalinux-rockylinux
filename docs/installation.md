# Installation de BIND

> Distribution utilisée dans les captures : Rocky Linux 10.1. Toutes les commandes sont identiques sur AlmaLinux.

## 1. Mettre le système à jour

Avant toute installation, il est recommandé de partir d'un système à jour :

```bash
sudo dnf update
```

![Mise à jour du système avec dnf update](images/01-dnf-update.png)

## 2. Installer BIND et ses outils

BIND est disponible directement dans les dépôts officiels des distributions RHEL-like. On installe le paquet principal `bind`, ainsi que `bind-utils`, qui fournit des outils indispensables pour tester le DNS (`dig`, `nslookup`) :

```bash
sudo dnf install bind bind-utils -y
```

![Installation de bind et bind-utils](images/02-install-bind.png)

## 3. Vérifier l'installation

Une fois l'installation terminée, on peut confirmer que les paquets sont bien présents :

```bash
rpm -qa | grep bind
```

![Vérification des paquets installés](images/03-verif-paquets-bind.png)

## Étape suivante
Direction [configuration.md](configuration.md) pour paramétrer le nom d'hôte, `named.conf`, et créer les zones DNS.
