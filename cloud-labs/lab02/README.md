# TP02 — Keystone : identité, projets et contrôle d'accès

**Compte rendu — Partie 3**

| | |
|---|---|
| Module | Infrastructures cloud natives (2026-2027) |
| Étudiant | Hamza Arfaoui |
| Niveau / Spécialité / Classe | ING-4 / CIM / C |

## Partie 3 — Isolation et contrôle d'accès

Pour chaque test : commande, résultat attendu, résultat obtenu, code HTTP en cas d'erreur. **Règle à retenir :** le **projet** du jeton décide de ce qu'on **voit** (sinon 404), et le **rôle** décide de ce qu'on peut **faire** (sinon 403).

### 3.1. Candace déploie l'infrastructure de l'équipe A

**Identité : [candace]**

*Capture : création du réseau et du sous-réseau*

![création du réseau et du sous-réseau (1)](images/lab02-01.jpg)

![création du réseau et du sous-réseau (2)](images/lab02-02.jpg)

*Capture : création du routeur et ajout du sous-réseau, création de vm-candace et server list*

![création du routeur et ajout du sous-réseau, création de vm-candace et server list (1)](images/lab02-03.jpg)

![création du routeur et ajout du sous-réseau, création de vm-candace et server list (2)](images/lab02-04.jpg)

![création du routeur et ajout du sous-réseau, création de vm-candace et server list (3)](images/lab02-05.jpg)

### 3.2. Baron tente d'accéder aux ressources de l'équipe A

**Identité : [baron]**

ID de vm-candace : `840f5441-86df-44f9-a8d1-42ca5bfdcf52`

![3.2. Baron tente d'accéder aux ressources de l'équipe A (1)](images/lab02-06.jpg)

ID de net-candace : `f86413e4-1f18-45d1-be13-7a681e6b7fdf`

![3.2. Baron tente d'accéder aux ressources de l'équipe A (2)](images/lab02-07.jpg)

*Capture : server list et network list*

![server list et network list (1)](images/lab02-08.jpg)

`server list` de baron est **vide**, et `network list` montre seulement `shared` et `public` : net-candace n'apparaît pas.

*Capture : server show et server delete sur vm-candace*

![server show et server delete sur vm-candace (1)](images/lab02-09.jpg)

Résultat : « No Server found for 840f5441… » pour `server show` et pour `server delete`.

*Capture : network show net-candace et server create vm-intrus*

![network show net-candace et server create vm-intrus (1)](images/lab02-10.jpg)

Résultat : « No Network found for f86413e4… » pour `network show` et pour `server create vm-intrus`.

**Q8. Baron reçoit-il 403 ou 404 ? Pourquoi 404 est-il préférable côté sécurité ?**

**Réponse :** Baron reçoit **404** (« No Server found », « No Network found »), pas 403. Son jeton est lié à team-b, donc les ressources de team-a sont invisibles pour lui.

Le 404 est meilleur pour la sécurité : un 403 dirait à baron que la ressource **existe** mais qu'il n'a pas le droit, ce qui lui donne une information qu'il ne doit pas connaître (il pourrait deviner des ID). Avec un 404, il ne peut pas savoir si la ressource existe ou non : les projets restent bien isolés.

**Q9. Quel réseau Baron voit-il sans l'avoir créé ? Quelle propriété l'explique (network show public) ?**

*Capture : openstack network show public*

![openstack network show public (1)](images/lab02-11.jpg)

**Réponse :** Baron voit le réseau **public** (et aussi `shared`), alors qu'il ne les a pas créés. La propriété qui explique ça pour `public` est **`router:external` = External** : c'est un réseau externe, partagé avec tous les projets. Le réseau `shared`, lui, est visible par tous grâce à sa propriété `shared = True`.

### 3.3. Ian, lecteur de l'équipe A

**Identité : [ian]**

*Capture : server list et server show vm-candace*

![server list et server show vm-candace (1)](images/lab02-12.jpg)

*Capture : server stop vm-candace*

![server stop vm-candace (1)](images/lab02-13.jpg)

![server stop vm-candace (2)](images/lab02-14.jpg)

*Capture : server create vm-ian*

![server create vm-ian (1)](images/lab02-15.jpg)

*Capture : network create net-ian*

![network create net-ian (1)](images/lab02-16.jpg)

**Q10. Quelles actions réussissent / échouent pour ian ? Message d'erreur ? Pourquoi 403 et non 404 ?**

**Réponse : Réussissent** : `server list` et `server show vm-candace` (ce sont des lectures dans son propre projet).

**Échouent** avec **403 Forbidden** :

- `server stop` : « Policy doesn't allow os_compute_api:servers:stop to be performed » ;

- `server create vm-ian` : « Policy doesn't allow os_compute_api:servers:create to be performed » ;

- `network create net-ian` : « rule:create_network is disallowed by policy ».

Ian reçoit 403 et pas 404 parce que la ressource est dans **son** projet : il la voit, elle n'est donc pas cachée. Mais son rôle `reader` ne permet pas d'écrire, donc la policy refuse. Baron, lui, n'est pas dans le projet, donc il ne voit rien (404).

### 3.4. Ce qu'un membre ne peut pas faire

**Identité : [candace]**

![3.4. Ce qu'un membre ne peut pas faire (1)](images/lab02-17.jpg)

Candace (rôle `member`) reçoit **403** pour ces quatre commandes :

| Commande | Message d'erreur |
|---|---|
| user list | identity:list_users |
| project create team-c | identity:create_project |
| flavor create … m1.geant | Policy doesn't allow os_compute_api:os-flavor-manage:create |
| quota set --instances 100 team-a | identity:list_projects |

Un membre peut utiliser les ressources de son projet, mais pas administrer le cloud : ces actions sont réservées à l'admin.

**Q11. Tableau récapitulatif**

*Capture : préparation (IMG, VM_ID, NET_ID)*

![préparation (IMG, VM_ID, NET_ID) (1)](images/lab02-18.jpg)

Légende : ✓ autorisé · ✗ 403 refusé (rôle insuffisant) · ✗ 404 introuvable (ressource invisible)

| # | Action | admin | candace | baron | ian | Dépend du projet ? | Dépend du rôle ? |
|---|---|---|---|---|---|---|---|
| 1 | Voir vm-candace | ✓ | ✓ | ✗ 404 | ✓ | Oui | Non |
| 2 | Créer une VM dans son projet | ✓ | ✓ | ✓ | ✗ 403 | Non | Oui |
| 3 | Arrêter vm-candace | ✓ | ✓ | ✗ 404 | ✗ 403 | Oui | Oui |
| 4 | Créer un réseau dans son projet | ✓ | ✓ | ✓ | ✗ 403 | Non | Oui |
| 5 | Voir le réseau net-candace | ✓ | ✓ | ✗ 404 | ✓ | Oui | Non |
| 6 | Lister les utilisateurs | ✓ | ✗ 403 | ✗ 403 | ✗ 403 | Non | Oui |
| 7 | Créer un flavor | ✓ | ✗ 403 | ✗ 403 | ✗ 403 | Non | Oui |

*Capture : tests des lignes 1*

![tests des lignes 1 (1)](images/lab02-19.jpg)

![tests des lignes 1 (2)](images/lab02-20.jpg)

![tests des lignes 1 (3)](images/lab02-21.jpg)

*Capture : tests des lignes 2*

![tests des lignes 2 (1)](images/lab02-22.jpg)

![tests des lignes 2 (2)](images/lab02-23.jpg)

![tests des lignes 2 (3)](images/lab02-24.jpg)

![tests des lignes 2 (4)](images/lab02-25.jpg)

*Capture : tests des lignes 3*

![tests des lignes 3 (1)](images/lab02-26.jpg)

*Capture : tests des lignes 4*

![tests des lignes 4 (1)](images/lab02-27.jpg)

![tests des lignes 4 (2)](images/lab02-28.jpg)

![tests des lignes 4 (3)](images/lab02-29.jpg)

![tests des lignes 4 (4)](images/lab02-30.jpg)

*Capture : tests des lignes 5*

![tests des lignes 5 (1)](images/lab02-31.jpg)

![tests des lignes 5 (2)](images/lab02-32.jpg)

![tests des lignes 5 (3)](images/lab02-33.jpg)

![tests des lignes 5 (4)](images/lab02-34.jpg)

*Capture : tests des lignes 6*

![tests des lignes 6 (1)](images/lab02-35.jpg)

*Capture : tests des lignes 7*

![tests des lignes 7 (1)](images/lab02-36.jpg)

**Q12. À partir du tableau, pourquoi baron obtient-il des 404 et ian des 403 ?**

**Réponse : Baron** reçoit des **404** (lignes 1, 3 et 5) parce que son jeton est lié à team-b : il n'a aucun rôle sur team-a, donc les ressources de team-a lui sont **invisibles**. Quand il agit dans son propre projet (lignes 2 et 4), ça marche.

**Ian** reçoit des **403** (lignes 2, 3 et 4) parce qu'il est dans le bon projet (il voit la ressource, lignes 1 et 5), mais son rôle `reader` n'a pas le droit de créer ni d'arrêter : la **policy** refuse.

Les lignes 6 et 7 sont des actions d'admin : tous les non-admin reçoivent 403, quel que soit leur projet.

**Conclusion :** le **projet** décide de ce qu'on voit (404), le **rôle** décide de ce qu'on peut faire (403).

**Nettoyage**

*Capture : suppression des VM, réseaux et flavor de test*

![suppression des VM, réseaux et flavor de test (1)](images/lab02-37.jpg)

Les VM, réseaux et le flavor de test sont supprimés. Je garde `vm-candace` et `net-candace`.

### 3.5. Le cas d'admin : voir tous les projets

**Identité : [admin]**

*Capture : server list, server list --all-projects, token issue -c project_id et project list*

![server list, server list --all-projects, token issue -c project_id et project list (1)](images/lab02-38.jpg)

Ce que montre la capture :

- `server list` : seulement `cli-vm` et `horizon-vm` (SHUTOFF). `vm-candace` n'est pas dans la liste.

- `server list --all-projects` : on voit aussi **vm-candace** (ACTIVE), dont le Project ID est `84cb21e4…a4d6`, celui de team-a.

- `token issue -c project_id` : `98dc0e66…2879`, le projet **admin**.

- `project list` : on retrouve team-a, team-b, admin, demo, service…

**Q13. vm-candace apparaît-elle dans les deux listes ? À quel projet le jeton d'admin est-il lié ? Expliquez pourquoi admin ne voit pas vm-candace sans --all-projects, alors qu'il a le rôle admin.**

**Réponse : Non** : vm-candace n'apparaît **pas** dans `server list`, elle apparaît seulement dans `server list --all-projects` (Project ID 84cb21e4…a4d6 = team-a).

Le jeton d'admin est lié au projet **admin** (98dc0e66…2879), vu avec `token issue -c project_id`.

Sans `--all-projects`, Nova ne montre que les VM du **projet du jeton** : ici le projet admin, donc seulement `cli-vm` et `horizon-vm`. Le rôle admin ne change pas le projet du jeton. Il donne le **droit** de voir les autres projets, mais il faut le demander explicitement avec `--all-projects`. C'est la même idée qu'avec baron : le **projet** du jeton décide de ce qu'on voit par défaut.
