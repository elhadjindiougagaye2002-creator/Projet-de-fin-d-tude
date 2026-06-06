Projet d'intégration – Aurora Technologies
Description

Ce projet consiste à concevoir et déployer une infrastructure réseau LAN/WAN sécurisée pour l'entreprise fictive Aurora Technologies, une PME spécialisée en solutions de connectivité et de services numériques.
L'objectif est de mettre en place un environnement hybride utilisant des technologies Microsoft et Linux afin d'assurer la gestion centralisée des utilisateurs, la sécurisation des accès, l'hébergement de services Web, l'accès distant par VPN ainsi que la surveillance des menaces internes.

Technologies utilisées
Windows Server 2022 (Active Directory, DNS, DHCP, GPO)
Windows 11 Pro
Ubuntu Server 22.04 / Debian 12
OpenVPN
nftables / iptables
Apache2 ou Nginx
OpenSSL (HTTPS)
OpenCanary (Honeypot)
Kali Linux
Microsoft Azure
VirtualBox / VMware
Architecture

L'infrastructure est divisée en trois zones réseau :

LAN (10.10.10.0/24) : réseau interne de l'entreprise
DMZ (10.10.20.0/24) : services publics exposés
VPN (10.10.30.0/24) : accès distant sécurisé
Serveurs principaux
HERMES : Contrôleur de domaine principal
FREYA : Contrôleur de domaine secondaire
THOR : Pare-feu central et serveur VPN
HEIMDALL : Serveur Web dans la DMZ
VALHALLA : Honeypot OpenCanary
LOKI : Poste d'administration réseau
SIGRID : Poste utilisateur du domaine
ODIN-AZURE : Machine virtuelle hébergée dans Microsoft Azure


Objectifs du projet
Déployer une infrastructure sécurisée basée sur Active Directory
Configurer un pare-feu centralisé et un accès VPN sécurisé
Héberger des services Web en DMZ
Mettre en œuvre des stratégies de sécurité via les GPO
Détecter les mouvements latéraux grâce à un honeypot
Intégrer un service Cloud Azure dans une architecture hybride
