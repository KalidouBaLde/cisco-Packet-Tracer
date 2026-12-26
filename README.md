# Projet Réseau NETCORP - Cisco Packet Tracer

Conception et configuration d'un réseau d'entreprise organisé et sécurisé : séparation des services par VLAN, adressage VLSM, routage inter-VLAN, DHCP, DNS et accès Internet via NAT/PAT.

## Objectifs du Projet

- Séparer les services et les serveurs en 4 VLAN
- Faire communiquer les VLAN avec le Router-on-a-Stick
- Attribuer automatiquement les adresses IP via DHCP
- Résoudre les noms internes via un serveur DNS
- Donner accès à l'extérieur (Internet simulé) via route par défaut et NAT/PAT
- Diagnostiquer et réparer une panne DNS

## Architecture

La maquette comprend un switch 2960 (SW-CORE), deux routeurs 2911 (R-ENTREPRISE et R-FAI), deux serveurs (SRV et WEB-EXTERNE) et six PC.

PC Direction / IT / RH
        |
   [ SW-CORE ]
        | Trunk 802.1Q
[ R-ENTREPRISE ] ---- [ R-FAI ] ---- [ WEB-EXTERNE 8.8.8.8 ]
        |
     [ SRV DNS ]
  192.168.10.194

## Plan d'adressage VLSM

Bloc de départ : 192.168.10.0/24

| VLAN | Service | Réseau | Passerelle |
|---|---|---|---|
| 10 | DIRECTION | 192.168.10.0/26 | 192.168.10.1 |
| 20 | IT | 192.168.10.64/26 | 192.168.10.65 |
| 30 | RH | 192.168.10.128/26 | 192.168.10.129 |
| 99 | SERVEURS | 192.168.10.192/27 | 192.168.10.193 |

Liaison routeurs : 203.0.113.0/30
Serveur SRV : 192.168.10.194
Serveur externe : 8.8.8.8

## Technologies utilisées

- Cisco Packet Tracer
- Cisco IOS - Switch 2960 et Routeurs 2911
- VLSM - Plan d'adressage optimisé
- VLAN 802.1Q et Trunk
- Router-on-a-Stick - Routage inter-VLAN
- DHCP - Pools DIRECTION, IT, RH
- DNS - www.netcorp.local / srv.netcorp.local
- NAT/PAT et Route par défaut

## Configurations réalisées

- SW-CORE : Création des VLAN 10, 20, 30, 99, ports access et trunk G0/1
- R-ENTREPRISE : 4 sous-interfaces, DHCP, NAT inside/outside, route par défaut
- R-FAI : Simulation du fournisseur d'accès Internet
- SRV : Adresse fixe et enregistrements DNS de type A

## Tests et résultats

- Attribution DHCP validée sur tous les postes
- Ping inter-VLAN réussi
- Résolution DNS : www.netcorp.local -> 192.168.10.194
- Accès au site externe 8.8.8.8 via NAT/PAT validé

## Dépannage : la panne DNS

Panne provoquée : PC2 configuré avec un faux DNS 1.1.1.1, le nom www.netcorp.local devient introuvable.

Réparation : retour en DHCP + ipconfig /release et /renew. Le ping répond de nouveau.

## Compétences acquises

- Adressage IP et VLSM
- Configuration VLAN, Trunk et routage inter-VLAN Cisco
- Mise en place DHCP, DNS, NAT/PAT
- Dépannage réseau méthodique

## Rapport complet

Le compte rendu détaillé avec toutes les captures et configurations est disponible dans ce dépôt : `Compte_rendu_NETCORP.pdf`

## Auteur

**Kalidou BALDE**
Master 2 Cybersécurité - SWISS UMEF Dakar
2026 - 2027

## Démonstration vidéo

**[Regarder la présentation complète du projet NETCORP](https://drive.google.com/file/d/1XiW96A4wrili61nq4Mzq9XJgT30_T_ll/view?usp=sharing)**

Vidéo de présentation : architecture du réseau, plan d’adressage VLSM, puis tests du DHCP, du DNS, du routage inter-VLAN et de l’accès vers l’extérieur.
