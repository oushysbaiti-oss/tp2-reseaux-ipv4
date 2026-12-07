# TP2 — Configuration d’un réseau d’entreprise en IPv4

## Contenu

- `tp2.pkt` : maquette Packet Tracer avec deux LAN, deux routeurs, DHCP, routage statique, Telnet et SSH.
- Ce rapport récapitule le plan d’adressage, les tests et les réponses aux questions de validation.

## Topologie et adressage

| Équipement | Interface | Adresse IPv4 | Rôle |
|---|---|---|---|
| R1 | G0/0 | 192.168.1.1/24 | Passerelle LAN 1 |
| R1 | G0/1 | 2.2.2.1/30 | WAN vers R2 |
| SW1 | VLAN 1 | 192.168.1.2/24 | Gestion |
| PC1 | FastEthernet0 | 192.168.1.10/24 (DHCP) | Client LAN 1 |
| R2 | G0/0 | 2.2.2.2/30 | WAN vers R1 |
| R2 | G0/1 | 192.168.2.1/24 | Passerelle LAN 2 |
| SW2 | VLAN 1 | 192.168.2.2/24 | Gestion |
| PC2 | FastEthernet0 | 192.168.2.10/24 (DHCP) | Client LAN 2 |

Les interfaces de R2 correspondent au câblage réalisé dans Packet Tracer : G0/0 est reliée à R1 et G0/1 à SW2.

| Réseau | Adresse réseau | Premier hôte | Dernier hôte | Broadcast |
|---|---|---|---|---|
| LAN 1 | 192.168.1.0/24 | 192.168.1.1 | 192.168.1.254 | 192.168.1.255 |
| LAN 2 | 192.168.2.0/24 | 192.168.2.1 | 192.168.2.254 | 192.168.2.255 |
| WAN | 2.2.2.0/30 | 2.2.2.1 | 2.2.2.2 | 2.2.2.3 |

## Réponses de validation

### Capacité des sous-réseaux

Un `/24` laisse 8 bits pour les hôtes : 2^8 = 256 adresses, dont 254 utilisables après exclusion de l’adresse réseau et du broadcast. En découpant un `/24` en `/26`, on obtient 4 sous-réseaux de 64 adresses chacun, soit 62 hôtes utilisables par sous-réseau.

### Adresse IP de gestion du switch et passerelle

L’adresse IP sur l’interface virtuelle VLAN 1 permet d’administrer le switch à distance et de le tester par ping. La passerelle par défaut permet à ce trafic de gestion de joindre des réseaux distants. Commande : `ip default-gateway 192.168.1.1` sur SW1 et `ip default-gateway 192.168.2.1` sur SW2.

### DHCP

DHCP attribue automatiquement l’adresse IP, le masque, la passerelle et le serveur DNS aux PC. `ip dhcp excluded-address` réserve les adresses d’infrastructure (.1 à .9). `ip dhcp pool` crée le pool, `network` définit le sous-réseau, `default-router` indique la passerelle, et `dns-server` indique le DNS (8.8.8.8).

### Routage statique

Chaque routeur doit connaître le LAN distant. R1 utilise une route vers `192.168.2.0/24` via `2.2.2.2`. R2 utilise une route vers `192.168.1.0/24` via `2.2.2.1`.

### Telnet et SSH

Telnet utilise TCP/23 et transmet les données sans chiffrement ; dans une capture réseau réelle, les identifiants et le contenu peuvent être lisibles. SSH utilise TCP/22 et chiffre les échanges, de sorte que le contenu applicatif n’est pas lisible.

### Traceroute

De PC1 vers PC2, le chemin passe par R1 (`192.168.1.1`), puis R2 sur le WAN (`2.2.2.2`), avant d’atteindre PC2 (`192.168.2.10`). Dans l’autre sens, il passe par R2 (`192.168.2.1`), puis R1 (`2.2.2.1`), avant d’atteindre PC1 (`192.168.1.10`).

## Résultats vérifiés

- PC1 a obtenu `192.168.1.10` par DHCP ; PC2 a obtenu `192.168.2.10` par DHCP.
- Les pings entre les PC ont réussi dans les deux sens, sans perte dans les tests finaux.
- Le traceroute a montré les deux routeurs et le chemin attendu.
- L’accès Telnet aux switches et SSH aux routeurs a fonctionné.
- Dans la simulation Packet Tracer, l’Echo Request est de type ICMP 8 et l’Echo Reply de type ICMP 0.

> Note : l’observation des paquets a été faite avec le mode Simulation de Packet Tracer. Ce n’est pas une capture réalisée avec Wireshark sur une interface réelle.

## Preuves à joindre

Ajoutez au dépôt des captures d’écran des baux DHCP, des pings et traceroutes, des connexions Telnet/SSH et des détails ICMP dans Packet Tracer.
=======
