# Chapitre 7 — Kubernetes

> **Cours :** Infrastructures Cloud Natives · **Enseignante :** M. Ben Said
> **Source :** `07-Kubernetes.pdf` · **TP associés :** [TP07](../../TP/lab07/README.md), [TP08](../../TP/lab08/README.md), [TP09](../../TP/lab09/README.md)

## Plan

1. [Motivations](#1-motivations--pourquoi-)
2. [Introduction à Kubernetes](#2-introduction-à-kubernetes)
3. [Kubernetes : la couche Plateforme du cloud natif](#3-kubernetes--la-couche-plateforme-du-cloud-natif)
4. [Architecture](#4-architecture-kubernetes)
5. [Distributions : k3s](#5-distributions-kubernetes--k3s)
6. [Le réseau du cluster](#6-le-réseau-du-cluster)
7. [Terminologie : Pod, Deployment, Service](#7-terminologie-kubernetes)
8. [État désiré et réconciliation](#8-état-désiré-et-réconciliation)
9. [Déploiement des applications](#9-déploiement-des-applications)

---

## 1. Motivations : pourquoi ?

### Gestion des conteneurs en cluster

- Besoin de gérer et de configurer plusieurs conteneurs pour une application.
- Conteneurs concentrés sur un seul serveur : risque d'arrêt de l'application en cas de panne du serveur.
- **Solution :** déployer les conteneurs **en cluster** — plusieurs serveurs qui communiquent entre eux, un ensemble de machines configurées pour travailler ensemble et vues comme **un système unique**.

### Orchestration des conteneurs

- Appliquer des mises à jour **sans interruption** de l'application.
- Faire un **monitoring continu** et vérifier que les conteneurs sont fonctionnels.
- **Relancer** un conteneur en cas de problème ou d'échec.
- **Déployer rapidement** de nouveaux conteneurs en cas de besoin.

> **Orchestration de conteneurs** = l'automatisation d'une grande partie de l'effort opérationnel requis pour exécuter des services conteneurisés : déploiement, passage à l'échelle, mise en réseau, équilibrage de charge entre VM, etc.

---

## 2. Introduction à Kubernetes

<img src="images/logo-kubernetes.png" width="160" align="right">

- Plateforme pour **automatiser le déploiement, la mise à l'échelle et la gestion** des applications conteneurisées.
- Créé et utilisé par **Google** ; annoncé comme outil open source en **2014** ; première version **v1.0 : 21-07-2015**.
- Google s'associe à la Linux Foundation pour former la **CNCF** (*Cloud Native Computing Foundation*) et propose Kubernetes comme technologie de base.
- Exécute des conteneurs au format standard **OCI** (images Docker) via un environnement d'exécution : **containerd**, CRI-O.
- Disponible sur les plateformes cloud : GKE (Google), AKS (Azure), Amazon EKS, etc.

> **Notes :** le nom vient du grec ancien, signifiant *capitaine* ou *pilote*. **K8s** = « K » + 8 lettres (« ubernete ») + « s ».

### Objectif et fonctionnalités

L'objectif est d'automatiser le déploiement des applications conteneurisées dans un cluster. Kubernetes fournit pour cela : une **API REST**, une **CLI (`kubectl`)** et une **interface web graphique**.

- Provisionnement et déploiement des conteneurs
- Équilibrage de charge
- Passage à l'échelle (évolutivité)
- Augmentation de la disponibilité des services
- Allocation des ressources entre conteneurs
- Surveillance de l'état des conteneurs (*health checks*) et redémarrage

---

## 3. Kubernetes : la couche Plateforme du cloud natif

![Les couches du cloud natif](images/couches-cloud-natif.png)

| Couche | Rôle | Exemples |
|---|---|---|
| **Infrastructure (IaaS)** | Fournit des machines et des réseaux | OpenStack : Nova (VM), Neutron (réseaux, routeurs, IP flottantes), Glance (images) — provisionnement : CLI `openstack`, OpenTofu |
| **Plateforme (orchestration)** | Fournit un environnement d'exécution d'applications | Kubernetes transforme un ensemble de VM en **un seul système** : l'utilisateur ne choisit plus une machine, il **décrit l'application**, Kubernetes la place |
| **Applicative** | Les applications conteneurisées | Pods |

**Principe :** chaque couche s'appuie sur celle du dessous, **sans la remplacer**. Kubernetes ne crée pas de VM ; OpenStack ne gère pas de conteneurs.

> **Lab 07 :** on construit l'Infrastructure, puis on y installe la Plateforme.

---

## 4. Architecture Kubernetes

![Architecture d'un cluster Kubernetes](images/architecture-cluster.png)

Kubernetes est formé de deux composants essentiels :

- **Control plane** : héberge le contrôleur et le gestionnaire du système Kubernetes complet ;
- **Worker node(s)** : hébergent les applications déployées.

![Control plane et worker nodes](images/control-plane-et-workers.png)

### A. Control plane (anciennement « master node »)

Responsable des services qui gèrent les fonctionnalités d'orchestration.

| Composant | Rôle |
|---|---|
| **API Server** | *Front-end* du control plane : point d'accès (*entrypoint*) au cluster. Gère toutes les communications internes et externes entre composants |
| **etcd** | Stockage permanent de la configuration complète du cluster et de son état actuel (config, état des workers et de leurs conteneurs). Sa sauvegarde permet de restaurer le cluster. *k3s : SQLite par défaut à la place d'etcd (etcd pour la haute disponibilité)* |
| **Scheduler** | Planifie et organise les applications : affecte les charges de travail (conteneurs) selon la disponibilité des ressources des nœuds |
| **Controller manager** | Exécute les **contrôleurs**, qui ramènent sans cesse l'état réel vers l'état désiré (ex. le nombre de réplicas) |

### B. Worker node

Machines physiques ou virtuelles qui hébergent les instances des applications.

| Composant | Rôle |
|---|---|
| **Container runtime** | Gère les opérations sur les conteneurs dans un nœud : **containerd** (utilisé par k3s), CRI-O. Depuis Kubernetes 1.24 (2022), Docker n'est plus utilisé comme runtime ; les images construites avec Docker fonctionnent toujours |
| **Kubelet** | Agent qui maintient le nœud et communique avec le control plane via l'API Server. Envoie régulièrement l'état du nœud ; si ces messages cessent, le control plane marque le nœud **`NotReady`** |
| **Kube-proxy** | Gère le réseau des **Services** : redirige le trafic vers les bons pods, publication des ports. *(L'attribution des IP des pods est assurée par le plugin réseau, le CNI.)* |

### C. `kubectl`

- Outil CLI pour gérer le cluster : envoie des commandes à l'API Server du control plane.
- Utilise un fichier de configuration (**kubeconfig**) : adresse de l'API et certificats d'accès.

### Control plane vs data plane

![Control plane et data plane](images/control-plane-vs-data-plane.png)

- **Control plane :** en production, **3 nœuds (ou 5), toujours en nombre impair**. etcd garde une copie de l'état du cluster sur chaque nœud et ne valide une écriture que si une **majorité** de ses membres l'enregistre (**quorum**). Sans quorum, plus aucune modification n'est possible : 3 nœuds tolèrent 1 panne, 2 nœuds aucune.
- **Worker node(s) :** nécessitent des ressources de calcul importantes car les charges de travail (*workloads*) sont élevées.

*Dans la figure, « docker1 » désigne l'environnement d'exécution des conteneurs (aujourd'hui containerd).*

---

## 5. Distributions Kubernetes — k3s

### Plusieurs façons d'installer Kubernetes

- **kubeadm** : l'installation de référence, composant par composant.
- **Distributions légères** : k3s, k0s, MicroK8s.
- **Offres managées** : EKS (AWS), GKE (Google), AKS (Azure), Magnum (OpenStack).

### k3s

Distribution **légère et certifiée** (projet CNCF).

- Mêmes objets, même API, même `kubectl` que Kubernetes.
- **Un seul binaire**, installation en une commande, ≈ 512 Mo de RAM pour un worker.
- Inclus : containerd, **flannel** (réseau des pods), CoreDNS, metrics-server, **Traefik** (Ingress).
- Base de données : **SQLite** par défaut (etcd pour la haute disponibilité).
- **Vocabulaire :** `server` = control plane (peut aussi exécuter des pods) · `agent` = worker node.

![k3s server et agent](images/k3s-server-agent.png)

---

## 6. Le réseau du cluster

![Réseau du cluster — Lab 07](images/reseau-cluster-lab07.png)

**Trois réseaux distincts** dans un cluster :

| Réseau | Contenu | Fourni par | Lab 07 |
|---|---|---|---|
| **Nœuds** | IP des machines (VM) | l'infrastructure (Neutron) | `10.70.0.0/24` |
| **Pods** | chaque pod a sa propre IP | un plugin réseau (CNI) | `10.42.0.0/16` |
| **Services** | IP virtuelles stables devant un groupe de pods | kube-proxy | `10.43.0.0/16` |

- **Règle de base :** tout pod peut joindre tout autre pod, **quel que soit son nœud, sans NAT**.
- **Comment ?** Le plugin CNI crée un **tunnel** entre les nœuds : le paquet d'un pod est encapsulé dans un paquet entre les deux nœuds. Exemple : **flannel en mode VXLAN (8472/udp)**, inclus dans k3s.
- **Conséquence :** l'infrastructure (Neutron) ne voit que les IP des nœuds, **jamais celles des pods**.

---

## 7. Terminologie Kubernetes

### Pod

![Pods](images/pods.png)

- Plus petite **unité orchestrable** de Kubernetes.
- Exécute **une instance** d'une application : pour passer à l'échelle, on multiplie les pods (1 par instance).
- Peut regrouper plusieurs conteneurs, orchestrés sur un même hôte ; ils démarrent et s'arrêtent ensemble et **partagent la même adresse IP** et le même réseau.
- **Le plus fréquent : un pod = un seul conteneur.**

### Deployment

![Deployment, ReplicaSets, pods](images/deployment-replicasets.png)

- Le Deployment définit un **modèle (template)** pour la création des pods, dont le nombre de copies (réplicas).
- Il gère des **ReplicaSets** : un par version de l'application (V1, V2, V3 sur la figure).
- Le ReplicaSet maintient le nombre de pods voulu : si un pod s'arrête, il en **recrée** un.

### Service

- Les pods sont **éphémères** : supprimés, déplacés ou perdus avec leur nœud, ils sont remplacés par de nouveaux pods, avec une **nouvelle IP**.
- Solution : un **Service** associé aux pods, avec une adresse permanente.
- Un Service attribue une **IP stable** à un ensemble de pods (fixée à sa création) et les trouve grâce à des **labels** (sélecteur).
- Les cycles de vie des pods et du Service sont **indépendants**.

| Type de Service | Accès |
|---|---|
| **ClusterIP** (par défaut) | seulement à l'intérieur du cluster |
| **NodePort** | un port ouvert sur chaque nœud (30000-32767) |
| **LoadBalancer** | un répartiteur de charge externe (Octavia sur OpenStack) |

### Conteneur, Pod, Deployment, Service : qui fait quoi ?

![Conteneur, Pod, Deployment, Service](images/conteneur-pod-deployment-service.png)

| | Conteneur | Pod | Deployment | Service |
|---|---|---|---|---|
| **C'est quoi ?** | Un processus isolé lancé depuis une image | La plus petite unité déployable : 1 ou plusieurs conteneurs | Un contrôleur qui décrit l'état désiré des pods | Un point d'accès réseau stable vers un groupe de pods |
| **Exécute du code ?** | Oui | Oui, via ses conteneurs | Non | Non |
| **Adresse IP** | Partage l'IP de son pod | IP éphémère (`10.42.x`), donnée par le CNI | Aucune | IP virtuelle fixe (`10.43.x`) + nom DNS |
| **Durée de vie** | Celle de son pod | Courte : remplacé, jamais « réparé » | Jusqu'à sa suppression | Indépendante des pods |
| **Qui le crée ?** | Le kubelet (via containerd) | Le ReplicaSet du Deployment | Vous : `kubectl apply` | Vous : `kubectl apply` / `expose` |
| **Si on le supprime…** | Le kubelet le relance dans le pod | Un nouveau pod est recréé, avec une nouvelle IP | Ses pods sont supprimés aussi | Les pods tournent toujours, mais ne sont plus joignables via le Service |

> **À retenir :** le Deployment fait *vivre* les pods, le Service les rend *joignables*. Tous deux les retrouvent par le **même label** (`app=web`).

### Du YAML au cluster : le lien par les labels

**Deployment** — crée les pods :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3              # 3 pods
  selector:
    matchLabels:
      app: web             # pods gérés
  template:                # modèle du Pod
    metadata:
      labels:
        app: web           # étiquette du Pod
    spec:
      containers:          # les conteneurs
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

**Service** — rend les pods joignables :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web                # nom DNS : web
spec:
  type: ClusterIP
  selector:
    app: web               # pods ciblés
  ports:
    - port: 80             # port du Service
      targetPort: 80       # port du conteneur
```

**Le lien :** le `selector` du Service (`app: web`) correspond au label posé sur chaque Pod par le template du Deployment. Aucun nom de pod, aucune IP n'est écrit en dur.

```bash
kubectl apply -f web.yaml
kubectl get deploy,rs,pods,svc -o wide   # les 4 niveaux d'un coup
kubectl get endpoints web                # IP des pods derrière le Service
kubectl delete pod <un-pod>              # recréé avec une nouvelle IP ; l'IP du Service ne change pas
```

---

## 8. État désiré et réconciliation

- **Approche déclarative :** on ne dit pas à Kubernetes *quoi faire*, on lui décrit *ce qu'on veut obtenir*.
  - **État désiré** : « 3 réplicas de l'application, version 6.6.0 », décrit dans un manifest YAML et envoyé avec `kubectl apply`.
  - **État réel** : ce qui tourne effectivement dans le cluster.
- **Boucle de réconciliation :** les contrôleurs (dans le controller manager) comparent sans cesse les deux états et corrigent l'écart : **Observer → Comparer → Agir → recommencer**.

Ce que cette boucle permet (**Lab 08**) :

| Capacité | Comment |
|---|---|
| **Auto-réparation** | un pod disparaît → le contrôleur en recrée un |
| **Mise à l'échelle** | on change le nombre de réplicas → le contrôleur ajoute ou retire des pods |
| **Mise à jour sans coupure** | on change la version → les pods sont remplacés un par un |

> **Limite :** Kubernetes réconcilie les **pods, pas les VM**. S'il manque de capacité, les pods restent `Pending` : c'est à la **couche Infrastructure** d'ajouter des nœuds.

---

## 9. Déploiement des applications

Pour exécuter une application sur Kubernetes :

1. **Préparer** les images nécessaires ;
2. **Pousser** les images vers un dépôt d'images (*registry*) ;
3. **Envoyer** un descripteur de l'application à l'API Server via `kubectl`.

Le **descripteur d'application** contient : les images, les interactions entre conteneurs, les conteneurs qui doivent s'exécuter sur le même nœud, le nombre de copies de chaque image, etc.

Fonctionnement :

- l'**API Server** traite le descripteur ;
- le **Scheduler** planifie et répartit les groupes de conteneurs (pods) sur les workers disponibles, selon les ressources nécessaires et disponibles ;
- le **Kubelet** de chaque worker demande au container runtime (ex. containerd) de télécharger les images depuis le dépôt et de les exécuter.

![Déploiement d'une application](images/deploiement-application.png)

**Exemple :** un descripteur liste quatre conteneurs groupés en trois pods — les deux premiers pods contiennent chacun un seul conteneur ; le troisième contient deux conteneurs qui doivent s'exécuter sur le même nœud. Le descripteur fournit en plus le nombre de réplicas de chaque pod.

*Source des figures : Marko Luksa, Kubernetes in Action, Manning, 2018 — « Docker » = container runtime (aujourd'hui containerd) ; « master » = control plane.*
