# IPsec Site-to-Site VPN Lab (pfSense)

![pfSense](https://img.shields.io/badge/Firewall-pfSense%202.6.0-2b3d9c)
![IPsec](https://img.shields.io/badge/VPN-IPsec%20IKEv2-2e7d32)
![ESP](https://img.shields.io/badge/ESP-Tunnel%20mode-1565c0)
![Linux](https://img.shields.io/badge/Linux-Debian%2013-A81D33?logo=debian&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-7.2.6-183A61?logo=virtualbox&logoColor=white)
![tcpdump](https://img.shields.io/badge/Analyse-tcpdump-555555)
![License](https://img.shields.io/badge/License-MIT-yellow)

Tunnel VPN IPsec **site à site** entre deux pare-feux pfSense, authentifié par clé partagée (PSK), avec **IKEv2** et **ESP en mode tunnel**. Le projet est réalisé dans une maquette VirtualBox (4 VM), avec la documentation de chaque choix technique et des tests qui **prouvent** que le trafic est chiffré et que le VPN est la seule voie entre les deux sites.

> Projet réalisé dans le cadre de la formation **B2 Cybersécurité (ECE Paris, 2026/2027)**.

---

## Sommaire

1. [Objectif](#objectif)
2. [Ce que ce projet démontre](#ce-que-ce-projet-démontre)
3. [Architecture](#architecture)
4. [Paramètres de sécurité](#paramètres-de-sécurité)
5. [Mise en œuvre](#mise-en-œuvre)
6. [Règles de pare-feu](#règles-de-pare-feu)
7. [Tests de validation](#tests-de-validation)
8. [Problèmes rencontrés](#problèmes-rencontrés)
9. [Ce que j'ai appris](#ce-que-jai-appris)
10. [Limites et pistes d'amélioration](#limites-et-pistes-damélioration)
11. [Reproduire le labo](#reproduire-le-labo)
12. [Structure du dépôt](#structure-du-dépôt)

---

## Objectif

Relier deux réseaux privés à travers un réseau non fiable (ici simulé par `192.2.0.0/24`) sans que personne sur le chemin puisse lire, modifier ou rejouer les paquets. Les postes (PC1 et PC2) ne savent pas qu'un VPN existe : ce sont les deux pare-feux qui chiffrent et déchiffrent.

```
PC1 ── LAN A ── PFA ═══ tunnel IPsec (ESP) ═══ PFB ── LAN B ── PC2
   172.16.1.0/24     192.2.0.1  ⇄  192.2.0.2     172.16.2.0/24
```

## Ce que ce projet démontre

| Compétence | Où le voir |
|---|---|
| Conception d'un plan d'adressage sans chevauchement | [Architecture](#architecture) |
| Configuration de pare-feux **pfSense** (console et interface web) | [Mise en œuvre](#mise-en-œuvre) |
| Mise en place d'un VPN **IPsec IKEv2 / ESP / mode tunnel** | [Paramètres de sécurité](#paramètres-de-sécurité) |
| Compréhension de la **SPD** et de la **SAD** | [Tests de validation](#tests-de-validation) |
| Filtrage minimal : seul l'IPsec du pair est accepté | [Règles de pare-feu](#règles-de-pare-feu) |
| Preuve par l'analyse de trafic (**tcpdump**) | [Tests de validation](#tests-de-validation) |
| Diagnostic méthodique de pannes réseau et pare-feu | [Problèmes rencontrés](#problèmes-rencontrés) |
| Documentation reproductible | ce dépôt et [`docs/`](docs) |

---

## Architecture

![Schéma de la maquette](screenshots/01_schema_maquette.png)

### Plan d'adressage

| Machine | Interface | Réseau | Adresse |
|---|---|---|---|
| PC1 | `enp0s3` (LAN_A) | 172.16.1.0/24 | 172.16.1.10, passerelle 172.16.1.1 |
| PC2 | `enp0s3` (LAN_B) | 172.16.2.0/24 | 172.16.2.10, passerelle 172.16.2.1 |
| PFA | `em2` (WAN, PFA_PFB) | 192.2.0.0/24 | **192.2.0.1** (extrémité du tunnel) |
| PFA | `em3` (LAN, LAN_A) | 172.16.1.0/24 | 172.16.1.1 |
| PFB | `em2` (WAN, PFA_PFB) | 192.2.0.0/24 | **192.2.0.2** (extrémité du tunnel) |
| PFB | `em3` (LAN, LAN_B) | 172.16.2.0/24 | 172.16.2.1 |
| Toutes | Host-Only | 192.168.56.0/24 | Administration depuis l'hôte (PFA .2, PFB .3, PC1 .11, PC2 .12) |

### Cartes VirtualBox

| VM | Carte 1 | Carte 2 | Carte 3 | Carte 4 |
|---|---|---|---|---|
| PFA | NAT (non utilisée) | Host-Only | Réseau interne `PFA_PFB` | Réseau interne `LAN_A` |
| PFB | NAT (non utilisée) | Host-Only | Réseau interne `PFA_PFB` | Réseau interne `LAN_B` |
| PC1 | Réseau interne `LAN_A` | Host-Only | n/a | n/a |
| PC2 | Réseau interne `LAN_B` | Host-Only | n/a | n/a |

Toutes les cartes sont en *Intel PRO/1000 MT Desktop*.

### Versions

| Élément | Version |
|---|---|
| VirtualBox | 7.2.6 r172322 |
| pfSense CE | 2.6.0-RELEASE (amd64), FreeBSD 12.3-STABLE |
| Debian (PC1, PC2, sans interface graphique) | 13.8 « trixie », noyau 6.12.121 |
| iperf3 | 3.18 |
| tcpdump | 4.99.5 |

![Interfaces de PFA](screenshots/02_pfa_interfaces.png)

![Interfaces de PFB](screenshots/03_pfb_interfaces.png)

---

## Paramètres de sécurité

Les deux pare-feux doivent avoir **exactement** les mêmes paramètres, sinon la négociation échoue.

| Paramètre | Phase 1 (IKE SA) | Phase 2 (Child SA, ESP) |
|---|---|---|
| Version | IKEv2 | IKEv2 |
| Authentification | PSK (Mutual PSK), identifiants = adresses IP | hérite de la Phase 1 |
| Chiffrement | AES-256 | AES-256 |
| Intégrité | SHA-256 | SHA-256 |
| Groupe Diffie-Hellman | 14 (2048 bits) | 14 (PFS) |
| Durée de vie | 28 800 s | 3 600 s |
| Protocole / mode | n/a | ESP, mode tunnel IPv4 |
| Réseaux protégés | n/a | 172.16.1.0/24 ⇄ 172.16.2.0/24 |

**Pourquoi ces choix :**

- **IKEv2** : plus simple et plus robuste qu'IKEv1 (pas de *main/aggressive mode*).
- **AES-256 + SHA-256** : standards actuels ; MD5, SHA-1 et 3DES sont déconseillés. AES-CBC avec HMAC-SHA-256 a été gardé pour séparer clairement chiffrement et intégrité ; **AES-GCM** serait une alternative plus moderne.
- **DH 14 et PFS** : les clés sont créées par échange Diffie-Hellman. Si la PSK fuitait plus tard, les anciennes sessions resteraient indéchiffrables.
- **Durées différentes** : la Phase 1 est lourde à renégocier (longue), la Phase 2 protège les données (plus courte, donc moins de trafic par clé).

![Phase 1 sur PFA (PSK masquée)](screenshots/06_phase1_pfa_psk_masquee.png)

![Tunnels sur PFA](screenshots/07_tunnels_phase1_phase2.png)

![Phase 2 : ESP, AES 256, SHA256](screenshots/08_phase2_esp_aes256_sha256.png)

![Phase 2 : réseaux](screenshots/09_phase2_reseaux.png)

> La PSK de ce dépôt n'est **jamais** publiée. Dans vos propres labos, utilisez une valeur longue et aléatoire : `<VOTRE_PSK_LONGUE_ET_ALEATOIRE>`.

---

## Mise en œuvre

### 1. Réseau de base (avant tout VPN)

Console pfSense, menus `1` (Assign Interfaces) puis `2` (Set interface IP) :

| | PFA | PFB |
|---|---|---|
| WAN | `em2` : 192.2.0.1/24 | `em2` : 192.2.0.2/24 |
| LAN | `em3` : 172.16.1.1/24 | `em3` : 172.16.2.1/24 |
| OPT1 (admin) | `em1` : 192.168.56.2/24 | `em1` : 192.168.56.3/24 |

Postes Debian, `/etc/network/interfaces` (exemple PC1) :

```
auto enp0s3
iface enp0s3 inet static
    address 172.16.1.10/24
    gateway 172.16.1.1

auto enp0s8
iface enp0s8 inet static
    address 192.168.56.11/24
```

Pour valider le réseau de base, j'ai créé **temporairement** des routes statiques et une règle WAN ouverte, puis testé `ping 172.16.2.10` depuis PC1 (TTL 62 : deux routeurs traversés). Ces éléments sont supprimés avant d'activer la protection.

![PC1 : adresse, route, ping de la passerelle](screenshots/04_pc1_ip_ping_passerelle.png)

![Ping PC1 vers PC2 sans VPN](screenshots/05_ping_sans_vpn.png)

### 2. Tunnel IPsec

Sur chaque pare-feu : **VPN > IPsec > Tunnels** → *Add P1* (Phase 1), puis *Add P2* (Phase 2), puis **Apply Changes**. Seules les valeurs suivantes changent :

| | PFA | PFB |
|---|---|---|
| Remote Gateway | 192.2.0.2 | 192.2.0.1 |
| Local Network (P2) | 172.16.1.0/24 | 172.16.2.0/24 |
| Remote Network (P2) | 172.16.2.0/24 | 172.16.1.0/24 |

La Phase 1 s'établit seule ; la Phase 2 se monte au premier trafic ou avec *Connect P1 and P2s*.

![Tunnel établi](screenshots/10_status_ipsec_etabli.png)

---

## Règles de pare-feu

Le but : **n'accepter de forwarder un paquet entre les deux réseaux que s'il est protégé par IPsec.**

**Interface WAN** (sur chaque pare-feu, source = l'autre pare-feu uniquement) :

| Règle | Protocole | Port |
|---|---|---|
| IKE | UDP | 500 (ISAKMP) |
| NAT-T | UDP | 4500 |
| ESP | ESP (protocole 50) | n/a |

**Onglet IPsec** : une seule règle *Pass* entre les deux LAN, qui reprend exactement les sélecteurs de la SPD.

**Supprimés** : la règle WAN « Pass tout » et les routes statiques de test.

![Règles WAN de PFB](screenshots/11_regles_wan_pfb.png)

![Règle IPsec sur PFA](screenshots/12_regles_ipsec_pfa.png)

![Routes statiques vides](screenshots/13_routes_statiques_vides.png)

> **Précision honnête :** je n'ai pas ajouté de règle de blocage explicite sur le LAN. Le trafic en clair est bloqué par l'absence de route et par le filtrage du WAN, ce que prouve le test d'arrêt du VPN ci-dessous.

---

## Tests de validation

| Critère | Test | Résultat |
|---|---|---|
| Plusieurs protocoles | `ping`, `nc -zv`, `iperf3`, `traceroute` | ✅ |
| Autre direction | `ping` et `iperf3` de PC2 vers PC1 | ✅ |
| Dans le VPN, pas en direct | `tcpdump` sur le WAN de PFA | ✅ uniquement de l'ESP |
| Stoppé quand le VPN est coupé | Désactivation du tunnel puis `ping` | ✅ 100 % de perte, puis rétabli |

### SAD et SPD

La **SPD** décide *quoi* protéger, la **SAD** contient *comment* (SPI, algorithmes, clés). Ici : une politique et une SA **par sens**.

![SAD : deux SA ESP](screenshots/15_sad.png)

![SPD : deux politiques en mode tunnel](screenshots/16_spd.png)

![Compteurs après un ping de 5 paquets](screenshots/14_ping_vpn_compteurs.png)

### Plusieurs protocoles, dans les deux sens

```bash
# PC2 (serveurs d'écoute)
nc -lk 8080 &
iperf3 -s &

# PC1
traceroute -n 172.16.2.10
nc -zv 172.16.2.10 8080
iperf3 -c 172.16.2.10 -t 5

# PC2
ping -c 3 172.16.1.10
iperf3 -c 172.16.1.10 -t 5
```

![Tests de PC1 vers PC2](screenshots/17_tests_pc1_vers_pc2.png)

![Tests de PC2 vers PC1](screenshots/18_tests_pc2_vers_pc1.png)

### Preuve du chiffrement

Capture sur le lien entre les pare-feux (shell de PFA), pendant un `ping` de PC1 vers PC2 :

```bash
tcpdump -ni em2
```

On ne voit que des paquets **ESP** (SPI et numéro de séquence) entre `192.2.0.1` et `192.2.0.2`, **aucun ICMP en clair**. Côté LAN, le même trafic est lisible :

```bash
tcpdump -ni enp0s3 icmp   # sur PC1
```

![tcpdump sur le WAN de PFA : ESP uniquement](screenshots/19_tcpdump_esp_pfa.png)

![tcpdump côté LAN : ICMP en clair](screenshots/20_tcpdump_clair_pc1.png)

### Arrêt du VPN

Phase 1 désactivée (*VPN > IPsec > Tunnels > Disable*, puis *Apply Changes*) : `ping` à 100 % de perte. Réactivation puis *Connect P1 and P2s* : le ping repasse. Le VPN est donc la seule voie entre les deux sites.

![IPsec désactivé](screenshots/21_vpn_coupe.png)

![Ping en échec sans VPN](screenshots/22_ping_echec_vpn_coupe.png)

![Ping rétabli](screenshots/23_ping_vpn_retabli.png)

---

## Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| `Destination Host Unreachable` vers la passerelle | Pare-feux éteints ; la carte Host-Only prenait des adresses `169.254.x.x` faute de DHCP | Allumer les pare-feux ; adresses statiques sur la carte Host-Only |
| Interface web pfSense inaccessible (timeout) | Une interface optionnelle sans règle bloque tout | `pfctl -d` en dépannage, puis règle *Pass* sur OPT1 |
| Impossible de taper `-` dans la console | Clavier QWERTY de la VM, clavier AZERTY réel | Utiliser la touche à droite du `0` |
| « Access Denied, temporarily locked out » | Plusieurs mots de passe erronés | Attendre l'expiration du blocage |
| Règle ou route sans effet | Oubli de **Apply Changes** | Appliquer après chaque modification |
| Phase 1 *Established*, SA enfant *0 Connected* | La Phase 2 ne se monte qu'au premier trafic | *Connect P1 and P2s* ou un `ping` |
| Port 500 introuvable dans la liste | pfSense l'appelle *ISAKMP (500)* | Choisir *(other)* et saisir 500 |
| `nc -zv` : *Connection refused* | `nc -l` s'arrête après une connexion | Utiliser `nc -lk 8080 &` |

---

## Ce que j'ai appris

- La **SPD** et la **SAD** ne sont pas des notions abstraites : on les voit côte à côte dans pfSense, une politique et une SA par sens.
- Un tunnel peut être **Established** en Phase 1 sans que la Phase 2 soit montée.
- La preuve la plus convaincante d'un VPN n'est pas le ping qui passe, mais le **ping qui échoue quand on coupe le tunnel**, et le `tcpdump` qui ne montre que de l'ESP.
- La plupart de mes blocages venaient du **filtrage** et de l'administration, pas d'IPsec lui-même.
- Un tunnel exige des paramètres **strictement identiques** des deux côtés.
- Documenter au fur et à mesure (captures, erreurs, commandes) fait gagner énormément de temps pour rédiger et reproduire.

---

## Limites et pistes d'amélioration

- La **PSK** est pratique pour un labo, mais fragile : des **certificats** (PKI) seraient préférables en production.
- Passer à **AES-GCM** et à un groupe DH plus moderne (19, 20).
- Aucune redondance : un seul tunnel, un seul lien.
- Limiter l'accès d'administration (OPT1) à l'adresse du poste d'administration.
- Le débit mesuré est faible (environ 3 Mbit/s), mais je n'ai **pas** comparé à un débit sans VPN : je ne peux donc pas l'attribuer au seul chiffrement.
- Pistes suivantes : IPsec avec certificats, supervision des logs IPsec, tunnel de secours, comparaison avec WireGuard.

---

## Reproduire le labo

**Prérequis :** VirtualBox, l'ISO de pfSense CE 2.6.0, l'ISO de Debian 13 (netinst), environ 4 Go de RAM libres.

1. Créer 4 VM (PC1, PC2, PFA, PFB) avec les cartes du [tableau](#cartes-virtualbox).
2. Installer pfSense sur PFA, puis cloner pour PFB. Installer Debian sans interface graphique sur PC1, puis cloner pour PC2 (renommer le clone avec `hostnamectl set-hostname pc2`).
3. Configurer les interfaces et adresses ([Mise en œuvre](#1-réseau-de-base-avant-tout-vpn)).
4. Vérifier `ping` PC1 → PC2 **avant** IPsec.
5. Créer les Phases 1 et 2 sur les deux pare-feux, avec la même PSK.
6. Remplacer les règles temporaires par les règles strictes ([Règles de pare-feu](#règles-de-pare-feu)).
7. Lancer les [tests de validation](#tests-de-validation).

---

## Sécurité du dépôt

Aucun secret n'est publié : la PSK est masquée sur la capture de la Phase 1 et le fichier `.gitignore` exclut les fichiers de clés, mots de passe, captures réseau et images de VM. Il s'agit d'un **labo isolé** : les adresses `172.16.x.x`, `192.2.0.x` et `192.168.56.x` sont privées ou d'exemple.

---

## Structure du dépôt

```
ipsec-site-to-site-vpn-pfsense/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── Rapport_Projet_VPN_IPsec.pdf   # compte rendu détaillé (32 pages)
└── screenshots/                        # captures numérotées (01 à 23)
```

---

## Auteur

**Hamza El Aouad**, étudiant en B2 Cybersécurité, ECE Paris.
Je recherche une alternance en cybersécurité et réseaux.
GitHub : [@hamzaelaouad24-cmd](https://github.com/hamzaelaouad24-cmd)

## Licence

Ce projet est distribué sous licence **MIT**. Voir le fichier [LICENSE](LICENSE).
