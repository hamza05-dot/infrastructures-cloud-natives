# Compte rendu — TP02 : Keystone, identité, projets et contrôle d'accès

> **Cours :** Infrastructures Cloud Natives · **Année :** 2026-2027 · **Étudiant :** Hamza Arfaoui (ING-4 CIM C)

**Fichier complet avec captures :** [`cr-lab02-cim-c-arfaoui_hamza.pdf`](cr-lab02-cim-c-arfaoui_hamza.pdf) · **Énoncé :** [`TP/lab02`](../../TP/lab02/README.md)

---

## Partie 3 — Isolation et contrôle d'accès

> **Règle à retenir :** le **projet** du jeton décide de ce qu'on **voit** (sinon `404`), le **rôle** décide de ce qu'on peut **faire** (sinon `403`).

### 3.1. Candace déploie l'infrastructure de l'équipe A

Identité : `candace` (rôle `member` sur `team-a`).

Création du réseau, du sous-réseau, du routeur (ajout du sous-réseau), puis de `vm-candace` ; vérification avec `server list`.

### 3.2. Baron tente d'accéder aux ressources de l'équipe A

Identité : `baron` (projet `team-b`).

| Ressource | ID |
|---|---|
| `vm-candace` | `840f5441-86df-44f9-a8d1-42ca5bfdcf52` |
| `net-candace` | `f86413e4-1f18-45d1-be13-7a681e6b7fdf` |

- `server list` : vide ; `network list` : seulement `shared` et `public` — `net-candace` n'apparaît pas.
- `server show` / `server delete` sur `vm-candace` : « No Server found for 840f5441... ».
- `network show net-candace` / `server create vm-intrus` : « No Network found for f86413e4... ».

**Q8. Baron reçoit-il 403 ou 404 ? Pourquoi 404 est-il préférable ?**
Baron reçoit **404**. Son jeton est lié à `team-b`, donc les ressources de `team-a` sont invisibles pour lui. Un 403 lui révélerait que la ressource existe (il pourrait deviner des ID) ; avec un 404, il ne peut pas savoir si elle existe : les projets restent bien isolés.

**Q9. Quel réseau Baron voit-il sans l'avoir créé ?**
Il voit `public` (et `shared`). Pour `public`, c'est la propriété `router:external = External` : réseau externe partagé avec tous les projets. Le réseau `shared` est visible grâce à `shared = True`.

### 3.3. Ian, lecteur de l'équipe A

Identité : `ian` (rôle `reader` sur `team-a`).

**Q10. Actions réussies / échouées**

| Action | Résultat |
|---|---|
| `server list`, `server show vm-candace` | ✓ (lecture dans son propre projet) |
| `server stop vm-candace` | ✗ 403 — `Policy doesn't allow os_compute_api:servers:stop to be performed` |
| `server create vm-ian` | ✗ 403 — `Policy doesn't allow os_compute_api:servers:create to be performed` |
| `network create net-ian` | ✗ 403 — `rule:create_network is disallowed by policy` |

Ian reçoit 403 et non 404 : la ressource est dans son projet, il la voit, mais son rôle `reader` ne permet pas d'écrire.

### 3.4. Ce qu'un membre ne peut pas faire

Identité : `candace` (rôle `member`) — 403 pour :

| Commande | Message d'erreur |
|---|---|
| `user list` | `identity:list_users` |
| `project create team-c` | `identity:create_project` |
| `flavor create ... m1.geant` | `Policy doesn't allow os_compute_api:os-flavor-manage:create` |
| `quota set --instances 100 team-a` | `identity:list_projects` |

Un membre utilise les ressources de son projet mais n'administre pas le cloud.

**Q11. Tableau récapitulatif**

Légende : ✓ autorisé · ✗ 403 refusé (rôle insuffisant) · ✗ 404 introuvable (ressource invisible)

| # | Action | admin | candace | baron | ian | Dépend du projet ? | Dépend du rôle ? |
|---|---|---|---|---|---|---|---|
| 1 | Voir `vm-candace` | ✓ | ✓ | ✗ 404 | ✓ | Oui | Non |
| 2 | Créer une VM dans son projet | ✓ | ✓ | ✓ | ✗ 403 | Non | Oui |
| 3 | Arrêter `vm-candace` | ✓ | ✓ | ✗ 404 | ✗ 403 | Oui | Oui |
| 4 | Créer un réseau dans son projet | ✓ | ✓ | ✓ | ✗ 403 | Non | Oui |
| 5 | Voir le réseau `net-candace` | ✓ | ✓ | ✗ 404 | ✓ | Oui | Non |
| 6 | Lister les utilisateurs | ✓ | ✗ 403 | ✗ 403 | ✗ 403 | Non | Oui |
| 7 | Créer un flavor | ✓ | ✗ 403 | ✗ 403 | ✗ 403 | Non | Oui |

**Q12. Pourquoi 404 pour baron et 403 pour ian ?**
Baron obtient des 404 (lignes 1, 3, 5) car son jeton est lié à `team-b` : aucune visibilité sur `team-a`. Dans son propre projet (lignes 2, 4), ça marche. Ian obtient des 403 (lignes 2, 3, 4) : il est dans le bon projet mais son rôle `reader` ne permet ni de créer ni d'arrêter. Les lignes 6 et 7 sont des actions d'admin : 403 pour tous les non-admin.

**Nettoyage :** VM, réseaux et flavor de test supprimés ; `vm-candace` et `net-candace` conservés.

### 3.5. Le cas d'admin : voir tous les projets

Identité : `admin`.

- `server list` : seulement `cli-vm` et `horizon-vm` (SHUTOFF).
- `server list --all-projects` : on voit aussi `vm-candace` (ACTIVE), Project ID `84cb21e4...a4d6` (= `team-a`).
- `token issue -c project_id` : `98dc0e66...2879` (projet `admin`).
- `project list` : `team-a`, `team-b`, `admin`, `demo`, `service`...

**Q13. Pourquoi admin ne voit pas `vm-candace` sans `--all-projects` ?**
`vm-candace` n'apparaît que dans `server list --all-projects`. Le jeton d'admin est lié au projet `admin`. Sans `--all-projects`, Nova ne montre que les VM du projet du jeton. Le rôle admin ne change pas le projet du jeton : il donne le droit de voir les autres projets, mais il faut le demander explicitement.

## Conclusion

Le projet décide de ce qu'on voit (**404**), le rôle décide de ce qu'on peut faire (**403**).
