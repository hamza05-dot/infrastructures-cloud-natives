# Lab 04 — Services de stockage : OpenStack Cinder et Swift

**Compte rendu** — Hamza Arfaoui, ING-4 CIM-J (classe C)

## Partie 1 — Préparer l'environnement

J'ai ajouté les services Swift et cinder-backup à la fin de `local.conf`, puis j'ai réinstallé DevStack avec `./unstack.sh` et `./stack.sh` dans une session `tmux`.

![Partie 1 — Préparer l'environnement (1)](images/lab04-01.png)

**Vérifier**

![Partie 1 — Préparer l'environnement (2)](images/lab04-02.png)

- `openstack service list` : les services `cinderv3` et `swift` sont bien enregistrés.

- `openstack volume service list` : `cinder-scheduler`, `cinder-volume` et `cinder-backup` sont à l'état `up`.

- `openstack object store account show` : le compte `AUTH_<id>` s'affiche avec 0 conteneur.

## Partie 2 — Concepts : stockage bloc et stockage objet

**Q2.1** — Bloc ou objet ?

a) Fichiers de données d'une base PostgreSQL : **bloc**, car la base modifie de petites parties des fichiers et a besoin d'une faible latence.

b) 50 000 photos des utilisateurs : **objet**, ce sont des fichiers entiers, très nombreux, accessibles par HTTP.

c) Journaux archivés chaque nuit : **objet**, on les dépose une fois et on les relit rarement (archives).

d) Fichiers temporaires d'un serveur web : **bloc**, il faut un vrai système de fichiers où on écrit et modifie souvent.

**Q2.2** — Un snapshot est un état figé du volume qui partage les blocs inchangés et reste dans le même backend. Une sauvegarde est une copie complète exportée vers Swift. La **sauvegarde** protège contre une panne du serveur qui héberge les volumes, car elle est stockée en dehors.

**Q2.3** — On ne peut pas renommer un objet Swift. Il faut le copier sous le nouveau nom `rapport-final.pdf`, puis supprimer l'ancien `rapport.pdf`.

**Q2.4** — Les deux conteneurs `web-site` ne se gênent pas : chaque projet a son propre compte `AUTH_<id>`, donc les adresses sont différentes et les conteneurs sont indépendants.

## Partie 3 — Publier les fichiers du site dans Swift

### 3.1 Préparer le site (sur mon PC)

J'ai créé un dossier `site` avec un fichier `index.html` contenant mon nom et mon groupe, puis l'archive :

![3.1 Préparer le site (sur mon PC) (1)](images/lab04-03.png)

### 3.2 Créer un conteneur public

Dans Horizon (Project → Object Store → Containers), j'ai créé :

- `web-site` avec Storage Policy `Policy-0` et accès **Public** ;

- `private` avec accès **Not public**.

![3.2 Créer un conteneur public (1)](images/lab04-04.png)

### 3.3 Téléverser des objets

- Dans `web-site` : envoi de `site.tar.gz`, puis création du dossier `docs` avec un `index.html` dedans.

- Dans `private` : envoi de `index.html`.

![3.3 Téléverser des objets (1)](images/lab04-05.png)

![3.3 Téléverser des objets (2)](images/lab04-06.png)

### 3.4 Accéder aux objets par HTTP

J'ai copié le Public URL du conteneur `web-site`, puis testé sur l'EC2 :

![3.4 Accéder aux objets par HTTP (1)](images/lab04-07.png)

![3.4 Accéder aux objets par HTTP (2)](images/lab04-08.png)

**Q3.1** — L'identifiant `AUTH_<id>` du lien public est le même que l'ID de mon projet dans Identity → Projects. Le compte Swift correspond donc au projet.

**Q3.2** — `curl $URL/web-site` liste les objets du conteneur : `site.tar.gz` et `docs/index.html`. Le fichier du dossier `docs` apparaît avec le nom complet `docs/index.html`. Cela confirme qu'il n'y a pas de vrais dossiers dans Swift : c'est un seul objet dont le nom contient un `/`.

**Q3.3** — `site.tar.gz` renvoie **200 OK** (conteneur public, lisible par tous). `private/index.html` renvoie **401 Unauthorized** (conteneur privé, il faut un jeton Keystone).

## Partie 4 — Créer l'instance web et son volume

### 4.1 Ajouter l'image Debian (administrateur, en CLI)

Sur l'EC2, j'ai téléchargé l'image Debian 12 puis je l'ai ajoutée à Glance en public :

![4.1 Ajouter l'image Debian (administrateur, en CLI) (1)](images/lab04-09.png)

### 4.2 Vérifier le réseau du projet

![4.1 Ajouter l'image Debian (administrateur, en CLI) (2)](images/lab04-10.png)

### 4.3 Créer un groupe de sécurité pour le serveur web

J'ai créé le groupe `web-sg` (Project → Network → Security Groups) avec trois règles, toutes en CIDR `0.0.0.0/0` : **SSH**, **HTTP** et **All ICMP**.

![4.3 Créer un groupe de sécurité pour le serveur web (1)](images/lab04-11.png)

### 4.4 Créer la paire de clés

J'ai généré la clé sur l'EC2, puis importé sa partie publique dans OpenStack :

```bash
ssh-keygen -t ed25519 -f ~/.ssh/lab04-key -N ""
cat ~/.ssh/lab04-key.pub
```
Dans Project → Compute → Key Pairs → Import Public Key : nom `lab04-key`, type SSH Key, clé publique collée.

![4.4 Créer la paire de clés (1)](images/lab04-12.png)

![4.4 Créer la paire de clés (2)](images/lab04-13.png)
