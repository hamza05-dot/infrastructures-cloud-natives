# Chapitre 1 — Fondations du cloud natif

> **Cours :** Infrastructures Cloud Natives · **Enseignante :** M. Ben Said · **Version :** 1.0 — Septembre 2026
> **Source :** `01-Fondations-ICN.pdf`

## Plan

1. [Évolution des architectures](#1-évolution-des-architectures)
2. [Limites des architectures traditionnelles](#2-limites-des-architectures-traditionnelles)
3. [Principes fondamentaux du cloud natif](#3-principes-fondamentaux-du-cloud-natif)
4. [Anatomie d'une infrastructure cloud native](#4-anatomie-dune-infrastructure-cloud-native)

---

## 1. Évolution des architectures

| Année | Étape | Logo | À retenir |
|:--:|---|:--:|---|
| 2000 | **Serveurs non virtualisés** — Sun Microsystems | <img src="images/logo-sun.png" width="110"> | Ère du serveur physique dédié (*bare metal*). Couplage fort : 1 serveur = 1 OS = 1 application. Rigidité matérielle, déploiement manuel lent, forte sous-utilisation du CPU / de la RAM. |
| 2001 | **Virtualisation** — VMware ESX | <img src="images/logo-vmware.png" width="110"> | Hyperviseurs de type 1 (*bare-metal*) sur serveurs x86. Consolidation matérielle : l'application est découplée du matériel. Réduction des coûts d'acquisition (CAPEX). |
| 2006 | **IaaS** — AWS | <img src="images/logo-aws.png" width="90"> | Naissance de l'*Infrastructure as a Service*. L'infrastructure devient programmable via des API REST. Le provisionnement passe de plusieurs semaines à quelques minutes. |
| 2009 | **PaaS** — Heroku | <img src="images/logo-heroku.png" width="110"> | Abstraction totale de l'OS pour le développeur. Formalisation des **12-Factor Apps** (2011) : indépendance des configurations, *statelessness*, gestion explicite des dépendances — fondation conceptuelle du cloud natif. |
| 2010 | **OpenStack** (IaaS open source) | <img src="images/logo-openstack.png" width="90"> | Cloud privé dans son propre datacenter : programmabilité par API, self-service et provisionnement rapide, sous son propre contrôle. |
| 2011 | **Cloud Foundry** (PaaS open source) | <img src="images/logo-cloudfoundry.png" width="130"> | PaaS multi-cloud pour éviter le **vendor lock-in** : déployable sur AWS, OpenStack ou un datacenter privé, sans changer sa façon de déployer. |
| 2013 | **Docker** | <img src="images/logo-docker.png" width="80"> | Démocratisation des conteneurs Linux (LXC, cgroups, namespaces). Normalisation du format d'empaquetage applicatif. |
| 2015 | **CNCF** | <img src="images/logo-cncf-kubernetes.png" width="110"> | Création de la *Cloud Native Computing Foundation* (Linux Foundation) ; Google donne **Kubernetes 1.0** comme projet fondateur. Naissance de l'écosystème cloud natif (Kubernetes, Prometheus, Envoy), centré sur la résilience et l'extensibilité. |

![Chronologie de l'évolution des architectures (2000 → 2015)](images/chronologie-complete.png)

---

## 2. Limites des architectures traditionnelles

### Côté infrastructure (bare metal / VM)

- **Provisionnement lent** : des semaines pour obtenir un serveur, des minutes pour démarrer une VM.
- **Sous-utilisation** : serveurs dimensionnés pour le pic de charge, donc ressources gaspillées.
- **Serveurs uniques et configurés à la main** : difficiles à reproduire, **dérive de configuration** (*configuration drift*).
- **Gestion des pannes manuelle** : intervention humaine nécessaire pour détecter et réparer.

### Côté application (monolithe)

- **Déploiement tout-ou-rien** : un changement mineur oblige à redéployer toute l'application.
- **Scalabilité grossière** : on duplique tout le monolithe, pas seulement le module sous tension.
- **Rayon d'impact étendu** : une défaillance locale peut arrêter tout le système.
- **Équipes couplées** : même code pour tous, d'où des conflits et des cycles de livraison longs.
- **Pile technologique figée** : un seul langage, un seul framework, migration coûteuse.

![Monolithe vs microservices](images/monolithe-vs-microservices.png)

> **Besoin :** des applications élastiques, résilientes et livrées fréquemment. C'est la promesse du cloud natif.

### Vers le cloud natif

| Axe | Architecture traditionnelle (2000-2005) | Architecture cloud (2006-2012) | Architecture cloud native (2015+) |
|---|---|---|---|
| **Brique de base** | Serveur physique (*bare metal*) | Machine virtuelle (VM) | Conteneur / microservice |
| **Poids & démarrage** | Lourdeur extrême / minutes | Moyen / 1 à 3 minutes | Ultra-léger / quelques secondes |
| **Gestion des pannes** | Intervention manuelle | Redémarrage automatique des VM | *Auto-healing* |
| **Gouvernance** | Constructeurs matériels (Sun, IBM) | Géants du cloud (AWS) | Écosystème open source (CNCF) |

---

## 3. Principes fondamentaux du cloud natif

### Définition (CNCF v1.0)

Les technologies nativement cloud permettent de construire et d'exploiter des applications **élastiques** dans des environnements modernes et dynamiques (clouds publics, privés ou hybrides). Conteneurs, maillage de services, microservices, infrastructures immuables et API déclaratives illustrent cette approche.

Ces techniques permettent des systèmes **faiblement couplés**, résistants, pilotables et observables. Combinées à une automatisation robuste, elles permettent de procéder à des modifications impactantes, fréquemment et de façon prévisible, avec un minimum de travail.

### Propriétés clés d'une application cloud native

- **Scalabilité horizontale & élasticité** : ajustement automatique du nombre d'instances selon la charge.
- **Haute disponibilité & résilience** : tolérance aux pannes et auto-guérison (*self-healing*).
- **Automatisation & reproductibilité** : déploiements fiables, traçables et sans intervention manuelle.

### Les 4 piliers

![Les 4 piliers des architectures cloud natives](images/4-piliers.png)

#### A. Microservices & découplage fort

- **Principe** : l'application est découpée en petits services autonomes, chacun avec une seule responsabilité métier.
- **Communication** : uniquement via des API réseau légères (REST, gRPC) ou de la messagerie asynchrone (Kafka, RabbitMQ).
- **Avantages** : polyglottisme (un langage ou un stockage différent par service) et périmètre de panne (*blast radius*) strictement limité.

#### B. Conteneurisation & standardisation

- **Principe** : virtualisation au niveau de l'OS. Un conteneur est un ensemble de processus isolés qui partagent le noyau de l'hôte, grâce à deux mécanismes du noyau Linux : les **namespaces** (isolation) et les **cgroups** (limitation des ressources).
- **Standardisation** : l'application et ses dépendances sont empaquetées dans une image portable au format **OCI** (*Open Container Initiative*, 2015), exécutable de la même façon sur tout hôte compatible.
- **Avantages** : empreinte légère (pas d'OS invité), démarrage en moins d'une seconde à quelques secondes, forte densité sur un même hôte.

![Machines virtuelles vs conteneurs](images/vm-vs-conteneurs.png)

#### C. Infrastructure immuable & management déclaratif

- **Infrastructure immuable** : on ne modifie jamais un conteneur en production via SSH. Si un changement est requis, on détruit l'ancien conteneur et on déploie une nouvelle version complète.
- **Approche déclarative (vs impérative)** : l'ingénieur ne décrit pas *comment* faire, mais définit l'**état désiré** (*desired state*) dans des fichiers YAML ou JSON. L'orchestrateur (ex. Kubernetes) l'atteint et le maintient.

#### D. Automatisation intégrale (CI/CD & GitOps)

- **Principe** : toutes les étapes, du test du code au provisionnement de l'infrastructure, sont automatisées.
- **GitOps** : le dépôt Git devient la **source unique de vérité** (*single source of truth*).
  - un dépôt Git ne contient que des fichiers de configuration déclaratifs ;
  - toute modification d'infrastructure ou d'application passe par une demande de fusion (*Pull Request*) ;
  - un agent (Argo CD, Flux) synchronise automatiquement le cluster à partir du dépôt.

---

## 4. Anatomie d'une infrastructure cloud native

![Pile architecturale cloud native : le modèle en couches](images/pile-en-couches.png)

| # | Couche | Rôle |
|:-:|---|---|
| 1 | **Infrastructure & provisioning** | Fournit et provisionne les ressources de calcul, réseau et stockage |
| 2 | **Plateforme & orchestration** | Exécute et orchestre les conteneurs |
| 3 | **Exploitation & observabilité** | Livre, sécurise et surveille les applications et l'infrastructure |
| 4 | **Applicative & développement** | Contient les applications et expose les services |

### Couche 1 — Infrastructure & provisioning

**Rôle :** fournir les ressources brutes de calcul (*compute*), de stockage (*storage*) et de connectivité (*networking*).

- **Matériel / hyperviseurs** : serveurs bare metal, instances AWS EC2, hyperviseurs KVM.
- **Plateformes IaaS** : OpenStack, AWS.
- **OS d'hôte** optimisés pour les conteneurs : Flatcar, Bottlerocket, Talos.
- **Infrastructure en code** : OpenTofu, Terraform.

### Couche 2 — Plateforme & orchestration

**Rôle :** gérer le cycle de vie des conteneurs, planifier leur placement et abstraire les ressources réseau et stockage.

- **Container runtime** : outil bas niveau qui exécute les conteneurs (containerd, CRI-O).
- **Orchestrateur** : planifie, surveille et fait évoluer les conteneurs (Kubernetes, K3s).
- **Réseau (CNI)** : connectivité IP entre conteneurs (Cilium, Calico).
- **Stockage persistant (CSI)** : volumes attachés dynamiquement (Rook/Ceph, Longhorn).

### Couche 3 — Exploitation & observabilité

**Rôle :** livrer le code en continu, sécuriser la chaîne logicielle et donner une visibilité en temps réel sur le système.

- **Registres d'images** : stockage, versionnement et analyse des images (Harbor, Docker Hub, Amazon ECR).
- **Livraison continue / GitOps** : un agent compare en permanence l'état du cluster au dépôt Git et le corrige (Argo CD, Flux).
- **Sécurité** : analyse des vulnérabilités (Trivy), politiques de conformité (Kyverno, OPA Gatekeeper), détection d'intrusion à l'exécution (Falco).
- **Observabilité** : métriques (Prometheus), logs (Fluent Bit, Loki), traces distribuées (Jaeger), visualisation (Grafana).

### Couche 4 — Applicative & développement

**Rôle :** définir, déployer et exposer les applications, et sécuriser la communication entre services.

- **Point d'entrée du trafic externe** (*Ingress / Gateway API*) : routage HTTP/HTTPS vers les services (Traefik, Envoy Gateway).
- **API Gateway** : gestion des API exposées — authentification, limitation de débit (Kong).
- **Service mesh** : gestion et chiffrement (mTLS) du trafic interne entre microservices (Istio, Linkerd).
- **Applications** : microservices métiers et services d'appui (bases de données, files de messages, caches).

### Implémentations

| Technologie | Rôle principal |
|---|---|
| **AWS** | Modèle cloud public managé (EC2, EKS, S3, IAM) |
| **OpenStack** | Infrastructure cloud privé IaaS open source (Nova, Neutron, Cinder) |
| **Kubernetes** | Standard d'orchestration de conteneurs |
| **OpenShift** | Plateforme d'entreprise clé en main basée sur Kubernetes (Red Hat) |
