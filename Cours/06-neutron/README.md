# Chapitre 6 — OpenStack Neutron : architecture, SDN et gestion du réseau cloud

> **Cours :** Infrastructures Cloud Natives · **Enseignante :** M. Ben Said · **Version :** 1.0 — Septembre 2026
> **Source :** `06-neutron_Openstack.pdf` · **TP associé :** [TP05](../../TP/lab05/README.md)

## Plan

1. [Introduction et concepts fondamentaux](#1-introduction-et-concepts-fondamentaux)
2. [Architecture interne et backends](#2-architecture-interne-et-backends)
3. [Fonctionnement : anatomie du lancement d'une instance](#3-fonctionnement--anatomie-du-lancement-dune-instance)
4. [Les objets réseau essentiels](#4-les-objets-réseau-essentiels)
5. [Groupes de sécurité](#5-groupes-de-sécurité)
6. [Conception de topologies](#6-conception-de-topologies)

---

## 1. Introduction et concepts fondamentaux

### Neutron : le service réseau d'OpenStack

![Neutron, le service réseau d'OpenStack](images/neutron-role.png)

- **Keystone** authentifie, **Nova** crée la VM, **Neutron** branche la VM au réseau (via un **port**).
- Neutron fournit, à la demande et par API : réseaux, sous-réseaux, DHCP, routeurs, IP flottantes, groupes de sécurité.

### Les 3 piliers du réseau cloud

1. **Isolation stricte** : deux projets peuvent utiliser le même sous-réseau (ex. `10.0.0.0/24`) sans jamais interférer : chaque réseau est isolé par encapsulation.
2. **Self-service** : l'utilisateur construit sa propre topologie **sans privilège administrateur**. Seul le réseau externe (`public`) est créé par l'administrateur.
3. **Programmabilité (Infrastructure as Code)** : tout ce qui se fait en un clic dans Horizon se scripte en CLI, s'appelle par API REST et s'automatise avec **OpenTofu** (successeur open source de Terraform).

---

## 2. Architecture interne et backends

### Le SDN : séparer le contrôle de la transmission

**SDN** (*Software-Defined Networking*) : dissocier la logique de **contrôle** du réseau de la **transmission** effective des paquets, afin de piloter le réseau par logiciel.

| Plan | Rôle | Composant responsable |
|---|---|---|
| **Management** — *demander* | Création et gestion des ressources réseau via l'API (Horizon / CLI) | **Neutron** — API REST |
| **Contrôle** — *organiser* | Traduction de la topologie logique en règles et configuration réseau | **OVN** |
| **Données** — *transmettre* | Application des règles et acheminement effectif des paquets entre les VM | **Open vSwitch (OVS)** — sur les nœuds |

### OVN : le contrôleur SDN

- **OVN** (*Open Virtual Network*) est un projet de la communauté Open vSwitch, **indépendant d'OpenStack**.
- Neutron lui demande des réseaux ; OVN décide comment les réaliser et programme Open vSwitch.
- OVN gère : réseaux isolés (Geneve), DHCP, routeurs et NAT, groupes de sécurité — **sans agent séparé**.

![OVN : le contrôleur SDN](images/ovn-controleur-sdn.png)

### Les trois plans dans l'architecture Neutron/OVN

![Les trois plans dans l'architecture Neutron/OVN](images/trois-plans.png)

- **Serveur de contrôle** : `neutron-server` (l'API Neutron et sa base de données) → `ovn-northd` (+ bases Northbound / Southbound).
- **Serveur de calcul** (sur chaque machine) : `ovn-controller` (reçoit les règles d'OVN) → **Open vSwitch** (transmet les paquets) → VM.

> **Note :** dans votre DevStack, tout tourne sur la même instance EC2 : elle joue à la fois le serveur de contrôle et le serveur de calcul.

### Le plugin ML2 : un Neutron, plusieurs technologies

![Plugin ML2](images/plugin-ml2.png)

| Type de driver | Question | Choix possibles | Votre DevStack |
|---|---|---|---|
| **Type drivers** | Comment séparer les réseaux ? | Flat, VLAN, VXLAN, Geneve | **Geneve** |
| **Mechanism drivers** | Qui fait le travail ? | OVN, Open vSwitch, Linux Bridge, drivers constructeurs | **OVN** |

Configuration de votre DevStack : **ML2 + OVN + Geneve**.

### L'overlay Geneve

Comment deux VM sur deux serveurs partagent le même réseau : Open vSwitch **emballe** le paquet (Geneve) côté serveur 1, le réseau physique transporte le paquet emballé (UDP / Geneve), et Open vSwitch le **déballe** côté serveur 2.

![Overlay Geneve](images/overlay-geneve.png)

> Le **VNI** (ex. 41) est le numéro du réseau : il isole les projets entre eux.

---

## 3. Fonctionnement : anatomie du lancement d'une instance

![Anatomie du lancement d'une instance (vue d'ensemble)](images/lancement-instance-schema.png)

![Anatomie du lancement d'une instance (7 étapes)](images/lancement-instance-etapes.png)

| # | Acteurs | Action |
|:-:|---|---|
| 1 | Utilisateur → Keystone | s'authentifie, obtient un jeton |
| 2 | Nova (scheduler) | choisit le nœud de calcul |
| 3 | Nova → Neutron | demande un port sur `net-dmz` |
| 4 | Neutron → OVN | attribue l'IP et la MAC du port |
| 5 | nova-compute → OVS | crée la VM et branche son interface |
| 6 | OVN → OVS | applique les règles réseau |
| 7 | VM ↔ OVN | requête DHCP : la VM reçoit son IP |

> L'IP est **choisie par Neutron à l'étape 4**, le DHCP la **communique à l'étape 7**.

---

## 4. Les objets réseau essentiels

### Six objets pour construire un réseau

| Objet Neutron | Équivalent physique |
|---|---|
| **Network** | un switch |
| **Subnet** | un plan d'adressage |
| **Port** | une prise du switch |
| **Router** | une box Internet |
| **Floating IP** | une adresse publique redirigée |
| **Security Group** | un pare-feu d'hôte (*stateful*) |

### Deux familles de réseaux

![Provider vs Tenant](images/provider-vs-tenant.png)

| | **Provider (externe)** | **Tenant (self-service)** |
|---|---|---|
| Géré par | uniquement l'administrateur | le projet lui-même, sans administrateur |
| Nature | relié directement au réseau physique réel | 100 % virtuel, isolé des autres projets (Geneve) |
| Adresses | source des IP flottantes (ex. `172.24.4.0/24`) | plages libres, même identiques à un autre projet |
| Exemples | DevStack : `public` | Lab : `net-dmz`, `net-private` |

**Même réseau → communication directe · Réseaux différents → via un routeur** (seul passage entre les deux familles).

### Anatomie d'un port

![Anatomie d'un port](images/anatomie-port.png)

Un port porte : une **adresse MAC**, une **IP fixe**, des **groupes de sécurité** et un **`device_owner`** (qui est branché ?).

| Valeur de `device_owner` | Branché sur |
|---|---|
| `compute:nova` | une VM |
| `network:router_interface` | un routeur (interne) |
| `network:router_gateway` | un routeur (passerelle) |
| `network:floatingip` | une IP flottante |
| `network:distributed` | les métadonnées |

> **Sur un réseau Neutron, rien ne se branche sans port.**

### Adressage et accès : sous-réseau et DHCP

![Sous-réseau et DHCP](images/sous-reseau-dhcp.png)

Exemple `subnet-front` — `10.10.10.0/24` :

| Plage | Rôle |
|---|---|
| `.0` | réseau |
| `.1` | passerelle (routeur) |
| `.2` → `.99` | adresses fixes (à la main) — ex. `10.10.10.10` : un serveur à IP fixe |
| `.100` → `.200` | **pool** : distribuées automatiquement |
| `.201` → `.254` | adresses fixes (à la main) |
| `.255` | diffusion |

Avec le DHCP activé, OVN répond à la VM avec son IP (déjà choisie par Neutron), la passerelle `.1` et le DNS `8.8.8.8`.
**On décrit le sous-réseau ; Neutron choisit les adresses ; le DHCP les transmet.**

### Adressage et accès : routeur

![Routeur](images/routeur.png)

- `router-lab05` relie `net-front` (`10.10.10.1`) et `net-private` (`10.20.20.1`) et les connecte au réseau `public` (`172.24.4.0/24`).
- **Routage** entre `net-front` ↔ `net-private`.
- **SNAT** : sortie autorisée, **aucune entrée** depuis l'extérieur.

> Le routeur relie les sous-réseaux et les fait sortir, mais personne ne peut entrer.

### Adressage et accès : IP flottante

![IP flottante](images/ip-flottante.png)

Chemin d'un paquet depuis l'hôte EC2 (`172.24.4.1`) :

1. vers `172.24.4.150` → le routeur traduit `172.24.4.150 → 10.10.10.123` (**DNAT 1:1**) ;
2. le **groupe de sécurité** `sg-front` laisse passer ou bloque ;
3. `vm-front` reçoit le paquet. Sa commande `ip a` ne montre que `10.10.10.123` : **la VM ne voit pas son IP flottante**.

> **L'IP flottante ouvre le chemin ; le groupe de sécurité décide si on passe.**
> Une IP flottante reste allouée au projet même si la VM est supprimée : il faut la **libérer**.

---

## 5. Groupes de sécurité

### Un pare-feu devant chaque port

![Groupe de sécurité](images/groupe-securite.png)

- **Liste blanche** : tout ce qui n'est pas explicitement autorisé est refusé (ex. SSH passe, MySQL est bloqué).
- **Stateful** (à état) : si le flux entrant est autorisé, le trafic de retour est automatiquement accepté.
- **Appliqué au port** : s'installe directement sur l'interface réseau (vNIC) de la VM et se modifie à chaud (sans redémarrage).

### Le groupe par défaut (`default`)

![Groupe default](images/groupe-default.png)

- **Communication interne libre** : toutes les VM du groupe `default` peuvent se parler.
- **Sortie autorisée** : les VM peuvent sortir vers Internet sans restriction.
- **Entrée bloquée par défaut** : impossible de joindre la VM depuis l'extérieur (même avec une IP flottante) sans règle explicite.

### Sécurité au moindre privilège : IP vs rôle

![remote-ip vs remote-group](images/remote-ip-vs-group.png)

| Option | Filtrage | Exemple |
|---|---|---|
| `--remote-ip` | par **adresse** : accès depuis une plage IP précise | ICMP autorisé pour tout le sous-réseau `10.10.10.0/24` |
| `--remote-group` | par **rôle** : accès uniquement aux membres d'un autre groupe | SSH réservé aux VM du groupe `sg-front` |

**Avantage — gestion dynamique :** une nouvelle VM dans `sg-front` hérite automatiquement des accès, sans modifier les règles de `vm-private`.

---

## 6. Conception de topologies

### Concevoir une topologie

![Trois topologies types](images/topologies.png)

| Topologie | Principe |
|---|---|
| **Bastion + réseau privé** | Un bastion avec IP flottante ; serveurs privés sans IP flottante, joints par rebond SSH |
| **Répartiteur seul exposé** | Un répartiteur de charge (IP flottante) devant Web 1 et Web 2 |
| **Trois tiers** | Web (IP flottante) → Application → Base de données |

Dans chaque cas, seule la machine exposée porte une IP flottante.

### Votre DevStack

![Votre DevStack](images/devstack.png)

L'instance EC2 héberge Keystone, Nova, Neutron, OVN. Depuis votre PC, vous joignez l'EC2 en SSH ; une **IP flottante** (`172.24.4.x`) n'est **pas joignable** directement depuis votre PC, seulement depuis l'hôte EC2 (`br-ex : 172.24.4.1`).

### La topologie du Lab 05

![Topologie du Lab 05](images/topologie-lab05.png)

| Élément | Détail |
|---|---|
| Réseau externe | `public` — `172.24.4.0/24`, source des IP flottantes |
| Routeur | `router-lab05` — routage + SNAT + IP flottantes |
| Réseau exposé | `net-front` / `subnet-front` — `10.10.10.0/24`, pool `.100 → .200` |
| Bastion | `vm-front` (CirrOS) + IP flottante, groupe `sg-front` : ICMP, SSH (22), HTTP (80) depuis `0.0.0.0/0` |
| Réseau privé | `net-private` / `subnet-private` — `10.20.20.0/24`, pool `.100 → .200` |
| Instance privée | `vm-private` — `10.20.20.10` (`port-private`), **aucune IP flottante** |
| Groupe `sg-private` | SSH depuis `sg-front` ; ICMP depuis `10.10.10.0/24` |
| Accès | SSH / ICMP **par rebond** via le bastion |
