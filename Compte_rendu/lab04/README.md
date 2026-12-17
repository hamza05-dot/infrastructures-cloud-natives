# Compte rendu — TP04 : Services de stockage, OpenStack Cinder et Swift

> **Cours :** Infrastructures Cloud Natives · **Étudiant :** Hamza Arfaoui (ING-4 CIM C)

**Fichier complet avec captures :** [`cr-lab04-cim-j-c-arfaoui_hamza.pdf`](cr-lab04-cim-j-c-arfaoui_hamza.pdf) · **Énoncé :** [`TP/lab04`](../../TP/lab04/README.md)

---

## Partie 1 — Préparer l'environnement

Ajout des services Swift et `cinder-backup` à la fin de `local.conf`, puis réinstallation de DevStack (`./unstack.sh` puis `./stack.sh`) dans une session `tmux`.

**Vérifications :**

- `openstack service list` : `cinderv3` et `swift` sont enregistrés.
- `openstack volume service list` : `cinder-scheduler`, `cinder-volume` et `cinder-backup` à l'état `up`.
- `openstack object store account show` : le compte `AUTH_<id>` s'affiche avec 0 conteneur.

## Partie 2 — Concepts : stockage bloc et stockage objet

**Q2.1 — Bloc ou objet ?**

| Cas | Type | Justification |
|---|---|---|
| a) Fichiers de données PostgreSQL | Bloc | Modifications de petites parties des fichiers, faible latence |
| b) 50 000 photos d'utilisateurs | Objet | Fichiers entiers, très nombreux, accessibles par HTTP |
| c) Journaux archivés chaque nuit | Objet | Déposés une fois, relus rarement (archives) |
| d) Fichiers temporaires d'un serveur web | Bloc | Vrai système de fichiers, écritures fréquentes |

**Q2.2 —** Un **snapshot** est un état figé du volume qui partage les blocs inchangés et reste dans le même backend. Une **sauvegarde** est une copie complète exportée vers Swift. La sauvegarde protège contre une panne du serveur qui héberge les volumes, car elle est stockée en dehors.

**Q2.3 —** On ne peut pas renommer un objet Swift : il faut le copier sous le nouveau nom `rapport-final.pdf`, puis supprimer l'ancien `rapport.pdf`.

**Q2.4 —** Deux conteneurs `web-site` dans deux projets ne se gênent pas : chaque projet a son propre compte `AUTH_<id>`, les adresses sont différentes.

## Partie 3 — Publier les fichiers du site dans Swift

### 3.1 Préparer le site

Dossier `site` avec un `index.html` (nom et groupe), puis archive `site.tar.gz`.

### 3.2 Créer les conteneurs (Horizon → Object Store → Containers)

- `web-site` : Storage Policy `Policy-0`, accès **Public** ;
- `private` : accès **Not public**.

### 3.3 Téléverser des objets

- `web-site` : `site.tar.gz` + dossier `docs` contenant `index.html` ;
- `private` : `index.html`.

### 3.4 Accéder aux objets par HTTP

Test sur l'EC2 avec le Public URL du conteneur `web-site`.

**Q3.1 —** L'identifiant `AUTH_<id>` du lien public est l'ID du projet (Identity → Projects) : le compte Swift correspond au projet.

**Q3.2 —** `curl $URL/web-site` liste `site.tar.gz` et `docs/index.html`. Le nom complet `docs/index.html` confirme qu'il n'y a pas de vrais dossiers dans Swift : c'est un seul objet dont le nom contient un `/`.

**Q3.3 —** `site.tar.gz` → **200 OK** (conteneur public). `private/index.html` → **401 Unauthorized** (conteneur privé, jeton Keystone requis).

## Partie 4 — Créer l'instance web et son volume

### 4.1 Ajouter l'image Debian (admin, CLI)

Téléchargement de l'image Debian 12 sur l'EC2 et ajout à Glance en `public`.

### 4.2 Vérifier le réseau du projet

Réseau et sous-réseau du projet vérifiés (voir capture dans le PDF).

### 4.3 Groupe de sécurité `web-sg`

Trois règles, toutes en CIDR `0.0.0.0/0` : **SSH**, **HTTP** et **All ICMP**.

### 4.4 Paire de clés

```bash
ssh-keygen -t ed25519 -f ~/.ssh/lab04-key -N ""
cat ~/.ssh/lab04-key.pub
```

Import dans Project → Compute → Key Pairs → Import Public Key : nom `lab04-key`, type SSH Key.

---

## Parties restantes

- [ ] Partie 5 — Préparer le volume dans l'instance
- [ ] Partie 6 — Déployer le site depuis Swift
- [ ] Partie 7 — Prouver la persistance
- [ ] Partie 8 — Snapshot et sauvegarde
- [ ] Partie 9 — Nettoyage
