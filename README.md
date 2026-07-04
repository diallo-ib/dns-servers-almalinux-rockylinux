# Installer et configurer un serveur DNS avec BIND sur AlmaLinux / Rocky Linux

Ce guide t'accompagne pas à pas pour installer, configurer et sécuriser un serveur DNS fonctionnel avec **BIND (named)** sur une distribution de la famille Red Hat — testé sur **Rocky Linux 10.1**, mais valable sans changement sur **AlmaLinux**, CentOS et Fedora (mêmes commandes `dnf`, mêmes fichiers de configuration).

## À qui s'adresse ce guide ?
À toute personne qui débute en administration système Linux et veut comprendre, en pratique, comment un serveur DNS fonctionne : étudiants, futurs sysadmins, ou toute personne préparant une certification réseau.

## Ce que tu vas apprendre
- Installer BIND et ses outils
- Configurer le nom d'hôte et la résolution locale
- Écrire un fichier `named.conf` fonctionnel
- Créer des zones DNS directes et inverses
- Diagnostiquer et corriger les erreurs de configuration courantes
- Ouvrir et sécuriser le service au niveau du pare-feu

## Prérequis
- Un serveur ou une VM sous Rocky Linux / AlmaLinux (9 ou 10)
- Un accès `sudo` ou root
- Des notions de base en ligne de commande Linux

## Sommaire de la documentation
1. [Installation](docs/installation.md) — mise à jour système et installation de BIND
2. [Configuration](docs/configuration.md) — nom d'hôte, `named.conf`, zones DNS, permissions, pare-feu
3. [Dépannage](docs/troubleshooting.md) — erreurs fréquentes et comment les résoudre

## Compatibilité
Ce guide fonctionne à l'identique sur AlmaLinux et Rocky Linux (toutes deux basées sur RHEL) : mêmes paquets, mêmes emplacements de fichiers, mêmes commandes `dnf`. Seule la bannière de connexion ou le numéro de version peut légèrement différer visuellement.

## Compétences couvertes
`DNS` `BIND` `AlmaLinux` `Rocky Linux` `RHEL` `Administration systèmes Linux` `Réseaux`

---
*Rédigé par Ibrahima Diallo — Administrateur Réseaux & Systèmes, Instructeur Cisco.*
