# Chapitre 2 — Infrastructure IaaS et provisionnement avec OpenStack

> **Cours :** Infrastructures Cloud Natives · **Enseignante :** M. Ben Said · **Version :** 1.0 — Septembre 2026
> **Source :** `02-Intro_Openstack.pdf`

## Plan

1. [Le modèle IaaS et OpenStack](#1-le-modèle-iaas-et-openstack)
2. [Architecture OpenStack : vue d'ensemble](#2-architecture-openstack--vue-densemble)
3. [Les services fondamentaux](#3-les-services-fondamentaux)
4. [Provisionnement déclaratif (Infrastructure as Code)](#4-provisionnement-déclaratif-infrastructure-as-code)
5. [OpenStack dans l'écosystème cloud natif](#5-openstack-dans-lécosystème-cloud-natif)

---

## 1. Le modèle IaaS et OpenStack

### Le modèle IaaS

- Ressources virtualisées (calcul, stockage, réseau) fournies **en libre-service et à la demande**, via une API ou une interface web.
- Le **fournisseur** gère le matériel, le réseau physique et la virtualisation.
- L'**utilisateur** gère le système d'exploitation, les middlewares, les données et les applications.
- Facturation ou allocation à l'usage (*pay-as-you-go*).
- Exemples : AWS EC2, Azure VM, OpenStack (cloud privé).

### OpenStack, c'est quoi ?

- **Définition 1** — un système d'exploitation cloud qui contrôle de vastes pools de ressources de calcul, de stockage et de réseau à l'échelle d'un datacenter, géré et provisionné via des API, avec des mécanismes d'authentification communs *(openstack.org)*.
- **Définition 2** — un ensemble de logiciels open source permettant de déployer des infrastructures de cloud computing IaaS *(wikipedia.org)*.

En bref :

- plateforme de cloud computing libre et open source ;
- composée de projets interdépendants (calcul, stockage, réseau, authentification…) ;
- conçue à l'origine pour l'IaaS ; propose aujourd'hui aussi des services de « haut niveau » : **Heat** (orchestration), **Octavia** (équilibrage de charge), **Designate** (DNS), **Trove** (bases de données), **Magnum** (clusters Kubernetes).

### Un peu d'historique

| Date | Événement |
|---|---|
| 2005-2010 | Rackspace développe sa propre solution cloud et décide de la publier en open source |
| Mai 2010 | La NASA publie en open source sa plateforme Nebula |
| Juin 2010 | La NASA et Rackspace s'associent pour créer OpenStack |
| Octobre 2010 | Première version : « Austin » |
| Septembre 2012 | Lancement officiel de la Fondation OpenStack |
| 2021 | La fondation devient l'**OpenInfra Foundation** |
| 2025 | L'OpenInfra Foundation rejoint la **Linux Foundation**, qui héberge aussi la CNCF |

![Organisations qui utilisent OpenStack](images/utilisateurs-openstack.png)

---

## 2. Architecture OpenStack : vue d'ensemble

![Architecture OpenStack](images/architecture-openstack.png)

| Service | Rôle |
|---|---|
| **Horizon** | Tableau de bord web, appelle les API REST des autres services |
| **Keystone** | Identité : authentifie utilisateurs et services (jetons), catalogue des services |
| **Nova** | Calcul : cycle de vie des VM (KVM) |
| **Neutron** | Réseau : réseaux, routeurs, IP flottantes |
| **Glance** | Images : modèles de disques des VM |
| **Cinder** | Stockage bloc : volumes persistants |
| **Swift** | Stockage objet : fichiers, sauvegardes, archives |

---

## 3. Les services fondamentaux

### Gestion des identités : Keystone

- Authentifie les utilisateurs et les services, soit lui-même (base SQL), soit via un annuaire externe.
- Organise les accès autour de **cinq entités** : domaines, projets, utilisateurs, groupes et rôles.
- Après authentification, délivre un **jeton à durée limitée** et le **catalogue des services** (URL des endpoints).
- Le client joint ce jeton à chaque requête, dans l'en-tête `X-Auth-Token`.
- Chaque service vérifie ensuite, selon les rôles de l'utilisateur, s'il a le droit d'effectuer l'action.

> Détails : [Chapitre 3 — Keystone](../03-keystone/README.md)

### Service d'images : Glance

- Fournit les services d'images à OpenStack : des **images de disques durs** qui servent de modèles (*templates*) pour déployer de nouvelles VM.
- Formats courants : `qcow2`, `raw`, `iso`, `vmdk`.
- Exemples : Ubuntu Cloud, **CirrOS** (image minimale de test, souvent présente après une installation DevStack).

### Service de calcul : Nova

- Gère le cycle de vie des instances : créer (*spawning*), planifier (*scheduling*) et supprimer (*decommissioning*) les VM à la demande.
- Outils qui utilisent Nova : **Horizon** et le client **`openstack`** (CLI officielle qui regroupe les commandes de Nova et de la plupart des autres projets).

### Service réseau : Neutron

- Fournit la *Network-Connectivity-as-a-Service* aux autres services : réseaux, sous-réseaux, routeurs, ports, groupes de sécurité et IP flottantes.
- Représente les équipements réseau sous forme d'objets logiciels (réseau ≈ switch, sous-réseau ≈ plan d'adressage IP, routeur ≈ routeur), créés en libre-service par chaque projet via l'API.
- Permet de créer des topologies réseau virtuelles, pouvant inclure des services comme des pare-feux.

> Détails : [Chapitre 6 — Neutron](../06-neutron/README.md)

### Tableau de bord : Horizon

- Interface graphique web officielle d'OpenStack.
- Horizon ne fait qu'appeler les API REST des autres services : **tout ce qu'on fait dans Horizon peut se faire avec la CLI `openstack`**.

![Dashboard Horizon](images/horizon-dashboard.png)

### Services de stockage : Cinder et Swift

- **Cinder** : stockage en mode bloc, comparable à l'accès classique à un disque dur (≈ AWS **EBS**).
- **Swift** : stockage d'objets, accessibles via une API HTTP (≈ AWS **S3**). Il stocke des fichiers sous forme d'objets, pas comme un système de fichiers qu'on monte.
- Pour un vrai système de fichiers partagé entre plusieurs VM : service **Manila**.

| Critère | Cinder (bloc) | Swift (objet) |
|---|---|---|
| **Unité de stockage** | Volume (disque virtuel) | Objet (données + métadonnées + identifiant) |
| **Mode d'accès** | Attaché à une VM, monté comme un disque | API REST en HTTP/HTTPS |
| **Partage** | Une seule VM à la fois | Accessible par de nombreux clients simultanément |
| **Modification** | Partielle : on réécrit quelques blocs | L'objet est remplacé en entier |
| **Cohérence** | Forte : on lit toujours la dernière version | À terme : une lecture peut renvoyer une version ancienne |
| **Performances** | Faible latence, IOPS élevées | Latence plus élevée, débit important |
| **Scalabilité** | Taille choisie à la création, un seul site | Quasi illimitée, répartie sur plusieurs sites |
| **Cas d'usage** | Disque système d'une VM, bases de données | Médias, sauvegardes, archives, logs, images Glance |
| **Équivalent AWS** | EBS | S3 |

---

## 4. Provisionnement déclaratif (Infrastructure as Code)

### Les limites du provisionnement manuel

- **Non reproductible** : refaire la même infrastructure, c'est refaire chaque étape sans erreur.
- **Pas de traçabilité** : qui a créé cette ressource ? quand, et pourquoi ?
- **Dérive de configuration** : après des modifications manuelles successives, plus personne ne sait exactement ce qui est déployé.
- **Ne passe pas à l'échelle** : créer 30 environnements identiques à la main est irréaliste.

### Qu'est-ce que l'Infrastructure as Code ?

Décrire l'infrastructure dans des **fichiers texte** qu'un outil se charge d'appliquer. Ces fichiers se gèrent comme du code :

- versionnés dans Git (historique, retour en arrière) ;
- relus avant d'être appliqués ;
- réutilisables : le même fichier crée 1 ou 30 environnements identiques ;
- ils documentent l'infrastructure réellement déployée.

### Impératif vs déclaratif

**Impératif** — un script bash qui décrit *comment* faire, étape par étape :

```bash
openstack network create reseau-prive
openstack subnet create --network reseau-prive \
  --subnet-range 192.168.10.0/24 sous-reseau-prive
openstack router create routeur1
openstack router add subnet routeur1 sous-reseau-prive
```

**Déclaratif** — un fichier Terraform qui décrit *quoi* obtenir (l'état final souhaité) :

```hcl
resource "openstack_networking_network_v2" "prive" {
  name = "reseau-prive"
}

resource "openstack_networking_subnet_v2" "prive" {
  name       = "sous-reseau-prive"
  network_id = openstack_networking_network_v2.prive.id
  cidr       = "192.168.10.0/24"
}

resource "openstack_networking_router_v2" "r1" {
  name = "routeur1"
}

resource "openstack_networking_router_interface_v2" "r1_prive" {
  router_id = openstack_networking_router_v2.r1.id
  subnet_id = openstack_networking_subnet_v2.prive.id
}
```

### Les outils pour OpenStack

| Outil | Nature | Langage | Particularité |
|---|---|---|---|
| **Heat** | Service OpenStack natif | YAML (templates HOT) | Intégré à OpenStack, mais ne pilote qu'OpenStack |
| **Terraform / OpenTofu** | Outil externe | HCL | Multi-cloud : le même outil pilote OpenStack, AWS, Azure |
| **Ansible** | Outil externe | YAML (playbooks) | Conçu pour configurer les VM après leur création |

### Le même réseau avec Heat

```yaml
heat_template_version: 2021-04-16
resources:
  prive:
    type: OS::Neutron::Net
    properties:
      name: reseau-prive
  sous_reseau:
    type: OS::Neutron::Subnet
    properties:
      name: sous-reseau-prive
      network: { get_resource: prive }
      cidr: 192.168.10.0/24
  r1:
    type: OS::Neutron::Router
    properties:
      name: routeur1
  r1_interface:
    type: OS::Neutron::RouterInterface
```

### Le cycle de travail avec Terraform / OpenTofu

```hcl
# Quel provider utiliser (téléchargé par init)
terraform {
  required_providers {
    openstack = {
      source = "terraform-provider-openstack/openstack"
    }
  }
}

# Comment se connecter : profil "devstack" du fichier clouds.yaml
provider "openstack" {
  cloud = "devstack"
}
```

---

## 5. OpenStack dans l'écosystème cloud natif

### OpenStack et Kubernetes : concurrents ou complémentaires ?

Ils ne travaillent pas au même niveau :

- **OpenStack** gère l'**infrastructure** : VM, réseaux, volumes ;
- **Kubernetes** gère les **applications** : conteneurs, déploiement, mise à l'échelle.

Ils s'empilent naturellement : `matériel → OpenStack → VM → Kubernetes → conteneurs`. Ils sont **complémentaires**.

### Kubernetes sur OpenStack

- **Magnum** : crée des clusters Kubernetes à la demande, en libre-service, comme on crée une VM.
- **Cloud Provider OpenStack** : permet à Kubernetes d'utiliser directement les services OpenStack :
  - un volume persistant Kubernetes devient un **volume Cinder** (pilote Cinder CSI) ;
  - un Service Kubernetes de type `LoadBalancer` devient un **équilibreur Octavia** ;
  - les utilisateurs Kubernetes peuvent s'authentifier via **Keystone**.

### OpenStack sur Kubernetes

Le sens inverse : les services OpenStack eux-mêmes sont déployés sous forme de conteneurs.

- **Kolla / Kolla-Ansible** : chaque service OpenStack dans un conteneur.
- **OpenStack-Helm** : OpenStack déployé et géré par Kubernetes.
- **Bénéfices** : mises à jour plus simples, redémarrage automatique en cas de panne, mise à l'échelle des services. OpenStack devient lui-même une application cloud native.

### Une même famille

- Depuis 2025, l'OpenInfra Foundation (OpenStack) et la CNCF (Kubernetes) font partie de la Linux Foundation.
- **Ironic**, le service OpenStack de gestion des serveurs physiques, sert aussi à installer des clusters Kubernetes directement sur du matériel, sans VM.
- OpenStack connaît un regain d'intérêt depuis le rachat de VMware par Broadcom (2023) et ses hausses de prix : beaucoup d'entreprises cherchent une alternative libre pour leur cloud privé.
