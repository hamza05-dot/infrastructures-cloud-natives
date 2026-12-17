# Chapitre 3 — Keystone : identité et contrôle d'accès dans OpenStack

> **Cours :** Infrastructures Cloud Natives · **Enseignante :** M. Ben Said · **Version :** 1.0 — Septembre 2026
> **Source :** `03-Keystone_Openstack.pdf` · **TP associé :** [TP02](../../TP/lab02/README.md)

## Plan

1. [Le rôle de Keystone](#1-le-rôle-de-keystone)
2. [Le modèle d'identité](#2-le-modèle-didentité--domaines-projets-utilisateurs-groupes-rôles)
3. [Authentification et jetons](#3-authentification-et-jetons)
4. [Le catalogue des services](#4-le-catalogue-des-services)
5. [Autorisation : rôles et policies](#5-autorisation--rôles-et-policies)

---

## 1. Le rôle de Keystone

### Pourquoi un service d'identité centralisé ?

- OpenStack = une dizaine de services, chacun avec sa propre API REST.
- Sans service central, chaque service devrait gérer ses propres utilisateurs, mots de passe et droits.
- **Keystone centralise tout** : on s'authentifie une seule fois, et le jeton obtenu est accepté par tous les services.

### Keystone répond à quatre questions

![Keystone répond à quatre questions](images/quatre-questions.png)

| Question | Réponse de Keystone |
|---|---|
| **Qui êtes-vous ?** | Identités : utilisateurs et groupes |
| **Dans quels projets ?** | Ressources : domaine et projets |
| **Avec quels droits ?** | Assignation : quel rôle sur quel projet |
| **Où sont les services ?** | Catalogue : URL / endpoints de chaque service |

Le résultat remis au client : un **jeton + le catalogue**.

### Keystone sert aussi les services entre eux

- Chaque service (Nova, Neutron, Glance, Cinder) possède son propre **compte utilisateur**, rangé dans un projet spécial nommé `service`.
- Quand Nova reçoit une requête, il fait valider le jeton auprès de Keystone avant d'agir.
- Quand Nova a besoin de Neutron (créer le port réseau d'une VM), il s'adresse à lui avec un jeton, comme un utilisateur.
- Keystone est donc sollicité à chaque requête : **s'il tombe, plus rien ne fonctionne dans le cloud**.

### Comparaison avec AWS

| Keystone | AWS |
|---|---|
| Utilisateur, groupe | IAM User, IAM Group |
| Rôle + assignation | IAM Policy attachée |
| Jeton à durée limitée | Identifiants temporaires |
| Projet | Compte AWS (espace isolé de ressources) |
| Domaine | Organisation regroupant plusieurs comptes |
| Catalogue des services | Endpoints régionaux des services |

---

## 2. Le modèle d'identité : domaines, projets, utilisateurs, groupes, rôles

### Les cinq entités

| Entité | Définition |
|---|---|
| **Domaine** | Conteneur administratif qui regroupe projets, utilisateurs et groupes |
| **Projet** | Espace isolé qui possède les ressources (VM, réseaux, volumes) |
| **Utilisateur** | Une personne ou un service qui s'authentifie |
| **Groupe** | Un ensemble d'utilisateurs, pour gérer les droits en bloc |
| **Rôle** | Une étiquette de droits (`admin`, `member`, `reader`) |

### Domaine et projet

- **Domaine** : délimite un espace de noms — deux utilisateurs peuvent s'appeler `alice` s'ils sont dans deux domaines différents. Un domaine `Default` est créé à l'installation ; sur DevStack, tout s'y trouve.
- **Projet** : *unité de propriété*. Les ressources (VM, réseaux, volumes…) appartiennent à un projet, et **non à l'utilisateur** qui les a créées. Exception : les paires de clés SSH sont liées à l'utilisateur.
  - Ancien nom du projet : **tenant** (on le retrouve dans de vieilles docs et certains champs d'API : `tenant_id`).

### Utilisateur et groupe

- Un **utilisateur** appartient à un seul domaine, mais peut travailler dans plusieurs projets.
- Un **groupe** rassemble des utilisateurs du même domaine. Un rôle donné au groupe s'applique à tous ses membres.
  - *Avantage :* quand quelqu'un rejoint ou quitte l'équipe, on modifie l'appartenance au groupe, sans retoucher les droits.
- Les services eux-mêmes (`nova`, `neutron`, `glance`…) sont des utilisateurs, rangés dans le projet `service`.

### Rôle et assignation de rôle

- Un rôle seul **ne donne aucun droit** : c'est une étiquette.
- Les droits naissent d'une **assignation de rôle**, qui associe trois éléments : **qui** (utilisateur ou groupe), **quel rôle**, **sur quoi** (projet, domaine ou système).
- Rôles par défaut, du plus large au plus restreint : `admin` (administration), `member` (créer et gérer les ressources du projet), `reader` (lecture seule).
- Ils s'emboîtent : **`admin` inclut `member`, qui inclut `reader`**.

### Exemple

![Exemple : domaine startup-cloud](images/exemple-modele-identite.png)

| Question | Réponse |
|---|---|
| `candace` peut-elle créer une VM dans `projet-web` ? | **Oui** (`member`) |
| `baron` peut-il créer une VM dans `projet-data` ? | **Non** : `reader` seulement, il peut lister mais pas créer |
| `candace` voit-elle les VM de `projet-data` ? | **Non** : aucune assignation sur ce projet |
| Si on supprime `candace`, que deviennent ses VM ? | **Elles restent**, car elles appartiennent au projet |

---

## 3. Authentification et jetons

- L'utilisateur prouve son identité **une seule fois** auprès de Keystone (mot de passe, le plus souvent).
- En échange, Keystone lui remet un **jeton** : une chaîne de caractères à durée limitée (**1 h par défaut**).
- Le client joint ce jeton à chaque requête vers les autres services (en-tête `X-Auth-Token`). **Le mot de passe ne circule plus.**

---

## 4. Le catalogue des services

- Chaque service OpenStack (Nova, Neutron, Glance, Cinder) a sa propre URL.
- Le client ne les connaît pas à l'avance : il ne connaît que **l'adresse de Keystone**.
- Keystone tient l'annuaire de tous les services : le **catalogue**. Il est renvoyé avec le jeton, uniquement pour un **jeton à portée** (lié à un projet).
- *Avantage :* on peut déplacer un service ou ajouter une région sans reconfigurer les clients ; seul le catalogue est mis à jour.

### Services, endpoints, interfaces, régions

- **Service** : identifié par un type standard — `identity`, `compute`, `network`, `image`, `blockstorage`, `placement`…
- **Endpoint** : l'URL à laquelle on joint un service.
- **Interface** : un service peut avoir plusieurs endpoints selon l'usage :
  - `public` : pour les utilisateurs, accessible depuis l'extérieur ;
  - `internal` : pour les échanges entre services, sur le réseau interne du datacenter.
- **Région** : un site géographique, avec ses propres endpoints. Sur DevStack, une seule : `RegionOne`.

### Comment le client utilise le catalogue

1. Il s'authentifie et reçoit **jeton + catalogue**.
2. Il cherche dans le catalogue le service voulu (par son **type**), l'**interface** (`public`) et la **région**.
3. Il envoie sa requête à l'URL trouvée, avec le jeton.

---

## 5. Autorisation : rôles et policies

### Authentification ≠ autorisation

- **Authentification** : *qui êtes-vous ?* → Keystone.
- **Autorisation** : *avez-vous le droit de faire cette action ?* → chaque service, pour ses propres ressources.

| Code | Signification |
|---|---|
| **401 Unauthorized** | Jeton absent, invalide ou expiré (échec d'authentification) |
| **403 Forbidden** | Jeton valide, mais droits insuffisants (refus d'autorisation) |

### Les policies

- Chaque service définit une règle pour chaque action de son API (lister les VM, créer une VM, supprimer un réseau…).
- Ces règles ont des valeurs par défaut dans le code du service ; l'opérateur peut les modifier dans un fichier `policy.yaml`.
- Exemple simplifié pour Nova :

```yaml
"os_compute_api:servers:index":  "role:reader and project_id:%(project_id)s"   # lister les VM : rôle reader sur le projet propriétaire
"os_compute_api:servers:create": "role:member and project_id:%(project_id)s"   # créer une VM : rôle member
```

### Mise en situation

| Action | `reader` | `member` | `admin` |
|---|:-:|:-:|:-:|
| Lister les VM du projet | ✓ | ✓ | ✓ |
| Créer ou supprimer une VM | ✗ | ✓ | ✓ |
| Créer un réseau, un volume | ✗ | ✓ | ✓ |
| Créer un projet, un utilisateur | ✗ | ✗ | ✓ |
| Créer un flavor, gérer les hyperviseurs | ✗ | ✗ | ✓ |
